# OPNsense

## Monitoring with Loki
Prerequisites to monitor OPNsense Firewall- & IDS/IPS Logs with Loki:

- **Loadbalancer** to create virtual IP and to publish syslog ports (for example [MetalLB](https://metallb.universe.tf/))
- **Promtail or Grafana Agent** to listen on these ports and ship the logs to Loki
- **Loki** to index the logs
- **Grafana** to visualize the logs (datasource Loki configured)
- **OPNsense** syslog configured

### Configuration
*In this example I uses the port `TCP-1514` for IDS/IPS Logs and `TCP-514` for other OPNsense logs.*

#### MetalLB
To install & configure [MetalLB](https://metallb.universe.tf/), I use the [Helm chart](https://metallb.universe.tf/installation/#installation-with-helm):
```
helm repo add metallb https://metallb.github.io/metallb
helm upgrade --install metallb metallb/metallb -n <NAMESPACE> -f values.yaml --version <METALLB_HELM_CHART_VERSION>
```

Before you use the following values, you have to define an IP address pool for the virtual IP's (VIP's) that MetalLB can assign to services (for example: 192.168.1.100-192.168.1.150):
```yaml
## values.yaml
addresses:
  - <START_VIP_ADDRESS>-<END_VIP_ADDRESS>

controller:
  resources:
    limits:
      #cpu: 100m
      memory: 80Mi
    requests:
      cpu: 2m
      memory: 50Mi
speaker:
  resources:
    limits:
      #cpu: 100m
      memory: 50Mi
    requests:
      cpu: 6m
      memory: 30Mi
prometheus:
  podMonitor:
    enabled: true
  prometheusRule:
    enabled: true
  serviceAccount: rancher-monitoring-prometheus # the service account used by prometheus
  namespace: cattle-monitoring-system # the namespace where prometheus is deployed
```


#### Promtail
```yaml
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install promtail grafana/promtail -n <NAMESPACE> -f values.yaml --version <PROMTAIL_HELM_CHART_VERSION>
```

```yaml
## values.yaml
config:
  lokiAddress: "http://loki-gateway/loki/api/v1/push"
  snippets:
    extraScrapeConfigs: |
      # Add an additional scrape config for syslog
      - job_name: syslog
        syslog:
          listen_address: 0.0.0.0:514
          idle_timeout: 60s
          label_structured_data: yes
          labels:
            job: "syslog"
        relabel_configs:
          - source_labels: ['__syslog_message_hostname']
            target_label: 'host'
      # Add an additional scrape config for OPNsense IDS alerts shipped over syslog
      - job_name: syslog-ids
        syslog:
          listen_address: 0.0.0.0:1514
          idle_timeout: 60s
          label_structured_data: yes
          labels:
            job: "syslog-ids"
        relabel_configs:
          - source_labels: ['__syslog_message_hostname']
            target_label: 'host'

extraPorts:
  # Add an additional port for syslog
  # serviceType "LoadBalancer" only works if you have deployed an Loadbalancer for example MetalLB
  syslog:
    name: tcp-syslog
    containerPort: 514
    protocol: TCP
    service:
      type: LoadBalancer
      #clusterIP: null
      port: 514
      #externalIPs: []
      #nodePort: 32682
      #annotations: {}
      #labels: {}
      #loadBalancerIP: null
      #loadBalancerSourceRanges: []
      #externalTrafficPolicy: null
  # Add an additional port for OPNsense IDS alerts shipped over syslog
  # serviceType "LoadBalancer" only works if you have deployed an Loadbalancer for example MetalLB
  syslog-ids:
    name: tcp-syslog-ids
    containerPort: 1514
    protocol: TCP
    service:
      type: LoadBalancer
      #clusterIP: null
      port: 1514
      #externalIPs: []
      #nodePort: 32682
      #annotations: {}
      #labels: {}
      #loadBalancerIP: null
      #loadBalancerSourceRanges: []
      #externalTrafficPolicy: null

tolerations:
  - key: node-role.kubernetes.io/controlplane #RKE1 tolerations
    operator: Exists
    effect: NoSchedule
  - key: node-role.kubernetes.io/control-plane #RKE2 tolerations
    operator: Exists
    effect: NoSchedule
  - key: node-role.kubernetes.io/etcd
    operator: Exists
    effect: NoExecute

resources:
  limits:
    #cpu: 200m
    memory: 100Mi
  requests:
    cpu: 30m
    memory: 50Mi
```


#### OPNsense Syslog
Add two syslog targets (`System -> Settings -> Logging / Targets`):

- **IDS/IPS Logs:** To get the `EXTERNAL-IP` run: `kubectl get svc promtail-syslog-ids -n loki`  
    ![](attachments/opnsense-syslog-ids.png)
- **Firewall Logs:** To get the `EXTERNAL-IP` run: `kubectl get svc promtail-syslog -n loki`  
    ![](attachments/opnsense-syslog.png)

#### Grafana
Import Grafana dashboard: https://grafana.com/grafana/dashboards/17547-opnsense-ids-ips/