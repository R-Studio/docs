# Cerberus

```
podman run -d \
  --name cerberus-rbac \
  --replace \
  --network cerberus_cerberus-dev \
  -p 8082:8080 \
  -e CERBERUS_CH_ADDR="clickhouse:9000" \
  -e CERBERUS_CH_USERNAME="api_user" \
  -e CERBERUS_CH_PASSWORD="Hallo1234" \
  -e CERBERUS_CH_DATABASE="otel" \
  ghcr.io/tsouza/cerberus:latest
```

## Cerberus for a Multi-Tenant ClickHouse Observability Platform

*[Cerberus](https://github.com/tsouza/cerberus) is a drop-in Prometheus / Loki / Tempo HTTP gateway for ClickHouse. Translate PromQL, LogQL, and TraceQL into optimized CH SQL — keep Grafana, swap the backend.*

![](attachments/cerberus-architecture.drawio.png)

- ClickHouse Operator: https://github.com/ClickHouse/clickhouse-operator
- VictoriaMetrics Operator: https://docs.victoriametrics.com/operator/quick-start/#alerting
- VictoriaMetrics VMAlert: https://docs.victoriametrics.com/victoriametrics/vmalert/
- OpenTelemetry Collector Target Allocator: https://opentelemetry.io/blog/2024/prom-and-otel/

