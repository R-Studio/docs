# Sealed Secrets (Operator)
*[Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) provides declarative Kubernetes Secret Management in a secure way. Since the Sealed Secrets are encrypted, they can be safely stored in a code repository. There is a [Helm chart](https://artifacthub.io/packages/helm/bitnami-labs/sealed-secrets) for the Operator.*

Sealed Secrets is composed of two parts:

- A cluster-side controller / operator
- A client-side utility: `kubeseal`

## Usage
### Seal/Encrypt secret
```
# Create & seal secret
kubectl create secret generic secret-name --dry-run=client --from-literal=password=passwordvalue -o yaml -n <NAMESPACE> |
kubeseal --controller-name=sealed-secrets --controller-namespace=sealed-secrets -o yaml > mysealedsecret.yaml

# Deploy sealed secret
kubectl apply -f mysealedsecret.yaml
```

### Seal/Encrypt secret (offline)
```
# Fetch cert (it is needed for encryption)
kubeseal --controller-name=sealed-secrets --controller-namespace=sealed-secrets --fetch-cert > mycert.pem

# Create & seal secret
kubectl create secret generic secret-name --dry-run=client --from-literal=password=passwordvalue -o yaml -n <NAMESPACE> |
kubeseal --cert mycert.pem -o yaml > mysealedsecret.yaml

# Deploy sealed secret
kubectl apply -f mysealedsecret.yaml
```

### Unseal/Decrypt sealed secret locally with recovery key
```
# You export all private recovery keys! Be careful with this keys, no one should know it!
kubectl get secret -n sealed-secrets -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml > sealed-secrets-key.yaml

kubeseal --recovery-unseal --recovery-private-key sealed-secrets-key.yaml -f mysealedsecret.yaml -o yaml
```

### Re-encrypt sealed secret
```
kubeseal --controller-name=sealed-secrets --controller-namespace=sealed-secrets --re-encrypt -f mysealedsecret.yaml
```
