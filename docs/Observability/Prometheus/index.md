# Prometheus
_An open-source monitoring system with a dimensional data model, flexible query language, efficient time series database and modern alerting approach._

## PromQL
*Prometheus provides a functional query language called PromQL (Prometheus Query Language) that lets the user select and aggregate time series data in real time.*

### Metric Types
- **Counter:** A _counter_ is a cumulative metric that represents a single increasing counter whose **value can only increase or be reset to zero** on restart. For example, you can use a counter to represent the number of **requests served, tasks completed, or errors (total)**. Do not use a counter to expose a value that can decrease. For example, do not use a counter for the number of currently running processes; instead use a gauge.
- **Gauge:** A _gauge_ is a metric that represents a single numerical value that **can arbitrarily go up and down**. Gauges are typically used for measured values like temperatures or current memory usage.
- **Histogram:** A _histogram_ samples observations (usually things like request durations or response sizes) and counts them in configurable buckets. It also provides a sum of all observed values.
- **Summary:** Similar to a _histogram_, a _summary_ samples observations (usually things like request durations and response sizes). While it also provides a total count of observations and a sum of all observed values, it calculates configurable quantiles over a sliding time window.


### Functions
#### rate()
This calculates the rate of increase _per second_, averaged over the entire provided time window. Example: `rate(http_requests_total[5m])` yields the per-second rate of HTTP requests as averaged over a time window of 5 minutes. Breaks in monotonicity (such as **counter resets due to target restarts) are automatically adjusted** for. **This function is the most common**, as it yields a nicely smoothed rate with a predictable per-second output unit. 

The following diagram shows an example of using `rate()` with a 1-minute window and samples that are 15 seconds apart, with one actual counter increase by `1` happening under the time window (*Source and a great blog post ->  [How Exactly Does PromQL Calculate Rates?](https://promlabs.com/blog/2021/01/29/how-exactly-does-promql-calculate-rates)*):

![](attachments/prometheus-rate-window.png)

#### irate()
Called "instant rate": This calculates the rate of increase _per second_ just like `rate()`, but **only considers the _last two samples_ under the provided time window for the calculation and ignores all earlier ones**. Example: `irate(http_requests_total[5m])` looks at the two last samples under the provided 5-minute window and calculates the per-second rate of increase between them. This function can be helpful if you want to make a zoomed-in graph show very quick responses to changes in a rate, but **the output will be** much more **spiky** than for `rate()`. Breaks in monotonicity (such as **counter resets due to target restarts) are automatically adjusted** for. 

#### increase()
This function is _exactly equivalent_ to `rate()` except that it does not convert the final unit to "per-second" (`1/s`). Instead, the final output unit is per-provided-time-window. Example: `increase(http_requests_total[5m])` yields the total increase in handled HTTP requests over a 5-minute window (unit: `1 / 5m`). Thus `increase(foo[5m]) / (5 * 60)` is 100% equivalent to `rate(foo[5m])`.

#### label_replace()
Definition: 

`label_replace(<VECTOR_EXPRESSION>, <DESIRED_LABEL>, <REPLACEMENT_OR_CAPTURED_GROUP>, <SOURCE_LABEL>, <REGEX>)`

Example (rename label "nodename" to "node" for group_left): 

`label_replace(node_uname_info, "node", "$1", "nodename", "(.*)") * on(node) group_left(role) kube_node_role{role="worker"}`

#### group_left() / group_right()
Prometheus does support _many-to-one_ and _one-to-many_ vector matching. But it has to be specified explicitly by adding either `group_left` or `group_right` modifier to a query. If the right side has some extra labels not presented on the left but needed in the result, they can be included by listing them for example group_left(YOUR_LABEL). The following example shows the memory request for each running container in the namespace "grafana":
```promql
kube_pod_container_resource_requests{resource="memory", namespace="grafana"} * on(pod, namespace) group_left(phase) (kube_pod_status_phase{phase="Running"}==1)
```

#### changes()
For each input time series, `changes(v range-vector)` returns the number of times its value has changed within the provided time range as an instant vector.  
Example: `changes(state_metric[$__range])/2`  
`changes()` shows how many times the metric value has changed during the interval, while division by 2 is to compensate the state change back to normal. This is the downside of this method, which makes it only usable for detecting quick changes of state. *[Source](https://stackoverflow.com/questions/70643334/prometheus-count-specific-value-occurrences)*

#### absent()
If there is no metric data the function `absent()` returns the value 1 and if there are some metric data then it returns an empty vector. This is useful for alerting on when no time series exist for a given metric name and label combination.



### Queries
#### Managing Prometheus
##### Get failed Scrape Jobs
```promql
count by(job) (up == 0)
```
##### Get Metric with the most Datapoints
```promql
topk(10, count by (__name__)({__name__=~".+"}))
```
##### Get Scrapejob with the most datapoints
```promql
topk(10, count by (job)({__name__=~".+"}))
```
##### Get Alerts that have been fired in the last 24h
```promql
sort_desc(sum(sum_over_time(ALERTS{alertstate=`firing`}[24h])) by (alertname))
```
##### Get Data Frequency of a Metric (DPM = Datapoints per Minute)
```promql
avg(count_over_time(<MERTIC_NAME>[1m]))
```



#### Awesome Queries
##### Get Reboots
*For the following query to work, the node exporter must be installed.

For example this can be used in a Grafana dashboard as an annotation to show reboots in the graph panels.*
```promql
changes(node_boot_time_seconds{instance="<YOUR_SERVER>"}[$__rate_interval]) == 1
```

##### Adding label at query time
```promql
# add one label
label_replace(vector(1), "addedLabel", "addedValue", "","") 

# add two labels
label_replace(label_replace(vector(1), "addedKey1", "addedValue1", "", ""), "addedKey2", "addedValue2", "", "")
```

##### Percentage Calculation of raw samples with smaller than the given threshold
Prometheus doesn't provide a function, which could return the percentage of raw samples with values smaller than the given threshold on the given look-behind window. This functionality can be emulated via sub-query feature.  
For example, the following query returns the percentage of `probe_duration_seconds` samples with the values smaller than 0.3 during the last hour:

```
count_over_time((probe_duration_seconds < 0.3)[1h:1m])
/
count_over_time((probe_duration_seconds)[1h:1m])
```

**This query expects that the raw samples are collected by Prometheus every minute** - see 1m after the colon in square brackets. Set it to your real scrape interval for more accurate results. [Source](https://stackoverflow.com/questions/75407544/prometheus-percentage-of-gauge-values-below-a-certain-threshold)


#### Queries for troubleshooting Kubernetes
##### Find Containers without configured Resources
```promql
sum by (namespace,pod)(count by (namespace,pod,container)(kube_pod_container_info{container!="",namespace="<NAMESPACE>"}) unless sum by (namespace,pod,container)(kube_pod_container_resource_limits{resource="cpu"}))`
```
More information's: [Kubernetes resource limits](https://sysdig.com/blog/kubernetes-resource-limits/)


##### Get all OOMKilled Pods
```promql
(kube_pod_container_status_restarts_total - kube_pod_container_status_restarts_total offset 10m >= 1) and ignoring (reason) min_over_time(kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}[10m]) == 1

# I recommend to use the query above. Theoretically, the following query should also work, but not always ("child-processes").
# If you use this query outside of Grafana, change "$__range" to your desired range (for example: 30d)
sum by(namespace,pod,container) (changes(kube_pod_container_status_last_terminated_reason{reason="OOMKilled"}[$__range])/2)
```

##### Count OOMKilled Pods
```promql
sum by(namespace,pod) (increase(container_oom_events_total{pod="<POD_NAME>"}[$__range])) > 0
```
 
##### Approximate time OOMKills occurred
```promql
sum by(namespace,pod) (changes(container_oom_events_total{pod="<POD_NAME>"}[$__rate_interval])) > 0
```


##### Count CPU requests changes
*This counts how often the CPU requests are changed by using the [Prometheus subquery](https://grafana.com/blog/2019/04/01/how-were-using-prometheus-subqueries-at-grafana-labs./) feature. Keep in mind: if you change the CPU requests of a deployment with multiple replicas, the changes are counted only once.*
```promql
changes(avg by(namespace,container) (kube_pod_container_resource_requests{resource="cpu"})[$__range:])
```

##### Get Pod & ReplicaSet Owner
```promql
sum by(namespace,pod,owner_name,owner_kind) (
    label_replace(
        kube_pod_info{namespace="<NAMESPACE>",created_by_kind="ReplicaSet"}, "replicaset","$1","created_by_name","(.+)"
    ) * on(replicaset) group_left(owner_name,owner_kind) kube_replicaset_owner{namespace="<NAMESPACE>"}
)
```


#### Advanced Queries / Use Cases
##### Standard UP/DOWN Alert
The following example is a standardized alert to indicate whether an application is up or down. The idea is that every application running in Kubernetes/OpenShift deploys an alert which contains the label `ApplicationState: down` . The applications owner can define all other fields (Alertname, expression, etc.) himself. This label can then be used in Grafana dashboards to filter these alerts.

**Alert**
```yaml
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: application-state
spec:
  groups:
  - name: application-state
    rules:
    - alert: DeploymentReplicasAllUnavailable
      annotations:
        summary: All replicas/pods of deployment are unavailable.
        description: >-
          All replicas/pods of deployment {{ $labels.deployment }} in namespace {{ $labels.namespace }} are unavailable for more than 10 minutes.
      expr: |-
        kube_deployment_status_replicas_available{job="kube-state-metrics"} == 0 and
        kube_deployment_spec_replicas{job="kube-state-metrics"} > 0
      for: 10m
      labels:
        severity: critical
        ApplicationState: down
        ApplicationName: My Application Human readable
        ApplicationComponent: Subcomponent in the same namespace

```

Perhaps standardized alerts for performance problems will also be needed in the future. then the label `ApplicationState: degraded` could be used for this. 
> The label values of `ApplicationName` and `ApplicationComponent` should be in a human readable format. So that this does not have to be renamed in a Grafana dashboard.

**Query**

Since the metric `ALERTS` has no information about alerts in the alert state `normal` and we want to have a state for each namespace and not only for namespaces with firing/pending alarms, we have to get this information from the metric `kube_namespace_labels`. Here an example:
```promql
sum by(namespace) (ALERTS{ApplicationState="down",alertstate=~"(firing|pending)",namespace=~"<YOUR_NAMESPACES>"}) *
sum by(namespace) (kube_namespace_labels{namespace=~"<YOUR_NAMESPACES>"}) or 
sum by(namespace) (kube_namespace_labels{namespace=~"<YOUR_NAMESPACES>"} -1) 
```

If you want to achieve the same, but want to group on a label (for example `team`) coming from the metric `kube_namespace_labels`, you can use the following query:
```promql
sum by(namespace) (ALERTS{ApplicationState="down",alertstate=~"(firing|pending)",namespace=~"<YOUR_NAMESPACES>""}) * on(namespace) group_left(team) 
sum by(namespace,team) (kube_namespace_labels{namespace=~"<YOUR_NAMESPACES>"}) or 
sum by(namespace,team) (kube_namespace_labels{namespace=~"<YOUR_NAMESPACES>"} -1)
```


##### Complex if statements for UP/DOWN/DEGRADED monitoring
*The following query is an example to check with several consecutive checks whether an application is running "UP", has perhaps performance impacts "DEGRADED" or is not running "DOWN.*

> Note: the most important check should come first because it is like a else-if statement (if the first check is true, the subsequent checks will not checked)

```promql
# More important checks should come first
## DOWN Checks
### Check if containers are not ready (if one or more container not ready = -1)
(vector(-1) and on() ((sum(kube_pod_container_status_ready{namespace=~"<YOUR_NAMESPACE>"}) - sum(kube_pod_container_info{namespace=~"<YOUR_NAMESPACE>"})) != 0)) or on()
### Check if a pod restarted (if one or more restart has occurred = -2)
(vector(-2) and on() (sum(changes(kube_pod_status_ready{namespace=~"<YOUR_NAMESPACE>",condition="true"}[5m]) > 0))) or on()

## DEGRATION Checks
### Check if there is CPU throttling (if one or more container has CPU throttling more than 25% = 11)
(vector(11) and on() (container_cpu_cfs_throttling:percent{namespace=~"<YOUR_NAMESPACE>"} > 25 )) or on()
### Check if there are warning/critical alerts in pending/firing state (if one or more alerts = 12)
(vector(12) and on() (count(ALERTS{namespace=~"<YOUR_NAMESPACE>",alertstate=~"(firing|pending)",severity=~"(warning|critical)"}) > 0)) or on()

## UP Checks
### Check if all containers are ready (if all containers ready = 1)
(vector(1) and on() ((sum(kube_pod_container_status_ready{namespace=~"<YOUR_NAMESPACE>"}) - sum(kube_pod_container_info{namespace=~"<YOUR_NAMESPACE>"})) == 0)) or on()
## DOWN Checks (if nothing matches = 0)
(vector(0))
```

The above query requires the following mapping table:

| Value | Description                                                           |
|:-----:| --------------------------------------------------------------------- |
|  -1   | DOWN: One or more containers are not ready                            |
|  -2   | DOWN: One or more containers restarted                                |
|   0   | DOWN                                                                  |
|  >=2  | DEGRADED                                                              |
|  11   | DEGRADED: One or more container has CPU throttling more than 25%      |
|  12   | DEGRADED: One or more warning/critical alerts in pending/firing state |
|   1   | UP: Everything works                                                  |


## Alerting
There are some useful alerts on: https://awesome-prometheus-alerts.grep.to/rules.html



## Remote Write
*With [remote_write](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#remote_write) you can send all or specific metrics to compatible endpoint, for example to another Prometheus instance or to Grafana Mimir.* 


### Troubleshooting
Here’s a look at some remote_write metrics:

- `prometheus_wal_watcher_current_segment` shows the current WAL segment file that each remote write instance is currently reading from. This metric can be compared to the following one as the first step to determining if remote write is falling behind.
- `prometheus_tsdb_wal_segment_current` is the WAL segment file that Prometheus is currently writing new data to.
- `prometheus_remote_storage_highest_timestamp_in_seconds` essentially shows the highest timestamp (i.e. newest in terms of chronology) that has been stored in the WAL for any sample.
- `prometheus_remote_storage_queue_highest_sent_timestamp_seconds` shows the highest timestamp successfully sent by remote write.
- `prometheus_remote_storage_shards` will tell us how many shards are currently running for each remote endpoint.
- `prometheus_remote_storage_shards_min` and `prometheus_remote_storage_shards_max` show us the min/max shards based on your current configuration.
- `prometheus_remote_storage_shards_desired` will show us how many shards the sharding calculation wants to run based on the throughput and rate we talked about earlier.
- `prometheus_remote_storage_samples_retried_total` could indicate problems with the network or remote storage endpoint if there is a steady high rate for this metric. That may mean we need to reduce throughput of remote write to reduce load on the other end.
- `prometheus_remote_storage_sent_batch_duration_seconds_bucket` could also give us more of an indication of the same issues. This is a histogram of latency for sending to the remote endpoint.


#### Common Issues
One common issue is that as a result of a config reload or Prometheus restart, remote write can fall behind in the WAL in terms of sending on to the remote endpoint.

By looking at `prometheus_remote_storage_highest_timestamp_in_seconds` and `prometheus_remote_storage_queue_highest_sent_timestamp_seconds`, you can get a sense of how far behind remote write is for a given endpoint. *The Prometheus mixin includes an [alert](https://github.com/prometheus/prometheus/blob/v2.26.0/documentation/prometheus-mixin/alerts.libsonnet#L181-L201) that uses these last two metrics to alert us about remote write falling behind.*

In the event of longer outages, you might consider looking at `prometheus_wal_watcher_current_segment` and `prometheus_tsdb_wal_segment_current`. These values should be the same 99% of the time, but in the event of a long outage and compaction of the Prometheus TSDB, roughly the oldest ⅔ of WAL segments are considered for deletion.

Additionally, remote write makes use of sharding to increase it’s throughput capacity. We distribute all the samples we need to send across a set of shards and scale the number of shards based on recent throughput vs. the rate of samples coming in. First, if remote write is behind we should check if we’re already running the maximum number of shards using `prometheus_remote_storage_shards` and `prometheus_remote_storage_shards_max`.

We should also be looking at `prometheus_remote_storage_shards_desired` to see if it’s value is greater than `prometheus_remote_storage_shards_max`. If desired shards is greater than max shards, you may want to consider bumping up your `max_shards` value in your config for that remote write queue. *The mixin also includes an [alert](https://github.com/prometheus/prometheus/blob/v2.26.0/documentation/prometheus-mixin/alerts.libsonnet#L202-L221) for this.*


#### Configuration options
If we want to increase or reduce throughput, we can tweak the following [queue config parameters](https://prometheus.io/docs/prometheus/2.26/configuration/configuration/#remote_write):

- `min_shards` and `max_shards` **Usually you would not change** `min_shards` unless you have a minimum number of shards you know your remote write is always going to use, in which case increasing this value could improve recovery time when Prometheus restarts. It’s more likely you’d want to change `max_shards`, either to increase or reduce the maximum throughput by setting a limit for this value. For example, in the case of remote write falling behind and never catching up, **if you look at the desired shards metric and see it’s been greater than the max shards metric, you may consider increasing** `max_shards`.
- `max_samples_per_send` This is essentially the **batch size of each remote write send.** Increasing this value can increase throughput for the same number of shards and same number of packets. **If you suspect your network is congested by many remote write sends of small sizes, bump this value up.**
- `capacity` This is the buffer size for each individual shard. Generally this should be able to handle buffering a few requests, based on the `max_samples_per_send`. You can increase this value to increase the throughput of each shard or increase this value while reducing max shards to attempt to get the same throughput for less network overhead.
- `batch_send_deadline` This is the maximum amount of time between sends for an individual shard. If we don’t buffer `max_samples_per_send` before this amount of time, we send what we have buffered. **Generally you won’t want to change this value**. But if you turn on debug logging, you’ll be able to see if your shards are hitting this deadline, which could indicate your configuration allows for more throughput than you need or there’s potentially a bug if you’re seeing these log lines plus remote write not down sharding.
- `min_backoff` and `max_backoff` These are used to retry sends of a single batch of samples from a shard. Because we try to not lose your data, retries are endless. **If you suspect retries are happening too often and increasing your network load, you may want to increase the max backoff.**
[*Source*](https://grafana.com/blog/2021/04/12/how-to-troubleshoot-remote-write-issues-in-prometheus/)



## Prometheus scrape annotation discovery
The following Prometheus scrape config, will scrape all pods with certain annotations. This is useful if you don't have the Prometheus operator installed, but want an easy way to scrape pod metrics without changing the Prometheus configuration each time. 

To scrape certain pods, specify the port, path, and scheme through annotations for the pod and the following job scrapes only the address specified by the annotation:

- `prometheus.io/scrape`: Enable scraping for this pod.
- `prometheus.io/scheme`: If the metrics endpoint is secured, you need to set scheme to https and most likely set the TLS config.
- `prometheus.io/path`: If the metrics path isn't /metrics, define it with this annotation.
- `prometheus.io/port`: Specify a single port that you want to scrape.

```yaml
scrape_configs:
  - job_name: 'kubernetes-pods-annotations'
 
    kubernetes_sd_configs:
    - role: pod
 
    relabel_configs:
    # Scrape only pods with the annotation: prometheus.io/scrape = true
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
      action: keep
      regex: true
 
    # If prometheus.io/path is specified, scrape this path instead of /metrics
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
      action: replace
      target_label: __metrics_path__
      regex: (.+)
 
    # If prometheus.io/port is specified, scrape this port instead of the default
    - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
      action: replace
      regex: ([^:]+)(?::\d+)?;(\d+)
      replacement: $1:$2
      target_label: __address__
 
    # If prometheus.io/scheme is specified, scrape with this scheme instead of http
    - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scheme]
      action: replace
      regex: (http|https)
      target_label: __scheme__
 
    # Include the pod namespace as a label for each metric
    - source_labels: [__meta_kubernetes_namespace]
      action: replace
      target_label: namespace
 
    # Include the pod name as a label for each metric
    - source_labels: [__meta_kubernetes_pod_name]
      action: replace
      target_label: pod
 
    # [Optional] Include all pod labels as labels for each metric
    - action: labelmap
      regex: __meta_kubernetes_pod_label_(.+)
```


## Use Node Name instead of IP (Relabel)
Use the [kube-prometheus-stack Helm chart](https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack) with the following Helm values to get the node name in the `instance` label instead of the node IP:
```yaml
prometheus-node-exporter:
  prometheus:
    monitor:
      relabelings:
        - sourceLabels: [__meta_kubernetes_pod_node_name]
          separator: ;
          regex: ^(.*)$
          targetLabel: instance
          replacement: $1
          action: replace
```



## Troubleshooting
### Helm install of kube-prometheus-stack failed because of webhooks
*In the following example, I tried to install the Helm chart from Rancher "rancher-monitoring", but this chart is also based on the "kube-prometheus-stack".*

**Error:** Internal error occurred: failed calling webhook "prometheusrulemutate.monitoring.coreos.com": Post "https://rancher-monitoring-operator.cattle-monitoring-system.svc:443/admission-prometheusrules/mutate?timeout=30s": service "rancher-monitoring-operator" not found

**Cause:** Unfortunately the cause of this issue is unknown. Sometimes you have to manually delete this webhooks.

**Workaround**

Remove the two webhooks `validatingwebhookconfiguration` and `mutatingwebhookconfiguration`:
```
kubectl get validatingwebhookconfiguration -A
NAME                              WEBHOOKS   AGE
rancher-monitoring-admission      1          52d

kubectl delete validatingwebhookconfiguration/rancher-monitoring-admission -A
validatingwebhookconfiguration.admissionregistration.k8s.io "rancher-monitoring-admission" deleted

kubectl get mutatingwebhookconfiguration -A
NAME                              WEBHOOKS   AGE
racnher-monitoring-admission      1          52d

kubectl delete mutatingwebhookconfiguration/racnher-monitoring-admission -A
mutatingwebhookconfiguration.admissionregistration.k8s.io "racnher-monitoring-admission" deleted
```


### Expand Persistent Volume does not work with Helm
In my case I had this issue with Rancher-Monitoring (Prometheus & Prometheus-Operator). I increased the Helm value 

`prometheus.prometheusSpec.storageSpec.volumeClaimTemplate.spec.resources.requests.storage` but the PV was not expanded.

I had to do the following to expand the PV:

- **Downscale** the Deployment of `rancher-monitoring-operator` to **0**
- **Downscale** the StatefulSet of `prometheus-rancher-monitoring-prometheus` to **0** (*now the PV is detached and the Prometheus-Operator does not starts Prometheus automatically*)
- **Edit the PVC** of Prometheus `prometheus-rancher-monitoring-prometheus-db-prometheus-rancher-monitoring-prometheus-0` and change the "storage" to your desired size. *If you are using Longhorn, you can expand your Volume through the Web-GUI.*
- **Upscale** StatefulSet of `prometheus-rancher-monitoring-prometheus` & Deployment of `rancher-monitoring-operator` to the previous values.
- **Update your Helm Chart** with the new storage size.


### Missing `_labels` Metrics

If you missing `_label` metrics like `kube_node_labels`, `kube_pod_labels` or `kube_deployment_labels`, you have to enable it in the `kube-state-metrics` Helm chart. Here an example to enable the mentioned metrics:

```yaml
# Example to enable the mentioned metrics in the kube-prometheus-stack Helm chart
kube-state-metrics:
  metricLabelsAllowlist:
    - namespaces=[*]
    - nodes=[*]
    - deployments=[*]
    - pods=[*]
```


### Rules
#### Alert - PrometheusRuleFailures: found duplicate series for the match group
**Error:** found duplicate series for the match group {instance=""} on the right hand-side of the operation...many-to-many matching not allowed: matching labels must be unique on one side.

![](attachments/prometheus-rule-evaluation-error.png)

**Affects:** Some rules in kubelet.rules & kubernetes-system-kubelet.

**Cause:** The metric `kubelet_node_name` has the same information of a node multiple times. This is maybe because you had another Prometheus instance running in the past and not all resources was cleanly removed. In my case there was a orphaned service `prometheus-operator-kube-p-kubelet`:

![](attachments/prometheus-rule-evaluation-error-kubelet-node-name.png)

**Solution:** 

* Search the orphaned serivce in metric `kubelet_node_name`. (*Like in the picture above.*)
* Remove service `prometheus-operator-kube-p-kubelet` *or maybe in your case the service name is `kube-prometheus-stack-kubelet`* in the namespace `kube-system`.



---

## Prometheus Operator
Following CRDs are available right now:

- **`Prometheus`**, which defines a desired Prometheus deployment.
- **`Alertmanager`**, which defines a desired Alertmanager deployment.
- **`ThanosRuler`**, which defines a desired Thanos Ruler deployment.
- **`ServiceMonitor`**, which declaratively specifies how groups of Kubernetes services should be monitored. The Operator automatically generates Prometheus scrape configuration based on the current state of the objects in the API server.
- **`PodMonitor`**, which declaratively specifies how group of pods should be monitored. The Operator automatically generates Prometheus scrape configuration based on the current state of the objects in the API server.
- **`Probe`**, which declaratively specifies how groups of ingresses or static targets should be monitored. The Operator automatically generates Prometheus scrape configuration based on the definition.
- **`PrometheusRule`**, which defines a desired set of Prometheus alerting and/or recording rules. The Operator generates a rule file, which can be used by Prometheus instances.
- **`AlertmanagerConfig`**, which declaratively specifies subsections of the Alertmanager configuration, allowing routing of alerts to custom receivers, and setting inhibit rules.

> **NOTE:** Unfortunately there is no CRD for AlertManager silences right now ([GitHub Feature request](https://github.com/prometheus-operator/prometheus-operator/issues/2398)).


---
[Prometheus Alertmanager](Alertmanager.md)