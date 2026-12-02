# K3d + Prometheus + Grafana on GitHub Codespaces

## Goal
Create a K3d Kubernetes cluster in GitHub Codespaces, install the Prometheus Community `kube-prometheus-stack` chart with Helm, explicitly enable kube-state-metrics, scale monitoring workloads, and open Grafana through Codespaces port forwarding.

> This is a lab setup. The two-replica settings consume more CPU and memory. If the Codespace is small, start with one replica, confirm everything is healthy, and then scale up.

## 1. Create a GitHub Codespace
1. Push/open this repository in GitHub.
2. Select **Code → Codespaces → Create codespace on main**.
3. Open the Codespaces terminal.
4. Capture screenshot `01-codespace-terminal.png`.

## 2. Check Docker and install tools
K3d requires a working Docker daemon and kubectl. Run:

```bash
docker version
docker info
```

If Docker reports that it cannot connect to the daemon, the Codespace does not currently have a usable Docker daemon. Resolve Docker-in-Docker/privileged-container availability for that Codespace before continuing; K3d cannot run without Docker.

Install kubectl (if missing):

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
kubectl version --client
```

Install K3d:

```bash
curl -s https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh | bash
k3d version
```

Install Helm 3 (if missing):

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
helm version
```

Capture screenshot `02-docker-version.png`.

## 3. Create the K3d cluster
For this lab, create one server and two agent nodes:

```bash
k3d cluster create monitoring-lab --servers 1 --agents 2
kubectl cluster-info
kubectl get nodes -o wide
```

Wait until all nodes show `Ready`. Capture `03-k3d-cluster-created.png` and `04-kubernetes-nodes.png`.

If resources are constrained, use `--agents 1` or remove the two-replica overrides until the lab is stable.

## 4. Add the Helm repository
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack
```

Capture `05-helm-repositories.png`.

## 5. Create monitoring namespace
```bash
kubectl create namespace monitoring
```

## 6. Review the values files
Keep `prometheus-values.yaml` and `grafana-values.yaml` in the repository root. The key setting requested in the task is:

```yaml
kubeStateMetrics:
  enabled: true
```

The chart is a combined stack. It deploys Prometheus, Grafana, kube-state-metrics, node-exporter, Alertmanager and the Prometheus Operator. The two values files are both passed to the same Helm release.

Before installing, inspect the chart defaults if needed:

```bash
helm show values prometheus-community/kube-prometheus-stack
```

## 7. Install Prometheus and Grafana using Helm
Run from the directory containing both values files:

```bash
helm upgrade --install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f prometheus-values.yaml \
  -f grafana-values.yaml
```

Check the release:

```bash
helm list -n monitoring
kubectl get pods -n monitoring
kubectl get deployments,statefulsets,daemonsets -n monitoring
```

Wait for workloads to become ready. Capture `06-prometheus-installed.png` and `07-grafana-installed.png`.

## 8. Verify kube-state-metrics is enabled and running
Check the Helm values:

```bash
helm get values monitoring -n monitoring
```

Check the pod and service:

```bash
kubectl get pods -n monitoring | grep kube-state-metrics
kubectl get svc -n monitoring | grep kube-state-metrics
```

Check Prometheus targets after opening the Prometheus UI (optional port-forward):

```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open port **9090** in the Codespaces Ports tab. In Prometheus, go to **Status → Targets** and confirm the kube-state-metrics target is **UP**. You can also query:

```promql
kube_pod_info
```

Capture `08-kube-state-metrics.png`.

## 9. Scale monitoring workloads
The values files configure two replicas for Prometheus, Alertmanager and Grafana. kube-state-metrics is enabled and node-exporter is a DaemonSet (normally one pod per eligible node, so do not scale it like a Deployment).

Apply the values again to ensure desired replica counts:

```bash
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f prometheus-values.yaml \
  -f grafana-values.yaml
```

For other ordinary Deployments in the namespace, inspect first:

```bash
kubectl get deployments -n monitoring
```

If the task specifically requires every Deployment to have two replicas, you may run:

```bash
kubectl scale deployment --all --replicas=2 -n monitoring
```

Note: this last command changes live Deployment replica counts and may be reverted by a later Helm upgrade or controller reconciliation. Prefer configuring replicas in Helm values. Do not indiscriminately scale DaemonSets; they are designed to run per node. Check actual replica readiness:

```bash
kubectl get pods -n monitoring -o wide
kubectl get deployments,statefulsets,daemonsets -n monitoring
```

Capture `09-pods-running.png`.

## 10. Open Grafana in GitHub Codespaces
In a new terminal tab, run:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

In the Codespaces **Ports** tab, find port **3000** and click **Open in Browser**. If prompted, set the port visibility to **Private**.

Login:
- Username: `admin`
- Password: `ChangeMe-For-Lab-Only` (from `grafana-values.yaml`)

For a real/shared environment, replace this lab password and do not commit credentials to Git.

Capture `10-grafana-login.png`.

## 11. Check Grafana dashboards
1. In Grafana, open **Dashboards → Browse**.
2. Open an available Kubernetes / Kubernetes Compute Resources dashboard.
3. Select the Prometheus datasource if prompted.
4. Confirm panels show node, namespace, pod and workload metrics.
5. Capture `11-grafana-dashboard.png`.

## 12. Final validation checklist
```bash
kubectl get nodes
kubectl get pods -n monitoring
kubectl get svc -n monitoring
helm status monitoring -n monitoring
```

Expected:
- K3d nodes are `Ready`.
- Monitoring pods are `Running` or `Completed` where appropriate.
- Prometheus and Grafana services exist.
- kube-state-metrics pod/service exist.
- Prometheus target for kube-state-metrics is `UP`.
- Grafana opens through Codespaces port 3000 and dashboards display metrics.

## 13. Screenshot evidence
Save genuine screenshots from your own Codespace terminal/browser into `screenshots/` using these exact names:

| File | What to capture |
|---|---|
| 01-codespace-terminal.png | Codespace terminal and repository |
| 02-docker-version.png | `docker version`, `k3d version`, `helm version` |
| 03-k3d-cluster-created.png | Successful `k3d cluster create` |
| 04-kubernetes-nodes.png | `kubectl get nodes -o wide` showing Ready |
| 05-helm-repositories.png | Helm repo list/update |
| 06-prometheus-installed.png | Helm release and Prometheus resources |
| 07-grafana-installed.png | Grafana pod/service |
| 08-kube-state-metrics.png | kube-state-metrics pod and Prometheus target UP |
| 09-pods-running.png | Monitoring pods and replica counts |
| 10-grafana-login.png | Grafana login page in Codespaces |
| 11-grafana-dashboard.png | Grafana Kubernetes dashboard with data |

Do not use mock screenshots as execution evidence. Capture them after each step succeeds.

## 14. Cleanup (only when finished)
This deletes the lab cluster and its workloads:

```bash
k3d cluster delete monitoring-lab
```

## Useful references
- K3d documentation: https://k3d.io/
- K3d quick start: https://k3d.io/stable/
- kube-prometheus-stack chart: https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
- Prometheus Community Helm repository: https://prometheus-community.github.io/helm-charts

## Team-leader explanation
“I created a Kubernetes cluster using K3d inside GitHub Codespaces. I used Helm to deploy the kube-prometheus-stack, which includes Prometheus, Grafana, kube-state-metrics, node-exporter and Alertmanager. I explicitly enabled kube-state-metrics in the Helm values, configured replicas for the monitoring workloads, validated the pods and Prometheus scrape target, and accessed Grafana through Codespaces port forwarding to view Kubernetes metrics.”
