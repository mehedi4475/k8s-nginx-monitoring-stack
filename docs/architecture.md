# Architecture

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
                 │  │nginx │ │export│ │  ◄── প্রতি pod-এ ২টি container
                 │  │ :80  │ │:9113 │ │      (nginx + prometheus-exporter sidecar)
                 │  └──────┘ └──────┘ │
                 └─────────┬──────────┘
                           │ metrics scrape (/stub_status → :9113)
              ┌────────────▼─────────────┐
              │  Prometheus  ──►  Grafana │  (kube-prometheus-stack)
              │   (ServiceMonitor)        │
              └──────────────────────────┘
```

## Component flow

1. **Ingress** (`nginx.local`) হোস্ট-ভিত্তিক রাউটিং করে ট্র্যাফিক Service-এ পাঠায়।
2. **Service** দুটি port expose করে: `80` (web) এবং `9113` (metrics)।
3. **Deployment**-এর প্রতিটি pod-এ ২টি container:
   - `nginx` — মূল web server, `/stub_status` endpoint খোলা।
   - `nginx-exporter` — sidecar, `localhost:80/stub_status` পড়ে `:9113`-এ Prometheus format-এ metric দেয়।
4. **ServiceMonitor** (`release: monitoring` label) Prometheus Operator-কে nginx metrics scrape করতে বলে।
5. **Prometheus** metric জমা করে, **Grafana** dashboard-এ visualize করে।

## Key design decision

এক pod-এ nginx + exporter **sidecar pattern** ব্যবহার করা হয়েছে কারণ একই pod-এর container-রা network namespace শেয়ার করে — তাই exporter `localhost` দিয়েই nginx-এ পৌঁছাতে পারে, আলাদা Service লাগে না।
