# OpenTelemetry en Kubernetes

Manifiestos YAML puros (sin Helm ni Operator) para desplegar una stack de
observabilidad básica y funcional en el namespace `observability`:

| Componente      | Rol                                                          |
|-----------------|---------------------------------------------------------------|
| OTel Collector  | Gateway central (Deployment, 2 réplicas). Recibe OTLP de las apps, enriquece con metadata de k8s y reenvía a los backends. |
| Prometheus      | Backend de métricas. Scrapea al Collector y evalúa reglas de alerta. |
| Jaeger          | Backend de trazas (all-in-one, storage persistente con Badger). |
| Alertmanager    | Recibe las alertas que dispara Prometheus y las agrupa/rutea. |

Los logs, por ahora, solo se imprimen por stdout del Collector (exporter
`debug`) — no hay backend de logs desplegado todavía.

## Requisitos previos

- Un cluster de Kubernetes accesible (`kubectl config current-context`).
- `kubectl` apuntando al cluster correcto.
- Salida a internet desde los nodos para pullear las imágenes (o un registry
  interno con copias de `otel/opentelemetry-collector-contrib`,
  `prom/prometheus` y `jaegertracing/all-in-one`).

## Despliegue

Los archivos están numerados para reflejar el orden lógico de aplicación,
pero `kubectl apply -f <dir>` resuelve el orden automáticamente salvo por el
Namespace, que conviene crear primero:

```bash
kubectl apply -f k8s/opentelemetry/00-namespace.yaml
kubectl apply -f k8s/opentelemetry/
```

## Verificación

```bash
kubectl get pods -n observability
kubectl get svc -n observability
```

Todos los pods deben quedar `Running` y `READY`. Si el Collector no arranca,
revisar su config:

```bash
kubectl logs -n observability deploy/otel-collector
```

### Acceder a las UIs

Los Services `jaeger-query` y `prometheus` son de tipo `NodePort` con puerto
fijo, así que se puede entrar directo por la IP de cualquier nodo del
cluster (control-plane o worker), sin necesidad de port-forward:

- Jaeger UI: `http://<ip-de-cualquier-nodo>:30686`
- Prometheus: `http://<ip-de-cualquier-nodo>:30090`
- Alertmanager: `http://<ip-de-cualquier-nodo>:30093`

En este cluster, por ejemplo: `http://192.168.0.100:30686` (k8s-master),
`http://192.168.0.101:30686` (k8s-worker1) o `http://192.168.0.102:30686`
(k8s-worker2) — cualquiera de las tres funciona.

Alternativa vía port-forward (útil si no tenés red directa a los nodos):

```bash
kubectl port-forward -n observability svc/jaeger-query 16686:16686
kubectl port-forward -n observability svc/prometheus 9090:9090
```

En Prometheus, `Status > Targets` debería mostrar el job `otel-collector` en
estado `UP`.

### Probar el pipeline extremo a extremo

Cualquier app dentro del cluster puede enviar telemetría OTLP a:

```
otel-collector.observability.svc.cluster.local:4317   # OTLP gRPC
otel-collector.observability.svc.cluster.local:4318   # OTLP HTTP
```

Para una prueba rápida sin instrumentar nada, se puede lanzar el generador
de carga de OTel dentro del cluster:

```bash
kubectl run otel-load-test -n observability --rm -it --restart=Never \
  --image=ghcr.io/open-telemetry/opentelemetry-collector-contrib/telemetrygen:latest \
  -- traces --otlp-endpoint otel-collector.observability.svc.cluster.local:4317 \
     --otlp-insecure --traces 5
```

Luego revisar en Jaeger UI (`Service: telemetrygen`) que aparezcan las
trazas.

## Instrumentar tus aplicaciones

Configurá el SDK de OpenTelemetry de cada app con:

- `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector.observability.svc.cluster.local:4317`
- `OTEL_EXPORTER_OTLP_PROTOCOL=grpc` (o usar el puerto 4318 con `http/protobuf`)
- `OTEL_SERVICE_NAME=<nombre-de-tu-servicio>`

## Alertas

Prometheus evalúa un set básico de reglas (`23-prometheus-rules-configmap.yaml`)
y las alertas que disparan van a Alertmanager:

- `TargetDown`: cualquier target de Prometheus (Collector, Alertmanager,
  el propio Prometheus) lleva más de 2 minutos sin responder al scrape.
- `OtelCollectorHighMemory`: el Collector supera ~85% de su límite de
  memoria (400Mi).
- `OtelCollectorExporterFailures`: el Collector no puede exportar spans
  (típicamente porque Jaeger está caído o inalcanzable).
- `OtelCollectorReceiverRefusingSpans`: el Collector está rechazando spans
  entrantes (saturación, `memory_limiter` activo).
- `OtelCollectorExporterQueueNearFull`: la cola de exportación del
  Collector está por encima del 80% de su capacidad.

**Alertmanager hoy no notifica a ningún lado** — el receiver es `"null"`
(placeholder). Las alertas se ven en su UI (`Status > ... ` o
`http://<nodo>:30093`) y en Prometheus (`Alerts`), pero no llegan a
Slack/email/etc. Para conectar un canal real, editar
`40-alertmanager-configmap.yaml` y agregar un `slack_configs`,
`email_configs` o `webhook_configs` en el receiver, apuntando `route.receiver`
a él. Ver la [documentación de receivers](https://prometheus.io/docs/alerting/latest/configuration/#receiver).

Verificado en el cluster real: se forzó un `TargetDown` (escalando el
Collector a 0 réplicas) y se confirmó que pasa de `pending` a `firing` en
Prometheus y aparece como `active` en Alertmanager.

## Notas y próximos pasos

- **Storage**: tanto Prometheus como Jaeger persisten en un
  `PersistentVolumeClaim` de 10Gi cada uno, sobre el StorageClass
  `nfs-casita-data` (default del cluster). Jaeger usa el motor embebido
  **Badger** en vez de memoria. Ojo: NFS no es el storage que Prometheus
  recomienda para su TSDB (riesgo de corrupción del WAL bajo carga alta) y
  Badger tampoco es ideal sobre NFS (muchas escrituras pequeñas por
  compactación LSM) — se usó igual porque permite reprogramar el pod en
  cualquier nodo; si aparecen problemas, migrar a `local-path`. Para un
  volumen serio de trazas, reemplazar Badger por Elasticsearch/Cassandra o
  migrar a Grafana Tempo con object storage.
  - Ambos Deployments usan `strategy: Recreate` porque sus PVC son
    `ReadWriteOnce`: dos pods escribiendo a la vez sobre el mismo storage
    corrompen los datos.
  - El contenedor de Jaeger corre como uid no-root (10001) y el export NFS
    no le da permiso de escritura por defecto, así que el Deployment tiene
    un `initContainer` (`fix-permissions`, corre como root) que ajusta el
    ownership del PVC antes de arrancar.
- **Logs**: si más adelante querés centralizar logs, agregar un exporter
  `loki` o `otlphttp` hacia Loki en el ConfigMap del Collector
  (`11-otel-collector-configmap.yaml`) y desplegar Loki como backend.
- **Versiones de imágenes**: están pineadas a versiones concretas
  (`otel/opentelemetry-collector-contrib:0.115.1`, `prom/prometheus:v2.55.1`,
  `jaegertracing/all-in-one:1.62.0`). Revisar sus releases antes de
  actualizar.
- **DaemonSet de nodo**: este setup es solo "gateway". Si más adelante
  necesitás recolectar logs de contenedores o métricas de host/kubelet,
  se agrega un DaemonSet adicional del Collector en modo agente.
