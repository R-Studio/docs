# Patch Limits & Requests

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: patch-limits-and-requests-and-remove-cpu-limits
  annotations:
    policies.kyverno.io/title: Set Default Requests, Memory Limits, and Remove CPU Limits
    policies.kyverno.io/category: Resource Management
    policies.kyverno.io/severity: medium
    policies.kyverno.io/subject: Pod
    policies.kyverno.io/description: >-
      This policy sets default CPU requests to 100m and memory requests to 200Mi if not specified,
      removes CPU limits if they exist, and sets memory limits to 2x of memory requests.
      If the pod has label "example.com/resources-memory-limit", that value is used instead.
      Applies to all container types (regular containers, initContainers, and ephemeralContainers)
      during Pod creation.
      If the memory limits are to be overwritten, this can be done using the label 'example.com/resources-memory-limit'. 
      This should only be done if absolutely necessary, to avoid increasing the ratio too much.
    pod-policies.kyverno.io/autogen-controllers: none
spec:
  background: false
  rules:
    - name: patch-limits-and-requests-and-remove-cpu-limits
      match:
        any:
          - resources:
              kinds:
                - Pod
              operations:
                - CREATE
      skipBackgroundRequests: true
      mutate:
        foreach:
          - list: "request.object.spec.[ephemeralContainers, initContainers, containers][]"
            patchStrategicMerge:
              annotations:
                kyverno.io/limits-and-requests-patch-timestamp: "{{ time_now_utc() }}"
                kyverno.io/limits-and-requests-policy-name: patch-limits-and-requests-and-remove-cpu-limits
              spec:
                ephemeralContainers:
                  - (name): "{{ element.name }}"
                    resources:
                      requests:
                        cpu: "{{ element.resources.requests.cpu || '100m' }}"
                        memory: "{{ element.resources.requests.memory || '200Mi' }}"
                      limits:
                        memory: "{{ request.object.metadata.labels.\"example.com/resources-memory-limit\"|| multiply( '{{ element.resources.requests.memory || '200Mi' }}', `2`) }}"
                        cpu: null
                initContainers:
                  - (name): "{{ element.name }}"
                    resources:
                      requests:
                        cpu: "{{ element.resources.requests.cpu || '100m' }}"
                        memory: "{{ element.resources.requests.memory || '200Mi' }}"
                      limits:
                        memory: "{{ request.object.metadata.labels.\"example.com/resources-memory-limit\" || multiply( '{{ element.resources.requests.memory || '200Mi' }}', `2`) }}"
                        cpu: null
                containers:
                  - (name): "{{ element.name }}"
                    resources:
                      requests:
                        cpu: "{{ element.resources.requests.cpu || '100m' }}"
                        memory: "{{ element.resources.requests.memory || '200Mi' }}"
                      limits:
                        memory: "{{ request.object.metadata.labels.\"example.com/resources-memory-limit\" || multiply( '{{ element.resources.requests.memory || '200Mi' }}', `2`) }}"
                        cpu: null
```