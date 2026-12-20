# Logging-Operator

## Example Configuration (Helm values) for Loki
```yaml
logging:
  enabled: true
  allowClusterResourcesFromAllNamespaces: false
  #watchNamespaces:
  fluentbit: 
    resources:
      requests:
        cpu: 10m
        memory: 50Mi
      limits:
        cpu: null
        memory: 200Mi
    tolerations:
      - operator: "Exists"
    metrics:
      serviceMonitor: true
      prometheusRules: true
  fluentd:
    scaling:
      replicas: 2
    resources:
      requests:
        cpu: 50m
        memory: 100Mi
      limits:
        cpu: null
        memory: 1Gi
    metrics:
      serviceMonitor: true
      prometheusRules: true
    bufferStorageVolume:
      pvc:
        spec:
          accessModes:
            - ReadWriteOnce
          resources:
            requests:
              storage: 10Gi
  eventTailer:
    name: all-kubernetes-events
    pvc:
      accessModes:
        - ReadWriteOnce
      volumeMode: Filesystem
      storage: 1Gi
#    # Comment out `resources` because it will not be configured (maybe a bug)
#    resources:
#      requests:
#        cpu: 10m
#        memory: 50Mi
#      limits:
#        cpu: null
#        memory: 200Mi
  clusterFlows:
    - name: all-logs
      spec:
        filters:
          - tag_normaliser: {}
        match:
          - exclude: 
              labels:
                app.kubernetes.io/name: event-tailer
          - select: {}
        globalOutputRefs: 
          - loki-all-output
    - name: all-kubernetes-events
      spec:
        filters:
          - tag_normaliser: {}
        match:
          - select: 
              labels:
                app.kubernetes.io/name: event-tailer
        globalOutputRefs: 
          - loki-all-output
  clusterOutputs:
    - name: loki-all-output
      spec:
        loki:
          url: http://loki-gateway.loki.svc.cluster.local
          line_format: key_value
          configure_kubernetes_labels: true
          extract_kubernetes_labels: true
          include_thread_label: false
          drop_single_key: true
          remove_keys: 
            - logtag
            - stream
            - time
          buffer:
            disable_chunk_backup: true
            flush_thread_count: 8
            flush_mode: immediate
            timekey: 1m
            timekey_wait: 5s
#    # The following can be used to test the log forwarding. You have to enable `testReceiver.enabled=true`
#    - name: test-receiver
#      spec:
#        http:
#          endpoint: http://logging-operator-test-receiver:8080
#          content_type: application/json
#          buffer:
#            type: memory
#            timekey: 1s
#            timekey_wait: 1s

securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]

# Logging-Operator Limits & Requests 
resources: 
  limits:
    memory: 200Mi
  requests:
    cpu: 5m
    memory: 50Mi

testReceiver:
  enabled: false

monitoring:
  serviceMonitor:
    enabled: true

```

## Fluent-bit LivenessProbe

[GitHub Bug](https://github.com/fluent/fluent-bit/issues/9927): From time to time, the fluent-bit application hangs and stops collecting logs. No activity is performed, there are no logs from fluent-bit itself, and metrics stop being generated. The Kubernetes pod does not crash or restart when this issue occurs, and it remains in the `Ready` state.

The following LivenessProbe can be used to address this issue, ensuring that the pods are restarted when a hang occurs (this needs the `*-debug` image):

```yaml
...
      livenessProbe:
        exec:
          # The following check monitors the Fluent Bit metric "fluentbit_input_records_total{name="tail.0"}" to ensure log intake is progressing as expected.
          # - It checks (and initializes, if needed) a reference file for the last recorded input count.
          # - It fetches the current count from the Fluent Bit Prometheus endpoint.
          # - If the new count is less than or equal to the previous value, it reports an error
          #   and exits (which may indicate issues with log collection or Kubernetes API).
          # - If the count is valid (>=0), it updates the reference file for the next check.
          command:
            - /bin/bash
            - -exc
            - >
              [ -e ./lastInputRecordsTotal ] || echo 0 > ./lastInputRecordsTotal;
              function getInputRecordsTotal() { 
                set -o pipefail; curl -s --connect-timeout 5 --retry 3 -f http://localhost:2020/api/v1/metrics/prometheus | grep '^fluentbit_input_records_total{name="tail.0"}' | awk '{print $2}' || echo 0;
              };
              T=$(getInputRecordsTotal); test -e ./lastInputRecordsTotal && { test $(cat ./lastInputRecordsTotal) -ge $T && { echo "The input records is too low, maybe there are some issue with the Kubernetes API (current input records = $T)"; exit 1;} ;}; test $T -ge 0 && { echo "$T" >| ./lastInputRecordsTotal; } || true;
        initialDelaySeconds: 300
        periodSeconds: 60
        successThreshold: 1
        failureThreshold: 5
        timeoutSeconds: 5
```

-> Maybe there is a better solution described in this [GitHub comment](https://github.com/fluent/fluent-bit/issues/9927#issuecomment-3112887517).


---
## Java Exception Generator
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: java-exception-generator
spec:
  replicas: 1
  selector:
    matchLabels:
      app: java-exception-generator
  template:
    metadata:
      labels:
        app: java-exception-generator
    spec:
      containers:
      - name: exception-generator
        image: jlamoree/java-container-exception-generator:latest
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```