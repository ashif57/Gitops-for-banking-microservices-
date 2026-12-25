# NexBank GitOps: Banking Microservices on Amazon EKS

GitOps repository for **NexBank**, a microservices banking application deployed on Amazon EKS. Git is the source of truth for the cluster state, and Argo CD syncs this repository to the cluster.

- Application source code and CI: [ashif57/Banking_microservices](https://github.com/ashif57/Banking_microservices)
- This repository: Kubernetes manifests, Helm charts, and cluster add-on setup guides

## Architecture

```text
Users
  |
  v
CloudFront (Bank-k8)
  |-- Default (*)  --> S3 bucket (React frontend)
  |-- /api/*       --> Custom origin: backendbank.apprevenue.io
                          |
                          v
                 AWS ALB (created by Ingress, ACM TLS)
                          |
                          v
                 Amazon EKS (rbac-lab, ap-southeast-2)
                  |-- account-service      (Node.js, :3001)  /api/auth, /api/accounts, /api/admin
                  |-- transaction-service  (FastAPI, :8000)  /api/transactions
                  |-- redis                (StatefulSet, gp3 EBS volume)
                          |
                          v
                 Amazon RDS PostgreSQL (bank-rds)
```

GitOps flow:

```text
Developer push (app repo) -> CI builds and pushes Docker image
   -> image tag committed to helm/*/values.yml in this repo
   -> Argo CD detects the change -> syncs to EKS
```

The latest commits (`chore: update image tags to ...`) are the image tag updates in this flow.

## Components

| Component | Technology | Notes |
|---|---|---|
| Frontend | React + Vite | Hosted on S3, served by CloudFront |
| account-service | Node.js, Express | Auth (JWT), accounts, admin. Image `ashif579/bank_nodebackend` |
| transaction-service | Python, FastAPI | Transactions. Image `ashif579/bank_pythonbackend` |
| Redis 7.2 | StatefulSet | AOF persistence, 1Gi `gp3` volume |
| PostgreSQL | Amazon RDS (`bank-rds`) | Managed database outside the cluster |
| Ingress | AWS Load Balancer Controller | Internet-facing ALB, HTTPS with ACM certificate, HTTP to HTTPS redirect |
| Autoscaling | KEDA, Karpenter | KEDA scales `account-service` on Redis queue length (2 to 10 replicas). Karpenter provisions nodes |
| Backup | Velero | Kubernetes resources to S3, EBS volumes via snapshots |
| Observability | kube-prometheus-stack, Loki, Grafana Alloy | Metrics, dashboards, logs |

## Repository structure

```text
.
├── helm/
│   ├── nodebackend/        # Helm chart for account-service
│   └── pythonbackend/      # Helm chart for transaction-service
├── argocd/
│   ├── nodebackend.yml     # Argo CD Application for account-service
│   ├── pythonbackend.yml   # Argo CD Application for transaction-service
│   └── platform.yml        # Argo CD Application for config, ingress and KEDA
├── k8/
│   ├── configs_secrets.yml # ConfigMap and Secret (banking-config, banking-secrets)
│   ├── deploy_state.yml    # gp3 StorageClass, Redis, plain (non-Helm) service manifests
│   ├── ingress.yml         # ALB Ingress and path routing
│   └── keda.yml            # KEDA ScaledObject for account-service
├── envs/
│   ├── dev/values.yml      # Image repository and tag per service
│   └── prod/values.yml     # Image repository and tag per service
├── installations/          # Step-by-step setup guides
│   ├── argocd.md
│   ├── karpenter.md
│   ├── monitoring.md
│   ├── velero.md
│   └── mcp-setup.md
├── commands/step.md        # Handy kubectl commands
└── screenshots/
```

## Routing

The ALB Ingress (`banking-ingress`) routes by path on `backendbank.apprevenue.io`:

| Path | Service | Port |
|---|---|---|
| `/api/auth`, `/api/accounts`, `/api/admin` | account-service | 3001 |
| `/api/transactions` | transaction-service | 8000 |

CloudFront forwards `/api/*` to this host with caching disabled, and serves everything else from S3.

## Setup order

1. Create the EKS cluster and install the AWS Load Balancer Controller and EBS CSI driver.
2. Create the Redis StorageClass and StatefulSet: `kubectl apply -f k8/deploy_state.yml` (Argo CD does not manage this file because it also contains the services, which the Helm charts own).
3. Install Argo CD: [installations/argocd.md](installations/argocd.md).
4. Register the Argo CD Applications: `kubectl apply -f argocd/`. They sync `helm/nodebackend`, `helm/pythonbackend`, and `k8/` (config, ingress, KEDA) with auto-sync, prune and self-heal.
5. Add-ons, as needed:
   - Autoscaling: [Karpenter](installations/karpenter.md) and KEDA (`k8/keda.yml`)
   - Monitoring: [installations/monitoring.md](installations/monitoring.md)
   - Backup and disaster recovery: [installations/velero.md](installations/velero.md)
   - Cluster access from Kiro: [installations/mcp-setup.md](installations/mcp-setup.md)

## Screenshots

### Application

![NexBank login](screenshots/app1.png)

![App view 2](screenshots/app2.png)

![App view 3](screenshots/app3.png)

### EKS cluster

Cluster `rbac-lab`, Kubernetes 1.33, region `ap-southeast-2`.

![EKS cluster](screenshots/eks.png)

Running workloads, nodes, PVC, ingress, and services.

![kubectl output](screenshots/kubernets.png)

Request served through the ALB from the transaction-service.

![Backend through ALB](screenshots/backend.png)

### CloudFront

Origins: S3 frontend bucket and the backend custom origin.

![CloudFront origins](screenshots/cdn2.png)

Behaviors: `/api/*` goes to the backend, default goes to S3.

![CloudFront behaviors](screenshots/cdn1.png)

### Database

![RDS PostgreSQL](screenshots/rds.png)

## Notes

- `k8/configs_secrets.yml` holds config and secrets. Move real secrets to an external store (for example External Secrets or Sealed Secrets) before sharing the repo.
- `envs/dev/values.yml` and `envs/prod/values.yml` hold the image repository and tag for each service, copied from the Helm chart values. Both currently use the same tag.
- `.github/workflows` is empty. CI lives in the [application repository](https://github.com/ashif57/Banking_microservices).


