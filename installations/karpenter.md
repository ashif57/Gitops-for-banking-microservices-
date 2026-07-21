Yes 👍 **you are right. Helm installation is better for Karpenter**—especially for your learning/project setup.

My previous answer was too AWS-heavy. Let me simplify it.

**Karpenter installation should be:**

```text
AWS IAM / EKS prerequisites
        ↓
Helm install Karpenter
        ↓
Create EC2NodeClass
        ↓
Create NodePool
        ↓
Test with Pending Pods
```

Karpenter is officially installed using a **Helm OCI chart**; you do **not** need `helm repo add` for Karpenter. ([Karpenter][1])

---

# My recommendation for you

For your **`rbac-lab` EKS cluster**, I recommend:

```text
Karpenter v1.14
Helm
EKS Pod Identity
Existing managed node group
On-Demand EC2
```

⚠️ **Keep your existing node group.** Karpenter controller should run on the existing node group.

---

# 1. Set variables

```bash
export CLUSTER_NAME=rbac-lab
export AWS_REGION=ap-southeast-2
export AWS_PROFILE=k8dev
export KARPENTER_NAMESPACE=kube-system
export KARPENTER_VERSION=1.14.0
```

Check:

```bash
aws sts get-caller-identity --profile $AWS_PROFILE
```

Check cluster:

```bash
kubectl get nodes
```

---

# 2. Install EKS Pod Identity Agent

```bash
aws eks create-addon \
--cluster-name $CLUSTER_NAME \
--addon-name eks-pod-identity-agent \
--region $AWS_REGION \
--profile $AWS_PROFILE
```

Check:

```bash
kubectl get pods -n kube-system | grep eks-pod
```

Expected:

```text
eks-pod-identity-agent-xxxxx   Running
```

---

# 3. AWS IAM setup

This is the **only major AWS-side setup** you need before Helm.

Create Karpenter AWS resources using the official CloudFormation template:

```bash
curl -fsSL \
https://raw.githubusercontent.com/aws/karpenter-provider-aws/v${KARPENTER_VERSION}/website/content/en/preview/getting-started/getting-started-with-karpenter/cloudformation.yaml \
-o karpenter-cloudformation.yaml
```

Deploy:

```bash
aws cloudformation deploy \
--stack-name Karpenter-${CLUSTER_NAME} \
--template-file karpenter-cloudformation.yaml \
--capabilities CAPABILITY_NAMED_IAM \
--parameter-overrides ClusterName=${CLUSTER_NAME} \
--region $AWS_REGION \
--profile $AWS_PROFILE
```

Check:

```bash
aws cloudformation describe-stacks \
--stack-name Karpenter-${CLUSTER_NAME} \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'Stacks[0].StackStatus' \
--output text
```

Expected:

```text
CREATE_COMPLETE
```

This creates the Karpenter node role, controller IAM policies, and interruption queue resources required by Karpenter. ([Karpenter][2])

---

# 4. Create Karpenter Pod Identity association

Get your AWS account ID:

```bash
export AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
--profile $AWS_PROFILE \
--query Account \
--output text)
```

Create the association:

```bash
eksctl create podidentityassociation \
--cluster $CLUSTER_NAME \
--region $AWS_REGION \
--namespace kube-system \
--service-account-name karpenter \
--role-name ${CLUSTER_NAME}-karpenter \
--permission-policy-arns \
arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerNodeLifecyclePolicy-${CLUSTER_NAME},arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerIAMIntegrationPolicy-${CLUSTER_NAME},arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerEKSIntegrationPolicy-${CLUSTER_NAME},arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerInterruptionPolicy-${CLUSTER_NAME},arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerResourceDiscoveryPolicy-${CLUSTER_NAME},arn:aws:iam::${AWS_ACCOUNT_ID}:policy/KarpenterControllerZonalShiftPolicy-${CLUSTER_NAME}
```

Verify:

```bash
eksctl get podidentityassociation \
--cluster $CLUSTER_NAME \
--region $AWS_REGION
```

---

# 5. Tag subnets for Karpenter discovery

Karpenter needs to know:

> "Which subnets can I use for new EC2 nodes?"

Get your subnets:

```bash
aws eks describe-nodegroup \
--cluster-name $CLUSTER_NAME \
--nodegroup-name workers \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'nodegroup.subnets' \
--output text
```

Tag them:

```bash
aws ec2 create-tags \
--resources $(aws eks describe-nodegroup \
--cluster-name $CLUSTER_NAME \
--nodegroup-name workers \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'nodegroup.subnets' \
--output text) \
--tags Key=karpenter.sh/discovery,Value=$CLUSTER_NAME \
--region $AWS_REGION \
--profile $AWS_PROFILE
```

Verify:

```bash
aws ec2 describe-subnets \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--filters "Name=tag:karpenter.sh/discovery,Values=${CLUSTER_NAME}" \
--query 'Subnets[].[SubnetId,AvailabilityZone]' \
--output table
```

---

# 6. Tag the EKS security group

Get the cluster security group:

```bash
export CLUSTER_SG=$(aws eks describe-cluster \
--name $CLUSTER_NAME \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'cluster.resourcesVpcConfig.clusterSecurityGroupId' \
--output text)
```

Tag it:

```bash
aws ec2 create-tags \
--resources $CLUSTER_SG \
--tags Key=karpenter.sh/discovery,Value=$CLUSTER_NAME \
--region $AWS_REGION \
--profile $AWS_PROFILE
```

Karpenter's `EC2NodeClass` uses discovery tags to select subnets and security groups. ([Karpenter][3])

---

# 7. Create Karpenter node IAM mapping

Karpenter-created EC2 nodes need permission to join EKS.

```bash
eksctl create iamidentitymapping \
--cluster $CLUSTER_NAME \
--region $AWS_REGION \
--arn arn:aws:iam::${AWS_ACCOUNT_ID}:role/KarpenterNodeRole-${CLUSTER_NAME} \
--username system:node:{{EC2PrivateDNSName}} \
--group system:bootstrappers \
--group system:nodes
```

Verify:

```bash
eksctl get iamidentitymapping \
--cluster $CLUSTER_NAME \
--region $AWS_REGION
```

---

# 8. Install Karpenter using Helm 🔥

Now the **actual Helm installation**.

```bash
helm upgrade --install karpenter \
oci://public.ecr.aws/karpenter/karpenter \
--version ${KARPENTER_VERSION} \
--namespace ${KARPENTER_NAMESPACE} \
--create-namespace \
--set settings.clusterName=${CLUSTER_NAME} \
--set settings.interruptionQueue=${CLUSTER_NAME} \
--set controller.resources.requests.cpu=1 \
--set controller.resources.requests.memory=1Gi \
--set controller.resources.limits.cpu=1 \
--set controller.resources.limits.memory=1Gi \
--wait
```

That's it.

**This is the Karpenter Helm installation.**

The official Karpenter troubleshooting documentation specifically shows OCI Helm installation and notes that Karpenter does not use the traditional `helm repo add` flow. ([Karpenter][1])

---

# 9. Verify Karpenter

```bash
kubectl get pods -n kube-system | grep karpenter
```

Expected:

```text
karpenter-xxxxx   1/1   Running
```

Check Helm:

```bash
helm list -n kube-system
```

Check logs:

```bash
kubectl logs \
-n kube-system \
-l app.kubernetes.io/name=karpenter \
-c controller
```

---

# 10. Get AL2023 AMI version

```bash
export K8S_VERSION=$(aws eks describe-cluster \
--name $CLUSTER_NAME \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'cluster.version' \
--output text)
```

```bash
export ALIAS_VERSION=$(aws ssm get-parameter \
--name "/aws/service/eks/optimized-ami/${K8S_VERSION}/amazon-linux-2023/x86_64/standard/recommended/image_id" \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query Parameter.Value \
--output text | \
xargs aws ec2 describe-images \
--region $AWS_REGION \
--profile $AWS_PROFILE \
--query 'Images[0].Name' \
--image-ids | \
sed -r 's/^.*(v[[:digit:]]+).*$/\1/')
```

Check:

```bash
echo $ALIAS_VERSION
```

---

# 11. Create `EC2NodeClass`

Create file:

```bash
nano ec2nodeclass.yaml
```

Paste:

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  role: KarpenterNodeRole-rbac-lab

  amiSelectorTerms:
    - alias: al2023@ALIAS_VERSION

  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: rbac-lab

  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: rbac-lab
```

⚠️ Replace:

```text
ALIAS_VERSION
```

with the actual value.

Example:

```yaml
alias: al2023@v20250715
```

Apply:

```bash
kubectl apply -f ec2nodeclass.yaml
```

Check:

```bash
kubectl get ec2nodeclass
```

Expected:

```text
NAME      READY
default   True
```

`EC2NodeClass` defines AWS-specific node configuration, while `NodePool` defines scheduling and capacity requirements. ([Karpenter][4])

---

# 12. Create `NodePool`

Create:

```bash
nano nodepool.yaml
```

Paste:

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: kubernetes.io/arch
          operator: In
          values:
            - amd64

        - key: kubernetes.io/os
          operator: In
          values:
            - linux

        - key: karpenter.sh/capacity-type
          operator: In
          values:
            - on-demand

        - key: node.kubernetes.io/instance-type
          operator: In
          values:
            - t3.medium
            - t3.large

      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default

      expireAfter: 720h

  limits:
    cpu: 10

  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

Apply:

```bash
kubectl apply -f nodepool.yaml
```

Check:

```bash
kubectl get nodepool
```

Expected:

```text
NAME      NODECLASS   NODES   READY
default   default     0       True
```

---

# 13. Test Karpenter 🔥

Create a workload:

```bash
kubectl create deployment inflate \
--image=public.ecr.aws/eks-distro/kubernetes/pause:3.7
```

Scale it:

```bash
kubectl scale deployment inflate --replicas=10
```

Now watch:

```bash
kubectl get pods -w
```

In another terminal:

```bash
kubectl get nodes -w
```

And:

```bash
kubectl get nodeclaims -w
```

You should see:

```text
Pending Pods
     ↓
Karpenter detects
     ↓
NodeClaim created
     ↓
EC2 launched
     ↓
New node joins EKS
     ↓
Pods become Running
```

Karpenter provisions nodes when Pods cannot be scheduled and tracks the provisioning lifecycle using `NodeClaims`. ([Karpenter][2])

---

# My honest recommendation for you

**Yes, use Helm.**

For your learning:

```text
AWS:
  IAM + Pod Identity + subnet/security-group tags
                ↓
Helm:
  Install Karpenter
                ↓
Kubernetes:
  EC2NodeClass
  NodePool
                ↓
Test:
  Pending Pods → New EC2 Node
```

**I should have given you this Helm-focused flow initially.**

For your **Bank-project**, the next step I recommend is: **Karpenter + your existing KEDA `account-service` setup**. I can give you an exact end-to-end lab where **KEDA scales account-service from 2 → 10 Pods and Karpenter automatically creates EC2 nodes when the Pods become Pending**.

[1]: https://karpenter.sh/docs/troubleshooting/?utm_source=chatgpt.com "Troubleshooting | Karpenter"
[2]: https://karpenter.sh/v1.12/getting-started/getting-started-with-karpenter/?utm_source=chatgpt.com "Getting Started with Karpenter | Karpenter"
[3]: https://karpenter.sh/v1.0/concepts/nodeclasses/?utm_source=chatgpt.com "NodeClasses | Karpenter"
[4]: https://karpenter.sh/v1.12/concepts/nodeclasses/?utm_source=chatgpt.com "NodeClasses | Karpenter"
