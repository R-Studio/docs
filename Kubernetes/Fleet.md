# Fleet

## Troubleshooting
### GitRepo stuck in Modified state (kube-prometheus-stack)
![](../../zz/images/rancher_fleet_modified.png)

**Issue:** This happens when Fleet catches the final object being different from what you originally requested.
In the above screenshot we can see that two objects got modified at runtime - `MutatingWebhookConfiguration` and `ValidatingWebhookConfiguration`. If we download the YAML file of the affected bundle and navigate to the `summary:` section, we'll see that the `/webhooks` object has been patched during runtime. 
> Note: A more proper way might be to fine-tune the excluded objects, i.e. `/webhooks/0/<object name>`.


**Solution**
* Implement *[diffs](https://fleet.rancher.io/bundle-diffs/)* to let Fleet know this changes can be ignored, like the following example:
```yaml
defaultNamespace: cattle-monitoring-system

helm:
  repo: https://charts.rancher.io
  chart: rancher-monitoring
  version: 100.1.2+up19.0.3
  releaseName: rancher-monitoring
  valuesFiles:
    - values_prometheus-operator.yaml
targetCustomizations:
- name: test
  clusterSelector:
    matchLabels:
      env: test
  helm:
    valuesFiles: 
      - values_prometheus-operator_test.yaml
diff:
  comparePatches:
    - apiVersion: admissionregistration.k8s.io/v1
      kind: MutatingWebhookConfiguration
      name: rancher-monitoring-admission
      operations:
        - {"op":"remove", "path":"/webhooks"}
    - apiVersion: admissionregistration.k8s.io/v1
      kind: ValidatingWebhookConfiguration
      name: rancher-monitoring-admission
      operations:
        - {"op":"remove", "path":"/webhooks"}
```
*More information's are in this [GitHub](https://github.com/rancher/fleet/issues/715) issue, thanks to [timofey-drozhzhin](https://github.com/timofey-drozhzhin)*
