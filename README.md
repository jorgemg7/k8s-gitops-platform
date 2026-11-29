[README.md](https://github.com/user-attachments/files/35580115/README.md)
# k8s-gitops-platform

Plataforma Kubernetes en AWS **operada con GitOps**, con **observabilidad completa** (métricas, alertas y logs) y un **laboratorio de incidencias** documentado con runbooks.

Todo el estado de la plataforma vive en este repositorio: un commit despliega, y cualquier cambio manual en el clúster se revierte solo.

![Dashboard durante una incidencia](docs/img/grafana-dashboard-incidencia.png)

## Arquitectura

```mermaid
flowchart LR
    dev[Desarrollador] -->|git push / PR| gh[GitHub<br/>k8s-gitops-platform]
    gh -->|CI: helm lint, kubeconform, Trivy| ci[GitHub Actions]

    subgraph aws[AWS · eu-north-1]
      subgraph ec2[EC2 · Amazon Linux 2023 · k3s]
        argo[Argo CD<br/>app-of-apps] -->|sync| demo[demo-app<br/>podinfo x2]
        argo --> mon[kube-prometheus-stack<br/>Prometheus · Alertmanager · Grafana]
        argo --> loki[Loki]
        argo --> alloy[Alloy]
        alloy -->|logs| loki
        mon -->|scrape /metrics| demo
        traefik[Traefik Ingress] --> demo
      end
      sg[Security Group<br/>22 y 80 solo mi IP · salida solo 80/443]
      cw[CloudWatch alarm<br/>StatusCheckFailed → SNS]
      ecr[ECR<br/>tags inmutables · scan on push]
    end

    gh -->|pull| argo
    user[Usuario] -->|HTTP| sg --> traefik
    admin[Admin] -->|túnel SSH| argo
    admin -->|túnel SSH| mon
```

## Qué demuestra

| Área | Implementación |
|---|---|
| **Kubernetes** | k3s en EC2, namespaces, Ingress, sondas de salud, réplicas, límites de recursos |
| **Helm** | Chart propio `charts/demo-app` con plantillas de ServiceMonitor, PrometheusRule, dashboard y NetworkPolicy |
| **Ansible** | `ansible/site.yml` reconstruye el nodo completo (swap, k3s, Helm, Argo CD, app raíz) de forma idempotente |
| **Argo CD / GitOps** | Patrón *app-of-apps*: `argocd/root-app.yaml` crea todas las apps de `argocd/apps/`. Auto-sync, prune y self-heal |
| **Observabilidad** | Prometheus + Grafana + Alertmanager, Loki + Alloy para logs, dashboard y alertas propias versionadas en Git |
| **Troubleshooting** | Laboratorio de incidencias con [runbooks](docs/runbooks/) |
| **CI/CD** | GitHub Actions: `helm lint`, validación con kubeconform, escaneo de configuración e imagen con Trivy |
| **Seguridad** | Ver sección siguiente |

## Seguridad

- **Pods endurecidos**: sin root (`runAsNonRoot`), sin escalada de privilegios, `capabilities: drop ALL`, `seccomp RuntimeDefault`, sistema de ficheros de solo lectura.
- **Pod Security Standards `restricted`** aplicados al namespace `demo` desde Argo CD.
- **NetworkPolicy** de denegación por defecto: solo entra tráfico del Ingress y de Prometheus.
- **Secrets de Kubernetes cifrados en reposo** (`k3s --secrets-encryption`).
- **Sin secretos en Git**: la contraseña de Grafana se lee de un Secret creado fuera del repo.
- **Acceso de administración sin exponer puertos**: Argo CD y Grafana solo por túnel SSH.
- **Security Group mínimo**: entrada 22/80 solo desde mi IP; salida restringida a 80/443 (git usa SSH por el puerto 443 de GitHub).
- **Deploy key** de GitHub con acceso a un solo repositorio, en lugar de tokens personales.
- **IMDSv2 obligatorio**, rol IAM de mínimos privilegios, EBS cifrado.

## Laboratorio de incidencias

| # | Incidencia | Cómo se detecta | Runbook |
|---|---|---|---|
| 1 | La app devuelve errores 5xx | Alerta `DemoAppHighErrorRate` + panel *% de errores* | [01](docs/runbooks/01-errores-5xx.md) |
| 2 | Límite de memoria demasiado bajo → OOMKilled / CrashLoopBackOff | Alerta `DemoAppRestarting` + `kubectl describe` | [02](docs/runbooks/02-oomkilled-crashloop.md) |
| 3 | El proceso se cae (panic) | Alerta `DemoAppRestarting` + logs en Loki | [03](docs/runbooks/03-caida-proceso-panic.md) |
| 4 | Cambio manual en el clúster (drift) | Argo CD *OutOfSync* → self-heal lo revierte | — |

## Estructura

```
argocd/root-app.yaml        App raíz (app-of-apps)
argocd/apps/                demo, monitoring, loki, alloy
charts/demo-app/            Chart Helm de la app + dashboard, alertas, NetworkPolicy
ansible/                    Playbook de bootstrap del nodo
.github/workflows/ci.yml    CI: lint, validación y escaneo de seguridad
docs/runbooks/              Runbooks de las incidencias
```

## Cómo reproducirlo

```bash
# 1. Crear una EC2 (m7i-flex.large, Amazon Linux 2023, 30 GB gp3 cifrado, IMDSv2)
# 2. Bootstrap con Ansible desde tu equipo
cd ansible
cp inventory.example.ini inventory.ini   # pon la IP de la instancia
ansible-playbook site.yml -e grafana_admin_password='...'
# 3. Argo CD sincroniza el resto desde este repo
```

Acceso a las consolas por túnel:

```bash
ssh -i ~/.ssh/k8s-gitops.pem -L 8080:localhost:8080 -L 3000:localhost:3000 ec2-user@<IP>
kubectl port-forward svc/argocd-server -n argocd 8080:443 &
kubectl port-forward svc/monitoring-grafana -n monitoring 3000:80 &
```

## Capturas

**Argo CD · las 5 apps gestionadas desde Git (app-of-apps)**
![Argo CD apps](docs/img/argocd-apps.png)

**Argo CD · árbol de recursos de la app demo** (Deployment, pods, Service, Ingress, ServiceMonitor, PrometheusRule, NetworkPolicy, dashboard)
![Árbol de demo](docs/img/argocd-arbol-demo.png)

**Incidencia 1 · el % de errores 5xx cruza el umbral del 5 %**
![Dashboard durante la incidencia](docs/img/grafana-dashboard-incidencia.png)

**La alerta `DemoAppHighErrorRate` se dispara**
![Alerta en Firing](docs/img/alerta-firing.png)

**Incidencia 3 · Loki muestra la causa de los reinicios**
![Logs del panic en Loki](docs/img/loki-panic.png)

**Pod Security Standards · el clúster rechaza un contenedor inseguro**
![Pod rechazado por PodSecurity restricted](docs/img/pod-security-rechazo.png)

**Ansible · ejecución idempotente (`changed=0`, `failed=0`)**
![PLAY RECAP de Ansible](docs/img/ansible-recap.png)

**CI · GitHub Actions en verde**
![CI en verde](docs/img/ci-verde.png)

## Coste

Desplegado con los créditos del plan gratuito de AWS: una `m7i-flex.large` encendida solo mientras se trabaja, sin NAT Gateway ni balanceador.

## Próximos pasos

- Service mesh (Linkerd) con mTLS entre servicios.
- Despliegue en EKS con varios nodos (PodDisruptionBudget, HPA).
- External Secrets Operator + AWS SSM Parameter Store.
- Firma de imágenes con cosign y verificación en admisión (Kyverno).
