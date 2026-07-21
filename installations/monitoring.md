Yes. For **your Bank-project Kubernetes cluster**, I recommend this flow:

**Prometheus → metrics**
**Grafana → dashboards**
**Loki + Grafana Alloy → application/container logs**

> Important: I would **not install Grafana separately** here. `kube-prometheus-stack` already installs Grafana along with Prometheus and Kubernetes monitoring components. The Prometheus Community chart repo provides `kube-prometheus-stack`; current Loki docs recommend **Monolithic mode for a small monitoring stack**, and Grafana recommends **Alloy for Kubernetes log collection**. ([prometheus-community.github.io][1])

---

# 1. Check your Kubernetes cluster

```bash
kubectl get nodes
```

```bash
kubectl get pods -A
```

```bash
helm version
```

You should first confirm your cluster is healthy.

---

# 2. Create monitoring namespace

```bash
kubectl create namespace monitoring
```

Check:

```bash
kubectl get ns
```

---

# 3. Add Helm repositories

### Prometheus Community

```bash
helm repo add prometheus-community \
https://prometheus-community.github.io/helm-charts
```

### Grafana

```bash
helm repo add grafana \
https://grafana.github.io/helm-charts
```

### Grafana Community - Loki

```bash
helm repo add grafana-community \
https://grafana-community.github.io/helm-charts
```

Update all repositories:

```bash
helm repo update
```

Verify:

```bash
helm repo list
```

---

# 4. Install Prometheus + Grafana

This is the **main monitoring stack**.

```bash
helm install kube-prometheus-stack \
prometheus-community/kube-prometheus-stack \
-n monitoring
```

Check Helm:

```bash
helm list -n monitoring
```

Check pods:

```bash
kubectl get pods -n monitoring
```

You should see pods similar to:

```text
prometheus-kube-prometheus-stack-prometheus
alertmanager-kube-prometheus-stack-alertmanager
kube-prometheus-stack-grafana
kube-state-metrics
prometheus-node-exporter
```

Wait until everything is ready:

```bash
kubectl get pods -n monitoring -w
```

Press:

```text
CTRL + C
```

when all pods are `Running`.

---

# 5. Get Grafana admin password

```bash
kubectl get secret \
kube-prometheus-stack-grafana \
-n monitoring \
-o jsonpath="{.data.admin-password}" | base64 --decode
```

Copy the password.

Username:

```text
admin
```

---

# 6. Port-forward Grafana

Use **Service port-forwarding**:

```bash
kubectl port-forward \
svc/kube-prometheus-stack-grafana \
3000:80 \
-n monitoring
```

Now open:

```text
http://localhost:3000
```

Login:

```text
Username: admin
Password: <password-from-command>
```

Grafana's Kubernetes access documentation also uses `kubectl port-forward` to access Grafana locally. ([Grafana Labs][2])

---

# 7. Verify Prometheus

Open a **new terminal**.

```bash
kubectl get svc -n monitoring
```

Find:

```text
kube-prometheus-stack-prometheus
```

Port-forward it:

```bash
kubectl port-forward \
svc/kube-prometheus-stack-prometheus \
9090:9090 \
-n monitoring
```

Open:

```text
http://localhost:9090
```

Test query:

```promql
up
```

You should see Kubernetes targets.

---

# 8. Install Loki

Now create a separate Loki namespace:

```bash
kubectl create namespace loki
```

Create values file:

```bash
nano loki-values.yaml
```

Paste this:

```yaml
loki:
  commonConfig:
    replication_factor: 1

  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: s3
        schema: v13
        index:
          prefix: loki_index_
          period: 24h

  pattern_ingester:
    enabled: true

  limits_config:
    allow_structured_metadata: true
    volume_enabled: true

  rulerConfig:
    enable_api: true

ignoreMinioDeprecation: true

minio:
  enabled: true

deploymentMode: Monolithic

singleBinary:
  replicas: 1

backend:
  replicas: 0

read:
  replicas: 0

write:
  replicas: 0

ingester:
  replicas: 0

querier:
  replicas: 0

queryFrontend:
  replicas: 0

queryScheduler:
  replicas: 0

distributor:
  replicas: 0

compactor:
  replicas: 0

indexGateway:
  replicas: 0

bloomPlanner:
  replicas: 0

bloomBuilder:
  replicas: 0

bloomGateway:
  replicas: 0
```

This is a **small/dev monitoring setup**. Loki's current documentation explicitly recommends Monolithic mode for small meta-monitoring stacks; the built-in MinIO path is for testing/development, while production should use external object storage such as S3. ([Grafana Labs][3])

Install Loki:

```bash
helm install loki \
grafana-community/loki \
-f loki-values.yaml \
-n loki
```

Check:

```bash
kubectl get pods -n loki
```

Check services:

```bash
kubectl get svc -n loki
```

---

# 9. Install Grafana Alloy for Kubernetes logs

**Do not use Promtail for a new setup. Use Alloy.**

Create Alloy values:

```bash
nano alloy-values.yaml
```

Paste:

```yaml
alloy:
  mounts:
    varlog: true

  configMap:
    content: |
      logging {
        level  = "info"
        format = "logfmt"
      }

      discovery.kubernetes "pods" {
        role = "pod"
      }

      loki.source.kubernetes "pods" {
        targets    = discovery.kubernetes.pods.targets
        forward_to = [loki.write.endpoint.receiver]
      }

      loki.write "endpoint" {
        endpoint {
          url = "http://loki-gateway.loki.svc.cluster.local/loki/api/v1/push"
        }
      }
```

Install Alloy into `monitoring`:

```bash
helm install alloy \
grafana/alloy \
-f alloy-values.yaml \
-n monitoring
```

Grafana's current Kubernetes log monitoring flow is **Alloy discovers Kubernetes pod logs and forwards them to Loki**. ([Grafana Labs][4])

Check:

```bash
kubectl get pods -n monitoring
```

You should see:

```text
alloy-xxxxx
```

Check Alloy logs:

```bash
kubectl logs -n monitoring \
-l app.kubernetes.io/name=alloy \
--tail=100
```

---

# 10. Verify complete monitoring stack

Run:

```bash
kubectl get pods -n monitoring
```

```bash
kubectl get pods -n loki
```

```bash
kubectl get svc -n monitoring
```

```bash
kubectl get svc -n loki
```

Expected architecture:

```text
┌─────────────────────────────┐
│       Kubernetes Apps       │
│                             │
│ account-service             │
│ transaction-service         │
│ postgres                    │
│ redis                       │
└──────────────┬──────────────┘
               │
       ┌───────┴────────┐
       │                │
       ▼                ▼
   Prometheus         Alloy
   Metrics             Logs
       │                │
       │                ▼
       │              Loki
       │                │
       └───────┬────────┘
               ▼
            Grafana
```

---

# 11. Add Loki datasource to Grafana

Open:

```text
http://localhost:3000
```

Go to:

```text
Connections
→ Data sources
→ Add new data source
→ Loki
```

Use this URL:

```text
http://loki-gateway.loki.svc.cluster.local
```

Click:

```text
Save & test
```

---

# 12. Test application logs in Grafana

Go to:

```text
Explore
```

Select:

```text
Loki
```

Try:

```logql
{namespace="default"}
```

For your project, you can check:

```logql
{pod=~"account-service.*"}
```

```logql
{pod=~"transaction-service.*"}
```

```logql
{pod=~"postgres.*"}
```

This is where you will see **live application/container logs**.

---

# 13. Check application metrics

For Prometheus metrics:

```promql
up
```

Kubernetes pod CPU:

```promql
sum by (pod) (
  rate(container_cpu_usage_seconds_total[5m])
)
```

Pod memory:

```promql
container_memory_working_set_bytes
```

---

## My recommendation for **your project**

For your current **account-service + transaction-service + Redis + PostgreSQL Kubernetes project**, follow this exact order:

```text
1. kube-prometheus-stack
2. Loki
3. Alloy
4. Port-forward Grafana
5. Add Loki datasource
6. Explore metrics
7. Explore application logs
8. Create dashboard
```

**One important correction to your learning path:** don't think of this as only **"Prometheus + Grafana + Loki"**. The real production flow is:

> **Prometheus = metrics**
> **Grafana = visualization**
> **Loki = log storage/query**
> **Alloy = log collector/forwarder**

If you want, I can next give you the **exact command-by-command setup for your existing `Bank-project`**, including **Grafana dashboards for `account-service` and `transaction-service` and testing logs by intentionally crashing a pod**.

[1]: https://prometheus-community.github.io/helm-charts/?utm_source=chatgpt.com "Prometheus Community Kubernetes Helm Charts | helm-charts"
[2]: https://grafana.com/docs/grafana/latest/setup-grafana/installation/kubernetes/?utm_source=chatgpt.com "Deploy Grafana on Kubernetes | Grafana documentation"
[3]: https://grafana.com/docs/loki/latest/setup/install/helm/install-monolithic/?utm_source=chatgpt.com "Install the monolithic Helm chart | Grafana Loki documentation"
[4]: https://grafana.com/docs/alloy/latest/monitor/monitor-kubernetes-logs/?plcmt=products-nav&utm_source=chatgpt.com "Monitor Kubernetes logs with Grafana Alloy | Grafana Alloy documentation"
