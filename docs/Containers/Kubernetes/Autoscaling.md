# Autoscaling

There are two autoscaling mechanism for Kubernetes (both can Up- and downscale):

- **Horizontal Pod Autoscaler:** Horizontal scaling means that the response to increased load is to **deploy more [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)**.
- **Vertical Pod Autoscaler:** Vertical scaling means **assigning more resources** (for example: memory or CPU) to the Pods that are already running for the workload.

> **Known limitations:** Vertical Pod Autoscaler **should not be used with the [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) (HPA) on CPU or memory** at this moment. However, you can use VPA with [HPA on custom and external metrics](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/#support-for-custom-metrics).


## Horizontal Pod Autoscaler (HPA)

In Kubernetes, a *[HorizontalPodAutoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)* (HPA) automatically updates a workload resource (such as a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) or [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)), with the aim of automatically scaling the workload to match demand.



## Vertical Pod Autoscaler (VPA)

*[Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) (VPA) frees the users from necessity of setting up-to-date resource limits and requests for the containers in their pods. When configured, it will set the requests automatically based on usage. It will also maintain ratios between limits and requests that were specified in initial containers configuration. It can both down-scale pods that are over-requesting resources, and also up-scale pods that are under-requesting resources based on their usage over time.*

> **NOTE:** Vertical Pod Autoscaler is not built-in in Kubernetes and therefore have to be [installed manually](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler#install-command) or using this [Helm Chart](https://artifacthub.io/packages/helm/fairwinds-stable/vpa).


### VPA modes

- `"Auto"`: VPA assigns resource requests on pod creation as well as updates them on existing pods using the preferred update mechanism. Currently this is equivalent to `"Recreate"` (see below). Once restart free ["in-place"-update](https://github.com/kubernetes/enhancements/issues/1287) of pod requests is available, it may be used as the preferred update mechanism by the `"Auto"` mode.
- `"Recreate"`: VPA assigns resource requests on pod creation as well as updates them on existing pods by evicting them when the requested resources differ significantly from the new recommendation (respecting the Pod Disruption Budget, if defined). This mode should be used rarely, only if you need to ensure that the pods are restarted whenever the resource request changes. Otherwise prefer the `"Auto"` mode which may take advantage of restart free updates once they are available.
- `"Initial"`: VPA only assigns resource requests on pod creation and never changes them later.
- `"Off"`: VPA does not automatically change resource requirements of the pods. The recommendations are calculated and can be inspected in the VPA object.


### How VPA works

- **Keeping limit proportional to request:** Container template specifies resource request for 500m CPU and 1 GB of RAM and resource limit of 2 GB RAM. VPA recommendation is 1000m CPU and 2 GB of RAM. When VPA applies the recommendation it will also set memory limit to 4 GB, because of the ratio between requests and limits.
- **The lower bound is the minimum estimation for the container.** This amount is not guaranteed to be sufficient for the application to be stable. Running with smaller CPU and memory requests is likely to significantly impact performance or availability.
- **The upper bound is the maximum recommended resource estimation for the container.** Resource requests higher than these values are likely to be wasted.
- **Evictions: Vertical Pod Autoscaler uses lower and upper bounds to evict pods**. If the current resource request is lower than the lower bound or greater than the upper bound **and there is a 10% change in resource requests versus the target estimation, then eviction might happen.**

> **Known limitations:** Updating running pods is an experimental feature of VPA. Whenever VPA updates the pod resources the pod is recreated, which causes all running containers to be restarted. The pod may be recreated on a different node.


**Example VPA Resource**
```yaml
apiVersion: "autoscaling.k8s.io/v1"
kind: VerticalPodAutoscaler
metadata:
  name: <VPA_NAME>
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: Deployment
    name: <TARGET_DEPLOYMENT_NAME>
  updatePolicy:
    updateMode: <VPA_MODE>
  resourcePolicy:
    containerPolicies:
      - containerName: '<CONTAINER_NAME or *>'
        minAllowed:
          cpu: 100m
          memory: 50Mi
        maxAllowed:
          cpu: 1
          memory: 500Mi
        controlledResources: ["cpu", "memory"]
      # example excluding container "configmap-reload"
      - containerName: "configmap-reload"  
        mode: "Off"
```


### Limitations

- **You can only enable vertical scaling on pods which have at least 2 healthy replicas running.** In case you have some apps which are not able to run in parallel, yet you want to auto-size them, there’s a trick, you can add the argument `--min-replicas=1` in the `vpa-updater` Deployment.
- The VPA admission controller is an admission webhook. If you add other admission webhooks to your cluster, it is important to analyze how they interact and whether they may conflict with each other. The order of admission controllers is defined by a flag on API server.
- Multiple VPA resources matching the same pod have undefined behavior.


### VPA Example Helm Values

The following Helm values are examples for the [Fairwinds VPA Helm Chart](https://artifacthub.io/packages/helm/fairwinds-stable/vpa) 

```yaml
recommender:
  enabled: true
  image:
    tag: 1.5.1
  extraArgs:
    v: "4"
    recommender-name: efficiency-prom
    memory-saver: true
    recommendation-margin-fraction: 0.0
    pod-recommendation-min-cpu-millicores: 10
    pod-recommendation-min-memory-mb: 10
    history-length: 4d
    ## CPU
    recommendation-lower-bound-cpu-percentile: 0.40
    target-cpu-percentile: 0.60
    recommendation-upper-bound-cpu-percentile: 0.70
    round-cpu-millicores: 5
    ## Memory
    recommendation-lower-bound-memory-percentile: 0.50
    target-memory-percentile: 0.70
    recommendation-upper-bound-memory-percentile: 0.80
    oom-bump-up-ratio: 1.5
    oom-min-bump-up-bytes: 104857600  # 100Mi
    round-memory-bytes: '5242880'     # 5Mi
    ## Prometheus
    storage: prometheus
    prometheus-address: http://prometheus-operated.kube-prometheus-stack:9090
    prometheus-cadvisor-job-name: kubelet
    metric-for-pod-labels: kube_pod_labels{job="kube-state-metrics"}[4d]
    pod-label-prefix: label_
    pod-namespace-label: namespace
    pod-name-label: pod
    container-namespace-label: namespace
    container-pod-name-label: pod
    container-name-label: container
  resources:
    limits:
      # cpu: 200m
      memory: 1Gi
    requests:
      cpu: 20m
      memory: 30Mi
  replicaCount: 1
  revisionHistoryLimit: 3
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  securityContext:
    readOnlyRootFilesystem: true
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL

updater:
  enabled: true
  image:
    tag: 1.5.1
  extraArgs:
    updater-interval: 5m
    in-recommendation-bounds-eviction-lifetime-threshold: 24h
    pod-update-threshold: 0.2
  resources:
    limits:
      # cpu: 200m
      memory: 100Mi
    requests:
      cpu: 20m
      memory: 30Mi
  replicaCount: 1
  revisionHistoryLimit: 3
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  securityContext:
    readOnlyRootFilesystem: true
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL

admissionController:
  enabled: true
  image:
    tag: 1.5.1
  resources:
    limits:
      # cpu: 200m
      memory: 100Mi
    requests:
      cpu: 20m
      memory: 20Mi
  replicaCount: 2
  revisionHistoryLimit: 3
  podSecurityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  securityContext:
    readOnlyRootFilesystem: true
    allowPrivilegeEscalation: false
    capabilities:
      drop:
        - ALL
```

## Monitoring VPA Recommendations

To monitor the VPA recommendations, you have to configure kube-state-metrics to scrape this metrics .  
If you use the [`kube-prometheus-stack`](https://artifacthub.io/packages/helm/prometheus-community/kube-prometheus-stack) Helm chart, you can configure it with the following Helm values:
```yaml
kube-state-metrics:
  rbac:
    extraRules:
      - apiGroups: ["autoscaling.k8s.io"]
        resources: ["verticalpodautoscalers"]
        verbs: ["list", "watch"]
  customResourceState:
    enabled: true
    config:
      kind: CustomResourceStateMetrics
      spec:
        resources:
          - groupVersionKind:
              group: autoscaling.k8s.io
              kind: "VerticalPodAutoscaler"
              version: "v1"
            labelsFromPath:
              verticalpodautoscaler: [metadata, name]
              namespace: [metadata, namespace]
              target_api_version: [apiVersion]
              target_kind: [spec, targetRef, kind]
              target_name: [spec, targetRef, name]
            metrics:
              # LowerBound
              - name: "vpa_containerrecommendations_lowerbound"
                help: "VPA container recommendations lowerbound for memory."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [lowerBound, memory]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "memory"
                  unit: "byte"
              - name: "vpa_containerrecommendations_lowerbound"
                help: "VPA container recommendations lowerbound for cpu."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [lowerBound, cpu]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "cpu"
                  unit: "core"
              # Target
              - name: "vpa_containerrecommendations_target"
                help: "VPA container recommendations target for memory."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [target, memory]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "memory"
                  unit: "byte"
              - name: "vpa_containerrecommendations_target"
                help: "VPA container recommendations target for cpu."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [target, cpu]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "cpu"
                  unit: "core"
              # UpperBound
              - name: "vpa_containerrecommendations_upperbound"
                help: "VPA container recommendations upperbound for memory."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [upperBound, memory]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "memory"
                  unit: "byte"
              - name: "vpa_containerrecommendations_upperbound"
                help: "VPA container recommendations upperbound for cpu."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [upperBound, cpu]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "cpu"
                  unit: "core"
              # UncappedTarget
              - name: "vpa_containerrecommendations_uncappedtarget"
                help: "VPA container recommendations uncappedtarget for memory."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [uncappedTarget, memory]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "memory"
                  unit: "byte"
              - name: "vpa_containerrecommendations_uncappedtarget"
                help: "VPA container recommendations uncappedtarget for cpu."
                each:
                  type: Gauge
                  gauge:
                    path: [status, recommendation, containerRecommendations]
                    valueFrom: [uncappedTarget, cpu]
                    labelsFromPath:
                      container: [containerName]
                commonLabels:
                  resource: "cpu"
                  unit: "core"
```


---
**Sources**

- https://povilasv.me/vertical-pod-autoscaling-the-definitive-guide/