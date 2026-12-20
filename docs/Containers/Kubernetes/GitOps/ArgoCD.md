# ArgoCD
*[ArgoCD](https://argo-cd.readthedocs.io/en/stable/) is a declarative continuous delivery tool for Kubernetes. It can be used as a standalone tool or as a part of your CI/CD workflow to deliver needed resources to your clusters.*

## Setup
### Create Server Admin Password

To create the bcrypt hashed Admin password for the Helm value `configs.secret.argocdServerAdminPassword` you can run the following Docker command: 

```powershell
docker run --rm httpd:alpine htpasswd -nbBC 10 "" <PASSWORD_YOU_WANT_TO_SET> | ForEach-Object { $_ -replace ":", "" -replace '$2y', '$2a' }
```


---
## Troubleshooting

### Resources always OutOfSync
#### Cause
It is possible for an application to be `OutOfSync` even immediately after a successful Sync operation. Some reasons for this might be:

- There is a bug in the manifest, where it contains extra/unknown fields from the actual K8s spec. These extra fields would get dropped when querying Kubernetes for the live state, resulting in an `OutOfSync` status indicating a missing field was detected.
- The sync was performed (with pruning disabled), and there are resources which need to be deleted.
- A controller, `MutatingWebhookConfiguration` or `ValidatingWebhookConfiguration` is altering the object after it was submitted to Kubernetes in a manner which contradicts Git.
- A Helm chart is using a template function such as `randAlphaNum`, which generates different data every time helm template is invoked.
- For Horizontal Pod Autoscaling (HPA) objects, the HPA controller is known to reorder `spec.metrics` in a specific order. See [Kubernetes issue #74099](https://github.com/kubernetes/kubernetes/issues/74099). To work around this, you can order `spec.metrics` in Git in the same order that the controller prefers.

#### Solution (system-level)
Ignored differences can be configured for a specified group and kind in `resource.customizations` key of `argocd-cm` ConfigMap.  
If you install ArgoCD's Helm chart, you can add it with the following Helm values:
```yaml
configs:
  cm:
    resource.customizations.ignoreDifferences.admissionregistration.k8s.io_MutatingWebhookConfiguration: |
      jqPathExpressions:
      - '.webhooks[]?.clientConfig.caBundle'
    resource.customizations.ignoreDifferences.admissionregistration.k8s.io_ValidatingWebhookConfiguration: |
      jqPathExpressions:
      - '.webhooks[]?.clientConfig.caBundle'
```
*[Source](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/#system-level-configuration)*



