# VPA Automation

## Create VPA Resource

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: create-vpa-for-workloads
  annotations:
    policies.kyverno.io/title: Create VPA for Workloads
    policies.kyverno.io/category: Resource Management
    policies.kyverno.io/severity: medium
    policies.kyverno.io/subject: Deployment, StatefulSet, DaemonSet, Prometheus, VerticalPodAutoscaler
    policies.kyverno.io/description: >-
      This policy automatically creates Vertical Pod Autoscaler (VPA) resources for workloads 
      that don't have Horizontal Pod Autoscaler (HPA) configured. It helps optimize resource 
      utilization by automatically adjusting CPU and memory requests/limits based on actual usage.
    policies.kyverno.io/exclude-description: >-
      Resources are excluded from VPA creation if any of these conditions are met:
      1. StatefulSets with label 'operator.prometheus.io/mode'
      2. Resources with label 'auto-vpa/create=false'
      3. Resources in namespaces with label 'auto-vpa/create=false'
      4. Resources that have an existing HPA
spec:
  # Policy behavior configuration
  admission: true
  background: true
  rules:
    - name: create-vpa-resources-for-recommender-efficiency
      match:
        any:
          - resources:
              kinds:
                - Deployment
                - StatefulSet
                - DaemonSet
                - Prometheus
      exclude:
        any:
          - resources:
              namespaces:
                - kube-system
                - rook-ceph
                - kyverno
          # Exclude Prometheus StatefulSet pods, because VPA should target the Prometheus custom resource (parent)
          - resources:
              kinds:
              - StatefulSet
              selector:
                matchLabels:
                  operator.prometheus.io/mode: "*"
          # Exclude namespaces with label `auto-vpa/create="false"` from auto VPA creation
          - resources:
              namespaceSelector:
                matchLabels:
                  auto-vpa/create: "false"
          # Exclude pods with label `auto-vpa/create="false"` from auto VPA creation
          - resources:
              selector:
                matchLabels:
                  auto-vpa/create: "false"
      context:
        # Check if HPA exists for the workload
        - name: hpa
          apiCall:
            urlPath: "/apis/autoscaling/v2/namespaces/{{request.object.metadata.namespace}}/horizontalpodautoscalers"
            jmesPath: "items[?spec.scaleTargetRef.name == '{{request.object.metadata.name}}' && spec.scaleTargetRef.kind == '{{request.object.kind}}'].metadata.name | length(@)"
      preconditions:
        all:
          # Only create VPA if no HPA exists
          - key: "{{ hpa }}"
            operator: Equals
            value: 0
      # VPA resource generation configuration
      skipBackgroundRequests: false
      generate:
        generateExisting: true
        synchronize: true
        apiVersion: autoscaling.k8s.io/v1
        kind: VerticalPodAutoscaler
        name: "{{ request.object.metadata.name }}-vpa-prom"
        namespace: "{{ request.object.metadata.namespace }}"
        data:
          metadata:
            # Add owner reference to the VPA resource to ensure it's deleted when the workload is deleted
            ownerReferences:
              - apiVersion: "{{ request.object.apiVersion }}"
                kind: "{{ request.object.kind }}"
                name: "{{ request.object.metadata.name }}"
                uid: "{{ request.object.metadata.uid }}"
          spec:
            recommenders:                        
              - name: efficiency
            targetRef:
              apiVersion: "{{ request.object.apiVersion }}"
              kind: "{{ request.object.kind }}"
              name: "{{ request.object.metadata.name }}"
            updatePolicy:
              updateMode: "Auto"
              minReplicas: 1
            resourcePolicy:
              containerPolicies:
                - containerName: '*'
                  controlledResources: ["cpu", "memory"]
                  controlledValues: "RequestsAndLimits"
                  minAllowed:
                    cpu: "10m"
                    memory: "10Mi"
                  maxAllowed:
                    cpu: "5"
                    memory: "5Gi"
```


## Cleanup VPA by Namespace Labels

```yaml
apiVersion: kyverno.io/v2
kind: ClusterCleanupPolicy
metadata:
  name: cleanup-vpa-resources-by-namespace-labels
  annotations:
    policies.kyverno.io/title: Cleanup VPA Resources by Namespace Labels
    policies.kyverno.io/category: Resource Management
    policies.kyverno.io/severity: low
    policies.kyverno.io/subject: VerticalPodAutoscaler
    policies.kyverno.io/description: >-
      This policy automatically deletes all VPA resources in namespaces that have the label 'app.kubernetes.io/managed-by=kyverno'.
spec:
  schedule: "*/15 * * * *"  # Run every 15 minutes
  match:
    any:
      - resources:
          kinds:
            - VerticalPodAutoscaler
          namespaceSelector:
            matchLabels:
              auto-vpa/create: "false"
          selector:
            matchLabels:
              app.kubernetes.io/managed-by: kyverno
```

## Cleanup VPA by when HPA exists

```yaml
apiVersion: kyverno.io/v2
kind: ClusterCleanupPolicy
metadata:
  name: cleanup-vpa-resources-if-hpa-exists
  annotations:
    policies.kyverno.io/title: Cleanup VPA Resources if HPA Resource exists for the same Workload
    policies.kyverno.io/category: Resource Management
    policies.kyverno.io/severity: low
    policies.kyverno.io/subject: VerticalPodAutoscaler
    policies.kyverno.io/description: >-
      This policy automatically deletes VPA resources if HPA resource exists for the same workload.
spec:
  schedule: "*/15 * * * *"  # Run every 15 minutes
  match:
    any:
      - resources:
          kinds:
            - VerticalPodAutoscaler
          selector:
            matchLabels:
              app.kubernetes.io/managed-by: kyverno
  context:
    - name: hpaList
      apiCall:
        urlPath: "/apis/autoscaling/v2/horizontalpodautoscalers"
        jmesPath: "items"
        method: GET
  conditions:
    any:
      # Remove VPA resource if HPA resource exists for the workload
      - key: "{{ hpaList[?metadata.namespace == '{{target.metadata.namespace}}' && spec.scaleTargetRef.name == '{{target.spec.targetRef.name}}' && spec.scaleTargetRef.kind == '{{target.spec.targetRef.kind}}'] | length(@) }}"
        operator: GreaterThan
        value: 0
```

## RBAC

```yaml
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kyverno-vpa-admin
rules:
  - apiGroups: ["autoscaling.k8s.io"]
    resources: ["verticalpodautoscalers"]
    verbs: ["create", "delete", "get", "list", "patch", "update", "watch"]
  - apiGroups: ["autoscaling", "autoscaling/v2"]
    resources: ["horizontalpodautoscalers"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["monitoring.coreos.com"]
    resources: ["prometheuses"]
    verbs: ["get", "list", "watch"]
  - apiGroups: ["apps"]
    resources: ["deployments", "statefulsets", "daemonsets"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: kyverno-vpa-admin
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: kyverno-vpa-admin
subjects:
  - kind: ServiceAccount
    name: kyverno-background-controller
    namespace: kyverno
  - kind: ServiceAccount
    name: kyverno-admission-controller 
    namespace: kyverno
  - kind: ServiceAccount
    name: kyverno-cleanup-controller
    namespace: kyverno
  - kind: ServiceAccount
    name: kyverno-reports-controller
    namespace: kyverno
```

---

## VPA Configuration (Scope save Resources)

**Example VPA configuration (Helm values) to save resources**

```yaml
recommender:
  extraArgs:
    # More about the parameters: https://github.com/kubernetes/autoscaler/blob/master/vertical-pod-autoscaler/FAQ.md#what-are-the-parameters-to-vpa-recommender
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
    ## Memory
    recommendation-lower-bound-memory-percentile: 0.50
    target-memory-percentile: 0.70
    recommendation-upper-bound-memory-percentile: 0.80
    oom-bump-up-ratio: 1.5
    oom-min-bump-up-bytes: 104857600 # 100Mi
    humanize-memory: true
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

updater:
  extraArgs:
    updater-interval: 5m
    in-recommendation-bounds-eviction-lifetime-threshold: 24h
    pod-update-threshold: 0.2
```

