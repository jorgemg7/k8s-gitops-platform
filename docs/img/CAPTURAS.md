# Capturas a hacer (guárdalas aquí con estos nombres)

1. `argocd-apps.png` — Argo CD: pantalla Applications con root, demo, monitoring, loki y alloy en Synced/Healthy.
2. `argocd-arbol-demo.png` — Argo CD: árbol de la app demo (Deployment, Pods, Service, Ingress, ServiceMonitor...).
3. `grafana-dashboard-incidencia.png` — Dashboard "Demo App - Salud del servicio" con el % de errores por encima de la línea roja.
4. `alerta-firing.png` — Grafana → Alerting → Alert rules con DemoAppHighErrorRate o DemoAppRestarting en Firing.
5. `loki-panic.png` — Grafana Explore con Loki: {namespace="demo"} |= "panic".
6. `ci-verde.png` — GitHub → Actions: el workflow CI en verde.
7. `kubectl-describe-oom.png` — Terminal con kubectl describe mostrando OOMKilled (opcional).
