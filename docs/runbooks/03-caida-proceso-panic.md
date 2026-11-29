# Runbook 03 · Caída del proceso (panic) y reinicios del pod

| Campo | Valor |
|---|---|
| Alerta | `DemoAppRestarting` (severity: warning) |
| Condición | Más de 2 reinicios de un contenedor en 10 min |
| Servicio | `demo-app` (podinfo) · namespace `demo` |
| Señales usadas | Métricas (Prometheus) + logs (Loki) + eventos (Kubernetes) |

## Síntomas
- Dashboard **Demo App - Salud del servicio**: *Reinicios (10 min)* en rojo; *Pods listos* baja de forma intermitente.
- El servicio sigue respondiendo: con 2 réplicas, mientras un pod se reinicia el otro atiende el tráfico.

## Diagnóstico
1. Ver qué pods se reinician y cuántas veces:
   ```bash
   kubectl get pods -n demo
   kubectl describe pod -n demo -l app.kubernetes.io/name=demo-app | grep -A5 "Last State"
   ```
   `Last State: Terminated` con `Exit Code` distinto de 0 (y sin `OOMKilled`) indica que el proceso terminó por sí mismo.
2. Buscar la causa en los logs (Grafana → Explore → Loki):
   ```logql
   {namespace="demo"} |= "panic"
   ```
   Resultado en el laboratorio: `"caller": "http/panic.go:14", "msg": "Panic command received"`.
3. Ver los logs del contenedor anterior al reinicio:
   ```bash
   kubectl logs -n demo <pod> --previous
   ```

## Causa raíz (laboratorio)
Peticiones al endpoint `/panic` de podinfo, que termina el proceso a propósito.

## Resolución
- Kubernetes reinicia el contenedor automáticamente (`restartPolicy: Always`).
- En un caso real: identificar el origen de las peticiones en los logs y bloquear o corregir el endpoint; si el fallo llega con un despliegue, revertir el commit en Git.

## Verificación
- Los reinicios dejan de crecer y la alerta vuelve a **Normal** cuando sale de la ventana de 10 min.
- `kubectl get pods -n demo`: todos en `Running` y `READY 1/1`.

## Lecciones
- Las réplicas (`replicaCount: 2`) y las sondas `/readyz` evitaron la caída del servicio.
- Métricas dicen **qué** pasa; logs dicen **por qué**.

## Simulación usada en el laboratorio
```bash
for i in 1 2 3 4; do curl -s -o /dev/null http://<IP>.nip.io/panic; sleep 30; done
```
