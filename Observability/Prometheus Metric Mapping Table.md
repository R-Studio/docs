# Prometheus Metric Mapping Table
You can use the following table to determine whether you have metrics for each component:

| Component                                                 | Metric                                         | Identifier-Prefix          |
| --------------------------------------------------------- | ---------------------------------------------- | -------------------------- |
| Etcd                                                      | `etcd_cluster_version`                         | `etcd_`                    |
| Kubernetes API Server (`kube-apiserver`)                  | `apiserver_audit_event_total`                  | `apiserver_`               |
| Kubernetes Scheduler (`kube-scheduler`)                   | `scheduler_pending_pods`                       | `scheduler_`               |
| Kubernetes State Metrics (`kube-state-metrics`)           | `kube_pod_labels`                              | `kube_`                    |
| Kubernetes Controller Manager (`kube-controller-manager`) | `workqueue_adds_total`                         | -                          |
| Kubelet<br>cAdvisor                                       | `kubelet_active_pods`<br>`container_last_seen` | `kubelet_`<br>`container_` |
| Node Exporter                                             | `node_boot_time_seconds`                       | `node_`                    |
