# LogQL Queries

## Find Failed Webhooks 

Find failed webhooks from `kube-apiserver` and `kube-controller-manager` maybe caused by a missing `NetworkPolicy`:
```LogQL
# Kube-Apiserver

{namespace=~"kube-system", component="kube-apiserver"} |= `failed calling webhook` 
| pattern `<_> failed calling webhook "<WEBHOOK_CR>": <_> "<WEBHOOK_URL>": <ERROR_MESSAGE>`
| line_format "ERROR: The {{.component}} in Namespace {{.namespace}} cannot reach {{.WEBHOOK_URL}} (maybe because of missing NetworkPolicies (source=remote-node))"


# Kube-Controller-Manager

{namespace=~"kube-system", component="kube-controller-manager"} |= `failed calling webhook` 
| pattern `<_> failed calling webhook \"<WEBHOOK_CR>\": <_> \"<WEBHOOK_URL>\": <ERROR_MESSAGE>"`
| line_format "ERROR: The {{.component}} in Namespace {{.namespace}} cannot reach {{.WEBHOOK_URL}} (maybe because of missing NetworkPolicies (source=remote-node))"
```
