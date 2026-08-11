# k8s-nginx-monitoring-stack

End-to-end Kubernetes observability stack on **minikube** — an NGINX web app exposed through an **Ingress**, instrumented with a **Prometheus exporter sidecar**, scraped by **Prometheus**, and visualized in **Grafana**.

This project ties together the core Kubernetes building blocks — **Deployment, Service, Ingress, ConfigMap** — with a production-style **monitoring pipeline** (Prometheus Operator + Grafana via `kube-prometheus-stack`).

![NGINX served through Ingress](screenshots/04-nginx-welcome-page.png)

---

## Tech Stack

| Layer | Tool |
|-------|------|
| Orchestration | Kubernetes (minikube) |
| Ingress | ingress-nginx controller |
| Workload | NGINX (`nginx:1.27-alpine`) |
| Metrics exporter | `nginx/nginx-prometheus-exporter` (sidecar) |
| Monitoring | Prometheus (`kube-prometheus-stack`) |
| Dashboards | Grafana |
| Package manager | Helm |

---

## Architecture

```
                    ┌──────────────┐
   Browser  ──────► │   Ingress    │  (ingress-nginx controller)
 nginx.local        │ host routing │
                    └──────┬───────┘
                           │
                    ┌──────▼───────┐
                    │   Service    │  (ClusterIP: port 80 + 9113)
                    └──────┬───────┘
                           │
                 ┌─────────▼──────────┐
                 │  nginx Deployment  │  (replicas: 2)
                 │  ┌──────┐ ┌──────┐ │
                 │  │nginx │ │export│ │  ◄── 2 containers per pod
                 │  │ :80  │ │:9113 │ │      (nginx + prometheus-exporter sidecar)
                 │  └──────┘ └──────┘ │
                 └─────────┬──────────┘
                           │ metrics scrape (/stub_status → :9113)
              ┌────────────▼─────────────┐
              │  Prometheus  ──►  Grafana │  (kube-prometheus-stack)
              │   (ServiceMonitor)        │
              └──────────────────────────┘
```

Full breakdown in [`docs/architecture.md`](docs/architecture.md).

---

## Repository Structure

```
k8s-nginx-monitoring-stack/
├── README.md
├── .gitignore
├── manifests/
│   ├── 01-nginx-configmap.yaml       # nginx.conf with /stub_status enabled
│   ├── 02-nginx-deployment.yaml      # nginx + exporter sidecar (2 replicas)
│   ├── 03-nginx-service.yaml         # exposes port 80 (web) + 9113 (metrics)
│   ├── 04-nginx-ingress.yaml         # host-based routing: nginx.local
│   └── 05-nginx-servicemonitor.yaml  # tells Prometheus to scrape nginx
├── docs/
│   └── architecture.md
└── screenshots/
```

---

## Prerequisites

- minikube + kubectl
- Helm 3
- A running Docker driver (Windows 11 + Docker Desktop used here)

---

## Step-by-Step Guide

### Phase 1 — minikube & Ingress controller

```bash
minikube start --driver=docker --memory=4096 --cpus=2
minikube addons enable ingress
kubectl get pods -n ingress-nginx      # wait for controller = Running
```

### Phase 2 — Deploy NGINX (Deployment + Service + Ingress)

```bash
kubectl apply -f manifests/01-nginx-configmap.yaml
kubectl apply -f manifests/02-nginx-deployment.yaml
kubectl apply -f manifests/03-nginx-service.yaml
kubectl apply -f manifests/04-nginx-ingress.yaml

kubectl get pods        # 2 pods, each 2/2 READY (nginx + exporter)
kubectl get svc,ingress
```

![Manifests applied](screenshots/01-nginx-manifests-applied.png)

**Access on Windows (Docker driver):** the ingress isn't directly reachable, so two things are required —

1. Keep a tunnel alive in a separate terminal:
   ```bash
   minikube tunnel
   ```
   ![minikube tunnel](screenshots/02-minikube-tunnel-started.png)

2. Add a hosts entry (`C:\Windows\System32\drivers\etc\hosts`, edited as Administrator):
   ```
   127.0.0.1  nginx.local
   ```
   ![hosts file](screenshots/03-hosts-file-entry.png)

Now open **http://nginx.local** → the NGINX welcome page confirms Ingress → Service → Deployment routing works.

### Phase 3 — Prometheus + Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace

kubectl get pods -n monitoring          # wait until all Running
```

![Helm install kube-prometheus-stack](screenshots/05-helm-install-prometheus-stack.png)

Register the NGINX exporter with Prometheus via a ServiceMonitor:

```bash
kubectl apply -f manifests/05-nginx-servicemonitor.yaml
```

![ServiceMonitor applied](screenshots/06-servicemonitor-applied.png)

Access Grafana:

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

![Grafana port-forward](screenshots/07-grafana-port-forward.png)

Get the admin password:

```bash
kubectl get secret -n monitoring monitoring-grafana \
  -o jsonpath="{.data.admin-password}" | base64 -d
```

![Grafana admin password](screenshots/08-grafana-admin-password.png)

Log in at **http://localhost:3000** (user: `admin`):

![Grafana login](screenshots/09-grafana-login.png)

### Verify the pipeline

In Grafana **Explore → Prometheus**, query the NGINX metrics. Generating load makes the request count spike per pod:

```bash
for i in $(seq 1 500); do curl -s http://nginx.local > /dev/null; done
```

```promql
nginx_http_requests_total
nginx_connections_active
```

![NGINX metrics in Prometheus](screenshots/10-prometheus-nginx-metrics.png)

The built-in **Node Exporter / Nodes** dashboard also confirms cluster-level metrics flowing end-to-end:

![Node Exporter dashboard](screenshots/11-grafana-node-exporter-dashboard.png)

---

## Cleanup

```bash
helm uninstall monitoring -n monitoring
kubectl delete -f manifests/
minikube stop        # or: minikube delete
```

---

## Key Learnings

- **Sidecar pattern**: nginx and the exporter run as two containers in one pod. Because containers in a pod share a network namespace, the exporter reaches nginx over `localhost:80` — no extra Service needed.
- **ServiceMonitor label matching**: `kube-prometheus-stack`'s Prometheus only discovers ServiceMonitors carrying the `release: monitoring` label. Miss this label and the target silently never appears — a classic "metrics not showing up" trap.
- **Named ports matter**: the ServiceMonitor references the Service port by *name* (`metrics`), not number, so the Service must name its `9113` port.
- **Windows + Docker driver ingress access**: `minikube ip` isn't directly routable; `minikube tunnel` **plus** a `hosts` entry pointing the ingress host at `127.0.0.1` is required. Missing either breaks browser access.
- **`/stub_status` is the source of truth**: the exporter is useless unless nginx's config enables the `stub_status` endpoint — the ConfigMap wiring is the critical link.
- **Verifying with load**: firing a burst of `curl` requests and watching the counter climb in Grafana is the fastest way to prove the whole scrape pipeline is live.

---

## Author

**Mehedi** — aspiring DevOps / SRE engineer
GitHub: [github.com/mehedi4475](https://github.com/mehedi4475)
