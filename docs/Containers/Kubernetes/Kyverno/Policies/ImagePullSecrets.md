# ImagePullSecrets

## Remove ImagePullSecrets References

```yaml
apiVersion: policies.kyverno.io/v1
kind: MutatingPolicy
metadata:
  name: remove-image-pull-secrets
  annotations:
    policies.kyverno.io/title: Remove imagePullSecrets from Pods
    policies.kyverno.io/description: >-
      Removes spec.imagePullSecrets from Pods so image pulls use the node-level registry credentials configured in containerd.
spec:
  evaluation:
    background:
      enabled: false
  matchConstraints:
    resourceRules:
      - apiGroups: [""]
        apiVersions: ["v1"]
        resources: ["pods"]
        operations: ["CREATE"]
  matchConditions:
    - name: has-image-pull-secrets
      expression: >-
        has(object.spec.imagePullSecrets) &&
        size(object.spec.imagePullSecrets) > 0
  mutations:
    - patchType: JSONPatch
      jsonPatch:
        expression: |
          [
            JSONPatch{
              op: "remove",
              path: "/spec/imagePullSecrets"
            }
          ]****
```