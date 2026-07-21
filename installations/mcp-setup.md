Yes 👍 I understand what you want:

**Kubernetes MCP Server → install inside your Kubernetes cluster → connect it to Kiro → use Kiro AI to inspect/manage your Kubernetes cluster.**

I recommend the **Helm + read-only RBAC + Kiro HTTP MCP** setup below.

> **Important:** MCP is not a Kubernetes add-on like Prometheus. It is an MCP server that talks to the Kubernetes API. The Kubernetes MCP project provides a Helm chart and supports Streamable HTTP at `/mcp`; Kiro supports remote MCP servers through a URL configuration. ([GitHub][1])

---

# Architecture

```text
Kiro
  |
  | HTTP MCP
  v
Kubernetes MCP Server
  |
  | ServiceAccount + RBAC
  v
Kubernetes API Server
  |
  v
Pods / Deployments / Services / Events
```

---

# Step 1: Check your Kubernetes cluster

```bash
kubectl get nodes
```

Expected:

```text
NAME       STATUS   ROLES    AGE   VERSION
...
```

Check Helm:

```bash
helm version
```

If you are using your **Bank-project Kubernetes cluster**, first verify:

```bash
kubectl config current-context
```

---

# Step 2: Create MCP namespace

```bash
kubectl create namespace mcp
```

If namespace already exists:

```text
Error from server (AlreadyExists)
```

No problem.

Verify:

```bash
kubectl get ns mcp
```

---

# Step 3: Create read-only ServiceAccount

**Do not give MCP your admin kubeconfig.**

Create a dedicated Kubernetes identity:

```bash
kubectl create serviceaccount mcp-viewer -n mcp
```

The official Kubernetes MCP setup recommends a dedicated ServiceAccount with limited permissions rather than using admin credentials. ([GitHub][2])

---

# Step 4: Give read-only Kubernetes access

For learning/debugging, give **cluster-wide read-only access**:

```bash
kubectl create clusterrolebinding mcp-viewer-crb \
  --clusterrole=view \
  --serviceaccount=mcp:mcp-viewer
```

Verify:

```bash
kubectl auth can-i list pods \
  --as=system:serviceaccount:mcp:mcp-viewer \
  --all-namespaces
```

Expected:

```text
yes
```

Also verify write permission:

```bash
kubectl auth can-i create deployments \
  --as=system:serviceaccount:mcp:mcp-viewer \
  -n default
```

Expected:

```text
no
```

**This is important because Kiro AI should not accidentally modify your cluster.**

---

# Step 5: Install Kubernetes MCP Server using Helm

The official chart is available as an OCI Helm chart. ([GitHub][1])

Run:

```bash
helm upgrade --install kubernetes-mcp-server \
  oci://ghcr.io/containers/charts/kubernetes-mcp-server \
  --namespace mcp \
  --set serviceAccount.create=false \
  --set serviceAccount.name=mcp-viewer \
  --set rbac.create=false \
  --set ingress.enabled=false \
  --set config.read_only=true \
  --set config.stateless=true \
  --set config.cluster_provider_strategy=in-cluster
```

### What this command does

```text
serviceAccount.create=false
```

Uses our existing `mcp-viewer` ServiceAccount.

```text
serviceAccount.name=mcp-viewer
```

Runs the MCP server with that identity.

```text
rbac.create=false
```

Helm does not create its own RBAC permissions.

```text
config.read_only=true
```

MCP itself disables Kubernetes write operations.

```text
config.cluster_provider_strategy=in-cluster
```

MCP talks to the Kubernetes API from inside the cluster.

```text
ingress.enabled=false
```

We do not expose MCP publicly.

---

# Step 6: Check MCP pod

```bash
kubectl get pods -n mcp
```

Expected:

```text
NAME                                      READY   STATUS    RESTARTS   AGE
kubernetes-mcp-server-xxxxxxxxxx-xxxxx   1/1     Running   0          1m
```

Check Service:

```bash
kubectl get svc -n mcp
```

Expected:

```text
NAME                    TYPE        CLUSTER-IP   PORT(S)
kubernetes-mcp-server   ClusterIP   ...          8080/TCP
```

Check logs:

```bash
kubectl logs -n mcp \
  deployment/kubernetes-mcp-server
```

---

# Step 7: Port-forward MCP to your Windows machine

Because **Kiro is running on your laptop**, create a local connection:

```bash
kubectl port-forward \
  -n mcp \
  svc/kubernetes-mcp-server \
  8080:8080
```

Keep this terminal **running**.

You should see:

```text
Forwarding from 127.0.0.1:8080 -> 8080
```

### Important

Do **not close this terminal**.

Your architecture now is:

```text
Kiro
  |
  | localhost:8080
  v
kubectl port-forward
  |
  v
MCP Service
  |
  v
Kubernetes API
```

The MCP server supports Streamable HTTP on `/mcp`. ([GitHub][1])

---

# Step 8: Configure MCP in Kiro

In your Kiro project, create:

```text
.kiro/settings/mcp.json
```

Add:

```json
{
  "mcpServers": {
    "kubernetes": {
      "url": "http://localhost:8080/mcp",
      "disabled": false
    }
  }
}
```

Kiro's MCP configuration supports remote MCP servers using a `url` field, and workspace MCP configuration is supported under `.kiro/settings/mcp.json`. ([Kiro][3])

---

# Step 9: Restart/reload Kiro

Close and reopen Kiro.

Or go to:

```text
Kiro
 → Settings
 → Agent
 → MCP
```

You should see:

```text
kubernetes
```

Status should be:

```text
Connected
```

Kiro's MCP settings also allow adding an HTTP server through the Agent MCP settings UI. ([Kiro][4])

---

# Step 10: Test from Kiro

Now ask Kiro:

```text
List all Kubernetes namespaces in my cluster.
```

Then:

```text
List all pods in all namespaces.
```

Then:

```text
Show me all pods that are not Running or Completed.
```

Then:

```text
Check the health of my Kubernetes cluster and identify warning events.
```

The Kubernetes MCP server includes Kubernetes resource, event, pod, and cluster-health tooling. ([GitHub][1])

---

# 🔥 Test your Bank Project

For your **Bank-project**, ask Kiro:

```text
Check the health of my Bank-project Kubernetes workloads.
```

Then:

```text
Check account-service and transaction-service pods.
Show me restart counts, recent warning events, and pod logs for unhealthy pods.
Do not modify anything.
```

For your KEDA setup:

```text
Inspect account-service-scaledobject.
Explain why ACTIVE is False and check the Redis trigger configuration.
Do not modify anything.
```

This is exactly where **Kubernetes MCP + Kiro will be useful for your DevOps learning**.

---

# ⚠️ Important: Keep it read-only first

I strongly recommend **do not enable write access initially**.

The Kubernetes MCP server has tools that can create/update/delete resources and install Helm charts, but its `--read-only`/`read_only` configuration disables write operations. ([GitHub][1])

Your current setup is:

```text
Kiro AI
   ↓
Kubernetes MCP
   ↓
read_only = true
   ↓
ServiceAccount: mcp-viewer
   ↓
ClusterRole: view
```

**Safe setup ✅**

---

## My recommendation for you

Since you are currently learning **Kubernetes, Helm, KEDA, Prometheus, Grafana, Loki and ArgoCD**, I suggest this exact order:

1. **Read-only Kubernetes MCP** ← do this now
2. Use Kiro for pod troubleshooting
3. Add **Helm toolset**
4. Add **ArgoCD MCP**
5. Add **Prometheus/Grafana MCP**
6. Later create a **separate write-enabled MCP ServiceAccount**

If you want, I can next give you the **exact copy-paste commands for your Bank-project Minikube/Kubernetes setup**, including **MCP + Kiro + KEDA + Prometheus/Grafana troubleshooting workflow**.

[1]: https://github.com/containers/kubernetes-mcp-server?utm_source=chatgpt.com "GitHub - containers/kubernetes-mcp-server: Model Context Protocol (MCP) server for Kubernetes and OpenShift · GitHub"
[2]: https://github.com/containers/kubernetes-mcp-server/blob/main/docs/getting-started-kubernetes.md?utm_source=chatgpt.com "kubernetes-mcp-server/docs/getting-started-kubernetes.md at main · containers/kubernetes-mcp-server · GitHub"
[3]: https://kiro.dev/docs/cli/mcp/configuration/?utm_source=chatgpt.com "Configuration - CLI - Docs - Kiro"
[4]: https://kiro.dev/docs/autonomous-agent/sandbox/mcp/?utm_source=chatgpt.com "Powers and MCP - Web - Docs - Kiro"
