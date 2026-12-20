# Alloy

## Configuration Examples

### Monitoring

#### Find and scrape all metric endpoints
> This is not needed if you want to use custom resources like `ServiceMonitor` to specify your scrape targets.

```yaml
//// Discover all Pods, Nodes, Services & Endpoints
discovery.kubernetes "pods" {
  role = "pod"
  selectors {
    role = "pod"
    field = "spec.nodeName=" + coalesce(env("HOSTNAME"), constants.hostname)
  }
}
discovery.kubernetes "nodes" {
  role = "node"
  selectors {
    role = "node"
    field = "spec.nodeName=" + coalesce(env("HOSTNAME"), constants.hostname)
  }
}
discovery.kubernetes "services" {
  role = "service"
}
discovery.kubernetes "endpoints" {
  role = "endpoints"
}

//// Scrape all metric endpoints of all Pods, Nodes, Services & Endpoints
prometheus.scrape "pods" {
  targets    = discovery.kubernetes.pods.targets
  forward_to = [prometheus.remote_write.default.receiver]
}
prometheus.scrape "nodes" {
  targets    = discovery.kubernetes.nodes.targets
  forward_to = [prometheus.remote_write.default.receiver]
}
prometheus.scrape "services" {
  targets    = discovery.kubernetes.services.targets
  forward_to = [prometheus.remote_write.default.receiver]
}
prometheus.scrape "endpoints" {
  targets    = discovery.kubernetes.endpoints.targets
  forward_to = [prometheus.remote_write.default.receiver]
}

//// Metric output (Mimir)
prometheus.remote_write "default" {
  endpoint {
    url = "http://mimir-gateway.mimir.svc:80/api/v1/push"
  }
}
```


### Logging
#### Pod Logs
```yaml
//// Discover Pods on the same node as the running Grafana Alloy instance
discovery.kubernetes "pods" {
  role = "pod"
  selectors {
    role  = "pod"
    field = "spec.nodeName=" + coalesce(env("HOSTNAME"), constants.hostname)
  }
}

//// Relabel some Labels
discovery.relabel "logs" {
  targets = discovery.kubernetes.pods.targets
  rule {
    source_labels = ["__meta_kubernetes_namespace"]
    target_label  = "namespace"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_container_name"]
    target_label  = "container"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_name"]
    target_label  = "pod"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name"]
    target_label  = "app"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_node_name"]
    target_label  = "node_name"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_instance", "__meta_kubernetes_pod_label_instance"]
    regex         = "^;*([^;]+)(;.*)?$"
    target_label  = "instance"
  }
}

//// Get Logs from Pods/Containers
loki.source.kubernetes "pods" {
  targets    = discovery.relabel.logs.output
  forward_to = [loki.write.default.receiver]
}

//// Log output (Loki)
loki.write "default" {
  endpoint {
    url = "http://loki-gateway.loki.svc:80/loki/api/v1/push"
  }
  external_labels = {}
}
```

#### Kubernetes Events
```yaml
//// Kubernetes events
loki.source.kubernetes_events "events" {
  log_format = "logfmt"
  forward_to = [loki.write.default.receiver]
}

//// Log output (Loki)
loki.write "default" {
  endpoint {
    url = "http://loki-gateway.loki.svc:80/loki/api/v1/push"
  }
  external_labels = {}
}
```

#### Journal Logs (systemd)
```yaml
//// Node logs (systemd/journalctl)
discovery.relabel "journal" {
  targets = []
  rule {
    source_labels = ["__journal_priority_keyword"]
    target_label  = "level"
  }
  rule {
    source_labels = ["__journal__hostname"]
    target_label  = "node_name"
  }
  rule {
    source_labels = ["__journal__systemd_unit"]
    target_label  = "unit"
  }
  rule {
    source_labels = ["__journal__pid"]
    target_label  = "pid"
  }
  rule {
    source_labels = ["__journal_syslog_identifier"]
    target_label  = "identifier"
  }
  rule {
    source_labels = ["__journal_syslog_facility"]
    target_label  = "facility"
  }
}

//// Get Jounral Logs
loki.source.journal "journal" {
  max_age       = "12h0m0s"
  path          = "/var/log/journal"
  relabel_rules = discovery.relabel.journal.rules
  forward_to    = [loki.write.default.receiver]
  labels        = {
    job = "systemd-journal",
  }
}

//// Log output (Loki)
loki.write "default" {
  endpoint {
    url = "http://loki-gateway.loki.svc:80/loki/api/v1/push"
  }
  external_labels = {}
}
```
