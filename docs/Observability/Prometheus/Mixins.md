# Mixins

A [mixin](https://monitoring.mixins.dev/) is a set of Grafana dashboards and Prometheus rules and alerts, packaged together in a reuseable and extensible bundle. Mixins are written in [jsonnet](https://jsonnet.org/), and are typically installed and updated with [jsonnet-bundler](https://github.com/jsonnet-bundler/jsonnet-bundler).

## Generate Mixin PrometheusRules

### From Kube-Prometheus-Stack Helm Chart

```bash
helm template my-rules prometheus-community/kube-prometheus-stack \
  --set defaultRules.create=true \
  --set prometheus.enabled=false \
  --set alertmanager.enabled=false \
  --set grafana.enabled=false \
  --set kubeStateMetrics.enabled=false \
  --set nodeExporter.enabled=false \
  --set prometheusOperator.enabled=false \
  --set kubeApiServer.enabled=false \
  --set kubelet.enabled=false \
  --set kubeControllerManager.enabled=false \
  --set kubeScheduler.enabled=false \
  --set kubeProxy.enabled=false \
  --set coreDns.enabled=false \
  --set kubeEtcd.enabled=false \
  > mixin-rules.yaml
```


### From Source (mixtool)

If you want a clean break from Helm and prefer the upstream source, you can generate native Prometheus rule files directly from the official [kubernetes-mixin](https://www.google.com/url?sa=E&source=gmail&q=https://github.com/kubernetes-monitoring/kubernetes-mixin) repository using `mixtool` (the official CLI for monitoring mixins).

#### Kubernetes Mixin

```bash
# Install the mixtool
go install github.com/monitoring-mixins/mixtool/cmd/mixtool@latest

# Clone the mixin repository:**
git clone https://github.com/kubernetes-monitoring/kubernetes-mixin cd kubernetes-mixin

# Generate the alerting rules
mixtool generate alerts mixin.libsonnet > kubernetes-alerts.yaml
```

