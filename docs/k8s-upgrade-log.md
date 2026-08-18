# Log de ejecución: upgrade del cluster

Registro real de la ejecución del [plan de upgrade](k8s-upgrade-plan.md), hop por hop.
Todos los comandos se corrieron vía SSH (`acouso@<nodo>` + `sudo`) desde esta sesión,
salvo lo marcado como "vía kubectl" que se corrió directo contra la API del cluster.

## Acceso

- **2026-08-18**: se confirmó acceso SSH como `acouso` (no `root`) a los 3 nodos,
  con `sudo` habilitado (pide password, misma credencial que el login SSH).

---

## Hop 1: v1.30.14 → v1.31.x

**Estado**: 🔄 en progreso — iniciado 2026-08-18 ~22:51

### Paso 0 — Pre-flight

- [x] **Snapshot de etcd** (2026-08-18 22:51:37), vía `kubectl exec` al pod
  `etcd-k8s-master` (etcdctl no está instalado como binario suelto en el host,
  así que se ejecutó dentro del propio container, que tiene `/var/lib/etcd`
  montado como hostPath — el snapshot queda disponible directo en el nodo):

  ```
  kubectl exec -n kube-system etcd-k8s-master -- sh -c "
    ETCDCTL_API=3 etcdctl \
      --endpoints=https://127.0.0.1:2379 \
      --cacert=/etc/kubernetes/pki/etcd/ca.crt \
      --cert=/etc/kubernetes/pki/etcd/healthcheck-client.crt \
      --key=/etc/kubernetes/pki/etcd/healthcheck-client.key \
      snapshot save /var/lib/etcd/pre-upgrade-1.31.db
  "
  ```

  Resultado: snapshot de 32MB guardado OK. Movido a
  `/root/k8s-upgrade-backups/pre-upgrade-1.31.db` en `k8s-master` (fuera del
  datadir de etcd, para que no se pise ni se borre por error).

- [x] **Backup de `/etc/kubernetes`** completo en `k8s-master`:
  `/root/k8s-upgrade-backups/etc-kubernetes-pre-1.31-2026-08-18.tar.gz` (34K).

- [x] **Repos de apt relevados** en los 3 nodos: los 3 apuntan a
  `https://pkgs.k8s.io/core:/stable:/v1.30/deb/`, con `kubeadm`/`kubelet`/`kubectl`
  en `hold`, versión `1.30.14-1.1` instalada en los 3.

### Paso 1 — Control plane (`k8s-master`)

_pendiente_

### Paso 2 — Workers

_pendiente_

### Paso 3 — Verificación post-hop

_pendiente_

---

## Hops 2-6 (v1.31→1.32→1.33→1.34→1.35→1.36)

_pendiente — se documentan acá a medida que se ejecutan, mismo formato que el Hop 1._
