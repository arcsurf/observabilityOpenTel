# Plan de upgrade del cluster: v1.30.14 → v1.36

Estado relevado el 2026-08-19 contra el cluster real (`kubernetes-admin@kubernetes`).

## 1. Estado actual del cluster

| | |
|---|---|
| Instalación | kubeadm, `ClusterConfiguration` en API `kubeadm.k8s.io/v1beta3` |
| Nodos | `k8s-master` (**único control-plane**), `k8s-worker1`, `k8s-worker2` |
| Versión actual | v1.30.14 (los 3 nodos) |
| SO | Ubuntu 24.04.3 LTS, kernel 6.8.0-137 |
| Container runtime | containerd 2.2.1 |
| CNI | Calico v3.27.0 |
| etcd | stacked (mismo nodo que el api-server, sin HA) |

**Cargas reales corriendo en el cluster** (no es un cluster de juguete):
- `awx`: AWX operator + Postgres + task + web (con estado, sin PDB)
- `traefik`: v3.5.3 (Ingress, NodePort 80/443)
- `metallb-system`: v0.15.2 (instalado, sin `IPAddressPool` configurado)
- `csi-nfs`: driver NFS (`nfsplugin:v4.12.1`) — del que dependen los PVC de Prometheus y Jaeger de este mismo repo
- `observability`: la stack que armamos en este repo (OTel Collector, Prometheus, Jaeger, Alertmanager)
- `default/whoami`: pod de prueba

## 2. Riesgos específicos de este cluster (no genéricos)

- **Single control-plane**: en cada hop, mientras se reinician `kube-apiserver`/`etcd`/`kube-controller-manager`/`kube-scheduler`, la API quedará inaccesible por segundos/minutos. Los pods que ya están corriendo **no se caen** (el kubelet sigue local), pero no hay `kubectl`, ni reconciliación, ni scheduling nuevo durante esa ventana. No hay forma de evitarlo sin agregar un segundo control-plane (fuera de alcance de este plan).
- **etcd sin HA**: el snapshot de etcd antes de cada hop no es opcional — es el único camino de rollback real.
- **Calico v3.27 solo está testeado hasta k8s 1.29** ([fuente](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements)). Ya estamos en el borde en 1.30; seguir subiendo k8s sin subir Calico deja el CNI en territorio no soportado.
- **Formato de config de kubeadm**: `v1beta3` (el que usa este cluster hoy) se deprecó en 1.31 y [se elimina en 1.34 o posterior](https://kubernetes.io/blog/2024/08/23/kubernetes-1-31-kubeadm-v1beta4/). Hay que migrar a `v1beta4` antes de llegar a 1.34.
- **Solo hay 2 workers**: al drenar uno para actualizarlo, el 100% de su carga se reprograma en el otro. Con AWX (Postgres incluido) + toda la stack de observability, hay que confirmar que el worker que queda tenga CPU/memoria de sobra antes de drenar.
- **Un solo `PodDisruptionBudget` en todo el cluster** (`calico-kube-controllers`). AWX, Traefik, MetalLB y nuestra propia stack no tienen PDB — un drain no tiene garantía de reprogramación ordenada más allá de lo que Kubernetes hace por default.
- **`alertmanager` usa `emptyDir`**: un `kubectl drain` sin `--delete-emptydir-data` va a fallar ahí. El dato que se pierde son solo silencios activos, no es crítico.
- **kubeadm no permite saltar más de una minor version por vez.** De 1.30 a 1.36 son **6 hops obligatorios**: 1.31 → 1.32 → 1.33 → 1.34 → 1.35 → 1.36.

## 3. Pre-requisitos antes de arrancar

- [ ] Definir ventana de mantenimiento por hop (no es realista pretender cero downtime de la API dado que no hay HA de control-plane; los workloads ya corriendo sí siguen respondiendo).
- [ ] Confirmar acceso SSH root/sudo a los 3 nodos (esta sesión de Claude **no tiene acceso SSH** a `192.168.0.100/101/102` — lo comprobé y rechaza la conexión. Todo lo de abajo se ejecuta a mano o con Claude en una sesión con acceso a los nodos).
- [ ] Espacio en disco libre en los 3 nodos (kubeadm descarga imágenes nuevas de cada componente en cada hop).
- [ ] Leer las "Urgent Upgrade Notes" del [CHANGELOG oficial](https://github.com/kubernetes/kubernetes/tree/master/CHANGELOG) de cada minor version destino antes de aplicarla — puede haber APIs deprecadas que afecten a AWX/Traefik/MetalLB (nuestros propios manifiestos en `k8s/opentelemetry/` usan solo `apps/v1`, `v1` y `rbac.authorization.k8s.io/v1`, todas GA estables — bajo riesgo).
- [ ] Plan de rollback: kubeadm no soporta downgrade. El único rollback real es restaurar el snapshot de etcd + reinstalar kubelet/kubeadm en la versión anterior en cada nodo.

## 4. Procedimiento por hop (repetir 6 veces: 1.31, 1.32, 1.33, 1.34, 1.35, 1.36)

No encadenar los 6 hops de una sentada. Completar uno, validar el cluster unos días, recién después seguir con el siguiente.

### Paso 0 — Antes de tocar nada

```bash
# En k8s-master
sudo etcdctl --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /root/backups/etcd-pre-upgrade-$(date +%F).db

sudo tar czf /root/backups/etc-kubernetes-$(date +%F).tar.gz /etc/kubernetes
```

- [ ] Snapshot de etcd + backup de `/etc/kubernetes` (comandos arriba)
- [ ] `kubeadm upgrade plan` en el master — confirma que el hop es válido y qué versiones están disponibles
- [ ] Checkpoint de compatibilidad de addons (Calico especialmente — ver sección 5) para la versión destino de este hop

### Paso 1 — Control plane (`k8s-master`)

```bash
# Repetir para cada minor: reemplazar X.Y por el destino del hop (ej: 1.31)
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm='1.X.Y-*'
sudo apt-mark hold kubeadm

sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.X.Y

# Solo en el hop 1.33 → 1.34 (antes de que kubeadm deje de aceptar v1beta3):
# sudo kubeadm config migrate --old-config /etc/kubernetes/kubeadm-config-backup.yaml \
#   --new-config /etc/kubernetes/kubeadm-config-v1beta4.yaml

sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet='1.X.Y-*' kubectl='1.X.Y-*'
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

- [ ] `kubectl get nodes` → `k8s-master` en `Ready` con la versión nueva antes de tocar los workers

### Paso 2 — Workers, de a uno (`k8s-worker1`, después `k8s-worker2`)

```bash
# Desde donde tengas kubectl (no hace falta ser el nodo a actualizar)
kubectl cordon k8s-workerN
kubectl top nodes   # confirmar que el worker que QUEDA tiene margen antes de drenar
kubectl drain k8s-workerN --ignore-daemonsets --delete-emptydir-data

# En el nodo k8s-workerN:
sudo apt-mark unhold kubeadm
sudo apt-get update
sudo apt-get install -y kubeadm='1.X.Y-*'
sudo apt-mark hold kubeadm

sudo kubeadm upgrade node

sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet='1.X.Y-*' kubectl='1.X.Y-*'
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet
```

```bash
kubectl uncordon k8s-workerN
```

- [ ] `kubectl get nodes` → `k8s-workerN` en `Ready` con la versión nueva antes de pasar al otro worker

### Paso 3 — Verificación post-hop (antes de dar el hop por cerrado)

- [ ] `kubectl get nodes` — los 3 en `Ready`, misma versión nueva
- [ ] `kubectl get pods -A | grep -v -E "Running|Completed"` — nada roto
- [ ] AWX responde (web/task), Traefik sirve, MetalLB sigue con sus speakers `Running`
- [ ] La stack de observability de este repo sigue accesible: `http://<nodo>:30090` (Prometheus), `http://<nodo>:30686` (Jaeger), `http://<nodo>:30093` (Alertmanager) — y los PVC de Prometheus/Jaeger sobre NFS siguen `Bound`

## 5. Compatibilidad de addons — checkpoints obligatorios

| Addon | Versión actual | Acción |
|---|---|---|
| **Calico** | v3.27.0 (testeado hasta k8s 1.29) | Antes de pasar de 1.30, revisar la [matriz de compatibilidad](https://docs.tigera.io/calico/latest/getting-started/kubernetes/requirements) y subir Calico a una versión que cubra el k8s destino de cada hop. Al llegar a 1.34+, la versión recomendada hoy es **Calico v3.32** (testeada contra 1.34/1.35/1.36). |
| MetalLB | v0.15.2 | Más tolerante a saltos de k8s (client-go de compat amplia), pero revisar release notes en cada hop igual. |
| Traefik | v3.5.3 | Ídem MetalLB. |
| csi-nfs | `nfsplugin:v4.12.1` | Ídem — y son los PVC de Prometheus/Jaeger de este repo los que dependen de este driver, así que probar los backends después de cada hop (paso 3). |
| Manifiestos de `k8s/opentelemetry/` (este repo) | — | Usan solo `apps/v1`, `v1`, `rbac.authorization.k8s.io/v1` — todas GA estables. Riesgo bajo, no deberían necesitar cambios en ningún hop de 1.30 a 1.36. |

## 6. Cronograma sugerido (orientativo)

No son 6 upgrades consecutivos en una tarde. Sugerencia de cadencia, con unos días de observación entre hop y hop:

1. **1.30 → 1.31** (+ chequear/subir Calico si el checkpoint de la sección 5 lo pide)
2. **1.31 → 1.32**
3. **1.32 → 1.33**
4. **1.33 → 1.34** (+ migración de config `v1beta3` → `v1beta4`, + Calico a v3.32)
5. **1.34 → 1.35**
6. **1.35 → 1.36**

## 7. Nota sobre ejecución

Esta sesión no tiene acceso SSH a los nodos (`192.168.0.100/101/102` rechazan la conexión) — solo acceso a la API vía `kubectl`. Este documento es la referencia para ejecutar el upgrade a mano, o para retomarlo con Claude en una sesión que sí tenga acceso SSH a los nodos, hop por hop, validando cada uno antes de avanzar al siguiente.
