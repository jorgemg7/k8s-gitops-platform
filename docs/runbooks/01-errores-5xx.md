# Runbook 01 · Tasa de errores 5xx alta

| Campo | Valor |
|---|---|
| Alerta | `DemoAppHighErrorRate` (severity: warning) |
| Condición | Más del 5 % de las peticiones devuelven 5xx durante 2 min |
| Servicio | `demo-app` (podinfo) · namespace `demo` |

## Síntomas
- Dashboard **Demo App - Salud del servicio**: el panel *% de errores 5xx* cruza la línea roja del 5 %.
- La latencia p95 y los pods listos pueden seguir normales: el servicio responde rápido, pero con error.

## Diagnóstico
1. Confirmar el alcance en Grafana → Explore (Prometheus):
   ```promql
   sum by (status) (rate(http_requests_total{namespace="demo"}[2m]))
   ```
2. Comprobar que los pods están sanos:
   ```bash
   kubectl get pods -n demo
   kubectl logs -n demo -l app.kubernetes.io/name=demo-app --tail=50
   ```
3. Revisar si hubo un despliegue reciente: Argo CD → app `demo` → *History and rollback*.

## Resolución
- Si coincide con un despliegue: revertir el commit en Git (`git revert`) y dejar que Argo CD sincronice.
- Si es tráfico anómalo contra un endpoint: identificar el origen en los logs y limitarlo.

## Verificación
- *% de errores 5xx* vuelve por debajo del 5 % y la alerta pasa a **Normal**.

## Simulación usada en el laboratorio
```bash
for i in $(seq 1 300); do curl -s -o /dev/null http://<IP>.nip.io/status/500; sleep 1; done
```
