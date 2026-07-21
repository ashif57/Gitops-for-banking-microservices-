Yes 👍 For your setup, I recommend **Velero with Helm + AWS S3 + EKS Pod Identity**.

I will give you the **complete end-to-end flow** for your EKS cluster:

```text
S3
 │
 │  Backup metadata
 ▼
Velero
 │
 ├── Kubernetes resources
 └── EBS/CSI volume snapshots
          │
          ▼
       AWS EBS
```

Then the DR flow:

```text
Cluster destroyed
        ↓
Create new EKS cluster
        ↓
Install Velero
        ↓
Point Velero to same S3 bucket
        ↓
Velero discovers old backups
        ↓
Restore
        ↓
Application redeployed
```

For your previous cluster, I will use:

```text
Cluster : rbac-lab
Region  : ap-southeast-2
```

Current Velero `1.18` is tested with Kubernetes `1.33`, and the current AWS plugin documentation covers S3 object storage and EBS volume snapshots. ([Velero compatibility matrix](https://github.com/velero-io/velero#compatibility-matrix), [AWS plugin](https://github.com/velero-io/velero-plugin-for-aws)) ([GitHub][1])

---

# 🧠 First understand the Velero backend

Velero **does not store backups inside Kubernetes**.

```text
Kubernetes
   │
   │
   ▼
Velero
   │
   ├── Kubernetes YAML/resources
   │       ↓
   │      S3
   │
   └── PVC data
           ↓
        EBS Snapshot
```

Velero's backup metadata and Kubernetes resources are stored in object storage, while volume data can be handled through snapshot or filesystem-backup mechanisms. ([How Velero works](https://velero.io/docs/v1.18/how-velero-works/), [storage locations](https://velero.io/docs/main/locations/)) ([Velero][2])

---

# STEP 1 — Set variables

```bash id="0afc5f"
export CLUSTER_NAME=rbac-lab
export AWS_REGION=ap-southeast-2
export AWS_PROFILE=k8dev
export VELERO_VERSION=1.18.1
export AWS_PLUGIN_VERSION=1.14.0
```

Verify:

```bash id="d1ecb0"
aws sts get-caller-identity \
--profile $AWS_PROFILE
```

Check cluster:

```bash id="cc1b4d"
kubectl get nodes
```

---

# STEP 2 — Install Velero CLI

Download Velero:

```bash id="df1e2b"
curl -L \
https://github.com/velero-io/velero/releases/download/v${VELERO_VERSION}/velero-v${VELERO_VERSION}-linux-amd64.tar.gz \
-o velero.tar.gz
```

Extract:

```bash id="i8d17a"
tar -xvf velero.tar.gz
```

Move CLI:

```bash id="19f4c4"
sudo mv \
velero-v${VELERO_VERSION}-linux-amd64/velero \
/usr/local/bin/
```

Check:

```bash id="35b97b"
velero version --client-only
```

Expected:

```text
Client:
  Version: v1.18.1
```

Velero has both a CLI and server-side Kubernetes components; the official docs support installing the server with either the CLI or Helm. ([Basic install](https://velero.io/docs/main/basic-install/)) ([Velero][3])

---

# STEP 3 — Create S3 bucket

Velero requires a dedicated object-storage location for backup data. The AWS plugin documentation recommends a bucket dedicated to the cluster or backup location. ([AWS plugin setup](https://github.com/velero-io/velero-plugin-for-aws/blob/main/README.md)) ([GitHub][4])

Get account ID:

```bash id="a64b5e"
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
--profile $AWS_PROFILE \
--query Account \
--output text)
```

Create a globally unique bucket name:

```bash id="dddf04"
export VELERO_BUCKET=velero-${CLUSTER_NAME}-${AWS_ACCOUNT_ID}
```

Check:

```bash id="f31cc7"
echo $VELERO_BUCKET
```

Create S3 bucket:

```bash id="1f87a6"
aws s3api create-bucket \
--bucket $VELERO_BUCKET \
--region $AWS_REGION \
--create-bucket-configuration LocationConstraint=$AWS_REGION \
--profile $AWS_PROFILE
```

Verify:

```bash id="41a4dc"
aws s3api head-bucket \
--bucket $VELERO_BUCKET \
--profile $AWS_PROFILE
```

---

# STEP 4 — Enable S3 versioning

I recommend this for your **learning DR setup**.

```bash id="4cc889"
aws s3api put-bucket-versioning \
--bucket $VELERO_BUCKET \
--versioning-configuration Status=Enabled \
--profile $AWS_PROFILE
```

Verify:

```bash id="bb9d0d"
aws s3api get-bucket-versioning \
--bucket $VELERO_BUCKET \
--profile $AWS_PROFILE
```

Expected:

```text
Status: Enabled
```

---

# STEP 5 — Enable S3 encryption

```bash id="5a7c2a"
aws s3api put-bucket-encryption \
--bucket $VELERO_BUCKET \
--server-side-encryption-configuration '{
  "Rules": [
    {
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }
  ]
}' \
--profile $AWS_PROFILE
```

Check:

```bash id="ae9c93"
aws s3api get-bucket-encryption \
--bucket $VELERO_BUCKET \
--profile $AWS_PROFILE
```

---

# STEP 6 — Create Velero IAM policy

Create the policy file:

```bash id="94a0ca"
cat > velero-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeVolumes",
        "ec2:DescribeSnapshots",
        "ec2:CreateTags",
        "ec2:CreateVolume",
        "ec2:CreateSnapshot",
        "ec2:DeleteSnapshot"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:PutObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": [
        "arn:aws:s3:::${VELERO_BUCKET}/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::${VELERO_BUCKET}"
      ]
    }
  ]
}
EOF
```

This is based on the AWS plugin's required S3 and EBS permissions. ([AWS plugin IAM permissions](https://github.com/velero-io/velero-plugin-for-aws/blob/main/README.md)) ([GitHub][4])

---

# STEP 7 — Create IAM policy in AWS

```bash id="d13ee9"
aws iam create-policy \
--policy-name Velero-${CLUSTER_NAME} \
--policy-document file://velero-policy.json \
--profile $AWS_PROFILE
```

Set policy ARN:

```bash id="34b59f"
export VELERO_POLICY_ARN=arn:aws:iam::${AWS_ACCOUNT_ID}:policy/Velero-${CLUSTER_NAME}
```

Check:

```bash id="1c7c1f"
echo $VELERO_POLICY_ARN
```

---

# STEP 8 — Create Velero Pod Identity role

You already installed the **EKS Pod Identity Agent** for Karpenter.

Check:

```bash id="e56d03"
kubectl get pods -n kube-system | grep eks-pod-identity
```

Now create the Velero association.

```bash id="0c868b"
eksctl create podidentityassociation \
--cluster $CLUSTER_NAME \
--region $AWS_REGION \
--namespace velero \
--service-account-name velero \
--permission-policy-arns $VELERO_POLICY_ARN \
--role-name ${CLUSTER_NAME}-velero
```

This creates:

```text
IAM Role
   │
   ▼
EKS Pod Identity
   │
   ▼
velero ServiceAccount
```

EKS Pod Identity maps an IAM role to a Kubernetes ServiceAccount and does not require an annotation on the ServiceAccount. ([EKS Pod Identity association](https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html)) ([AWS Documentation][5])

Verify:

```bash id="4ed2a4"
eksctl get podidentityassociation \
--cluster $CLUSTER_NAME \
--region $AWS_REGION
```

Expected:

```text
NAMESPACE   SERVICE ACCOUNT   ROLE
velero      velero            rbac-lab-velero
```

---

# STEP 9 — Add Velero Helm repository

```bash id="7bce10"
helm repo add vmware-tanzu \
https://vmware-tanzu.github.io/helm-charts
```

```bash id="81e1c1"
helm repo update
```

Check chart:

```bash id="c7c597"
helm search repo vmware-tanzu/velero
```

The official VMware Tanzu Helm repository provides the Velero chart. ([VMware Tanzu Helm repository](https://vmware-tanzu.github.io/helm-charts/)) ([VMware Tanzu][6])

---

# STEP 10 — Create Velero Helm values

Create:

```bash id="84a6df"
nano velero-values.yaml
```

Paste:

```yaml
image:
  repository: docker.io/velero/velero
  tag: v1.18.1

serviceAccount:
  server:
    create: true
    name: velero

credentials:
  useSecret: false

initContainers:
  - name: velero-plugin-for-aws
    image: velero/velero-plugin-for-aws:v1.14.0
    imagePullPolicy: IfNotPresent
    volumeMounts:
      - mountPath: /target
        name: plugins

configuration:
  backupStorageLocation:
    - name: default
      provider: aws
      bucket: velero-rbac-lab-BUCKET_ACCOUNT_ID
      default: true
      accessMode: ReadWrite
      config:
        region: ap-southeast-2

  volumeSnapshotLocation:
    - name: default
      provider: aws
      config:
        region: ap-southeast-2

  features: EnableCSI

  defaultVolumesToFsBackup: false

nodeAgent:
  enabled: true

metrics:
  enabled: true
```

⚠️ Replace:

```text
velero-rbac-lab-BUCKET_ACCOUNT_ID
```

with your actual bucket name.

Example:

```yaml
bucket: velero-rbac-lab-123456789012
```

### Why these values?

```yaml
credentials:
  useSecret: false
```

Because we use **EKS Pod Identity**, not AWS access keys.

```yaml
initContainers:
```

Installs the **AWS plugin**.

```yaml
features: EnableCSI
```

Enables Velero CSI snapshot support. Since Velero 1.14, the CSI plugin is integrated into Velero; a separate CSI plugin is not required. ([CSI support](https://velero.io/docs/v1.17/csi/)) ([Velero][7])

```yaml
nodeAgent:
  enabled: true
```

Enables File System Backup support.

---

# STEP 11 — Install Velero using Helm 🔥

```bash id="6bfac8"
helm upgrade --install velero \
vmware-tanzu/velero \
--version 12.1.0 \
--namespace velero \
--create-namespace \
-f velero-values.yaml \
--wait
```

The current chart `12.1.0` uses Velero `v1.18.1`; its chart values support the server ServiceAccount and disabling the credentials secret when an alternate AWS identity mechanism is used. ([Velero Helm chart](https://artifacthub.io/packages/helm/vmware-tanzu/velero)) ([Artifact Hub][8])

---

# STEP 12 — Verify Velero

```bash id="d67cb6"
kubectl get pods -n velero
```

Expected:

```text
velero-xxxxx      1/1   Running
node-agent-xxxxx  1/1   Running
node-agent-yyyy  1/1   Running
```

Check Helm:

```bash id="7c7bcb"
helm list -n velero
```

Check Velero:

```bash id="f3f67e"
velero version
```

Expected:

```text
Client:
  Version: v1.18.1

Server:
  Version: v1.18.1
```

Check plugin:

```bash id="e9e6df"
velero plugin get
```

Expected:

```text
velero.io/aws
```

---

# STEP 13 — Check Backup Storage Location

```bash id="a04de8"
velero backup-location get
```

Expected:

```text
NAME      PROVIDER   BUCKET                     PHASE       LAST VALIDATED
default   aws        velero-rbac-lab-xxxxx      Available
```

**This is very important.**

You need:

```text
PHASE = Available
```

A `BackupStorageLocation` is ready for use when its phase is `Available`. ([Velero storage locations](https://velero.io/docs/main/locations/)) ([Velero][9])

If you see:

```text
Unavailable
```

run:

```bash id="31c17e"
kubectl logs -n velero deploy/velero
```

---

# STEP 14 — Create a test application with PVC

Now let's test **actual volume backup**.

Create namespace:

```bash id="6dbf6e"
kubectl create namespace velero-test
```

Create PVC:

```bash id="2b6eb8"
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: test-pvc
  namespace: velero-test
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 1Gi
EOF
```

Create test Pod:

```bash id="3f61df"
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
  namespace: velero-test
spec:
  containers:
    - name: test
      image: busybox
      command:
        - sh
        - -c
        - "sleep 3600"
      volumeMounts:
        - mountPath: /data
          name: storage
  volumes:
    - name: storage
      persistentVolumeClaim:
        claimName: test-pvc
EOF
```

Check:

```bash id="16c71d"
kubectl get pods -n velero-test
```

Wait for:

```text
Running
```

---

# STEP 15 — Write data into PVC

```bash id="20eec8"
kubectl exec -n velero-test test-pod -- \
sh -c 'echo "VELERO-DR-TEST" > /data/test.txt'
```

Verify:

```bash id="b878b6"
kubectl exec -n velero-test test-pod -- \
cat /data/test.txt
```

Expected:

```text
VELERO-DR-TEST
```

---

# STEP 16 — Create Velero backup

```bash id="d8520f"
velero backup create velero-test-backup \
--include-namespaces velero-test \
--wait
```

Velero supports namespace filtering with `--include-namespaces`; when filtering namespaces, cluster-scoped resources are handled differently unless explicitly included. ([Resource filtering](https://velero.io/docs/main/resource-filtering/)) ([Velero][10])

Check:

```bash id="d63c31"
velero backup get
```

Expected:

```text
NAME                 STATUS      ERRORS   WARNINGS
velero-test-backup   Completed   0        0
```

---

# STEP 17 — Inspect backup

```bash id="5c5d50"
velero backup describe velero-test-backup
```

Detailed:

```bash id="ca3b48"
velero backup describe velero-test-backup \
--details
```

Logs:

```bash id="7f1640"
velero backup logs velero-test-backup
```

Check S3:

```bash id="47f2a7"
aws s3 ls \
s3://$VELERO_BUCKET/backups/ \
--profile $AWS_PROFILE
```

🔥 You should see the backup data in S3.

---

# STEP 18 — Check EBS snapshot

First get PVC/PV:

```bash id="23f530"
kubectl get pvc -n velero-test
```

```bash id="2f5a56"
kubectl get pv
```

Check EBS volume:

```bash id="3a774f"
kubectl describe pv <PV_NAME>
```

Look for:

```text
ebs.csi.aws.com
```

Now check snapshots:

```bash id="e8fc1e"
aws ec2 describe-snapshots \
--owner-ids self \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'Snapshots[].[SnapshotId,State,VolumeSize,Description]' \
--output table
```

Velero's AWS plugin supports AWS S3 object storage and EBS volume snapshot operations. ([AWS plugin overview](https://github.com/velero-io/velero-plugin-for-aws/blob/main/README.md)) ([GitHub][4])

---

# STEP 19 — Simulate application disaster 🔥

Delete the namespace:

```bash id="v1vktm"
kubectl delete namespace velero-test
```

Check:

```bash id="20d70f"
kubectl get ns
```

Your application is gone.

This simulates:

```text
🔥 Namespace deleted
🔥 Pod deleted
🔥 PVC deleted
🔥 Application unavailable
```

---

# STEP 20 — Restore application

Run:

```bash id="p2c10b"
velero restore create velero-test-restore \
--from-backup velero-test-backup \
--wait
```

Check:

```bash id="8fc046"
velero restore get
```

Expected:

```text
NAME                  STATUS      ERRORS   WARNINGS
velero-test-restore   Completed   0        0
```

Velero restores resources by creating a `Restore` object, then the restore controller processes and recreates the resources in the target cluster. ([Restore workflow](https://velero.io/docs/v1.18/restore-reference/)) ([Velero][11])

---

# STEP 21 — Verify restored application

```bash id="7a6cb7"
kubectl get pods -n velero-test
```

```bash id="b5f4f1"
kubectl get pvc -n velero-test
```

Check data:

```bash id="cbf1a3"
kubectl exec -n velero-test test-pod -- \
cat /data/test.txt
```

Expected:

```text
VELERO-DR-TEST
```

🔥 **This proves your backup and restore are working.**

---

# 🚨 REAL DISASTER RECOVERY — NEW EKS CLUSTER

Now the important part.

Imagine:

```text
Old cluster = DEAD
```

Your S3 bucket still exists:

```text
velero-rbac-lab-xxxxxxxx
```

---

# STEP 22 — Create a new EKS cluster

Create a new cluster:

```bash id="f7f474"
eksctl create cluster \
--name rbac-lab-dr \
--region ap-southeast-2 \
--version 1.33 \
--nodegroup-name workers \
--node-type t3.medium \
--nodes 2 \
--profile k8dev
```

Switch kubeconfig:

```bash id="a44b34"
aws eks update-kubeconfig \
--name rbac-lab-dr \
--region ap-southeast-2 \
--profile $AWS_PROFILE
```

Check:

```bash id="23dc3c"
kubectl config current-context
```

```bash id="6f49e6"
kubectl get nodes
```

---

# STEP 23 — Install EBS CSI Driver

For your EKS DR cluster:

```bash id="ce4c8a"
eksctl create addon \
--cluster rbac-lab-dr \
--name aws-ebs-csi-driver \
--region $AWS_REGION \
--profile $AWS_PROFILE
```

Check:

```bash id="85b646"
kubectl get pods -n kube-system | grep ebs-csi
```

**Important:** the destination cluster must have a compatible CSI driver for CSI volume restoration. Velero's CSI documentation specifically requires a CSI driver capable of the snapshot APIs, and cross-cluster restores require the same CSI driver name for CSI snapshot portability. ([Velero CSI support](https://velero.io/docs/v1.17/csi/)) ([Velero][7])

---

# STEP 24 — Install EKS Pod Identity Agent on DR cluster

```bash id="a81f5d"
aws eks create-addon \
--cluster-name rbac-lab-dr \
--addon-name eks-pod-identity-agent \
--region $AWS_REGION \
--profile $AWS_PROFILE
```

---

# STEP 25 — Create Velero Pod Identity association on DR cluster

Use the **same IAM policy**.

```bash id="37eb35"
eksctl create podidentityassociation \
--cluster rbac-lab-dr \
--region $AWS_REGION \
--namespace velero \
--service-account-name velero \
--role-name rbac-lab-velero \
--permission-policy-arns $VELERO_POLICY_ARN
```

---

# STEP 26 — Install Velero on new cluster

Use the **same**:

```text
S3 bucket
AWS region
AWS plugin
Velero version
```

```bash id="0aef8e"
helm upgrade --install velero \
vmware-tanzu/velero \
--version 12.1.0 \
--namespace velero \
--create-namespace \
-f velero-values.yaml \
--wait
```

---

# STEP 27 — Velero discovers old backups 🔥

```bash id="5b29f8"
velero backup get
```

You should see:

```text
NAME                 STATUS      ERRORS
velero-test-backup   Completed   0
```

**You do not recreate the backup.**

Why?

Because the backup metadata is stored in S3, and Velero synchronizes backups from the configured `BackupStorageLocation`. ([How Velero works](https://velero.io/docs/v1.18/how-velero-works/)) ([Velero][2])

---

# STEP 28 — Restore into new EKS cluster

```bash id="b0c5bf"
velero restore create bank-project-restore \
--from-backup velero-test-backup \
--wait
```

Check:

```bash id="d5bc7e"
velero restore get
```

```bash id="0e50ba"
velero restore describe bank-project-restore \
--details
```

---

# 🔥 For your actual Bank-project

Your real DR flow should be:

```text
Bank Project
    │
    ├── account-service
    ├── transaction-service
    ├── PostgreSQL
    └── Redis
           │
           ▼
        Velero
           │
           ├── Kubernetes resources → S3
           │
           └── PVC/EBS → EBS Snapshot
```

---

# ⚠️ Important point for your PostgreSQL

**Velero is not a PostgreSQL backup tool.**

For your project, I strongly recommend:

```text
Velero
  +
pg_dump / PostgreSQL backup
```

Example:

```text
Velero → Kubernetes resources + EBS/PVC backup
PostgreSQL → pg_dump / PITR
Redis → Usually rebuild from application/database state
```

If you use Velero alone for a running PostgreSQL workload, you are not getting a database-aware transaction-consistent backup.

---

# The exact commands you should remember

```bash
velero backup create backup-name \
--include-namespaces namespace \
--wait
```

```bash
velero backup get
```

```bash
velero backup describe backup-name --details
```

```bash
velero backup logs backup-name
```

```bash
velero restore create restore-name \
--from-backup backup-name \
--wait
```

```bash
velero restore get
```

```bash
velero restore describe restore-name --details
```

**My recommendation for you:** install Velero exactly with the **Helm + Pod Identity flow above**, then we should do a **real Bank-project DR lab: backup `account-service`, `transaction-service`, Redis, PostgreSQL, delete the namespace, restore everything, and finally simulate a completely new EKS cluster**.

[1]: https://github.com/velero-io/velero?utm_source=chatgpt.com "GitHub - velero-io/velero: Backup and migrate Kubernetes applications and their persistent volumes · GitHub"
[2]: https://velero.io/docs/v1.18/how-velero-works?utm_source=chatgpt.com "Velero Docs - How Velero Works"
[3]: https://velero.io/docs/main/basic-install?utm_source=chatgpt.com "Velero Docs - Basic Install"
[4]: https://github.com/velero-io/velero-plugin-for-aws/blob/main/README.md "velero-plugin-for-aws/README.md at main · velero-io/velero-plugin-for-aws · GitHub"
[5]: https://docs.aws.amazon.com/eks/latest/userguide/pod-id-association.html?utm_source=chatgpt.com "Assign an IAM role to a Kubernetes service account - Amazon EKS"
[6]: https://vmware-tanzu.github.io/helm-charts/?utm_source=chatgpt.com "VMware Tanzu Helm Repository | VMware Tanzu Helm Charts"
[7]: https://velero.io/docs/v1.17/csi/?utm_source=chatgpt.com "Velero Docs - Container Storage Interface Snapshot Support in Velero"
[8]: https://artifacthub.io/packages/helm/vmware-tanzu/velero?modal=values&utm_source=chatgpt.com "velero 12.1.0 · helm/vmware-tanzu"
[9]: https://velero.io/docs/main/locations/?utm_source=chatgpt.com "Velero Docs - Backup Storage Locations and Volume Snapshot Locations"
[10]: https://velero.io/docs/main/resource-filtering/?utm_source=chatgpt.com "Velero Docs - Resource filtering"
[11]: https://velero.io/docs/v1.18/restore-reference/?utm_source=chatgpt.com "Velero Docs - Restore Reference"
