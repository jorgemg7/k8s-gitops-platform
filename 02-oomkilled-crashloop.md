# Runbook 02 · Pods en OOMKilled / CrashLoopBackOff

| Campo | Valor |
|---|---|
| Alerta | `DemoAppRestarting` (severity: warning) |
| Condición | Más de 2 reinicios de un contenedor en 10 min |
| Servicio | `demo-app` (podinfo) · namespace `demo` |

## Síntomas
- Argo CD: la app `demo` aparece **Progressing / Degraded**.
- Dashboard: el panel *Reinicios (10 min)* se pone en rojo.
- El servicio sigue respondiendo: el *rolling update* no retira los pods antiguos hasta que los nuevos están listos.

## Diagnóstico
```bash
kubectl get pods -n demo
kubectl describe pod -n demo -l app.kubernetes.io/name=demo-app | grep -A5 "Last State"
kubectl get events -n demo --sort-by=.lastTimestamp | tail -10
```
Buscar `Reason: OOMKilled` y el estado `CrashLoopBackOff`.
Comparar el límite configurado con el consumo real en Grafana:
```promql
max by (pod) (container_memory_working_set_bytes{namespace="demo",container!=""})
```

## Causa raíz (laboratorio)
Un commit bajó `resources.limits.memory` a `8Mi`, por debajo de lo que necesita la app para arrancar.

## Resolución
- Restaurar el límite en `charts/demo-app/values-dev.yaml` (`memory: 128Mi`) con un commit o un `git revert`.
- Argo CD sincroniza y los pods nuevos arrancan.

## Verificación
- `kubectl get pods -n demo`: todos en `Running` y `READY 1/1`.
- Argo CD: **Synced / Healthy**. La alerta vuelve a **Normal**.

## Prevención
- Definir los límites a partir del consumo observado en Grafana, con margen.
- Revisar los cambios de `resources` en las PR.
