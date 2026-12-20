# Kubectl

_The [Kubernetes](index.md) command-line tool, [Kubectl](Kubectl.md) allows you to run commands against Kubernetes clusters. You can use kubectl to deploy applications, inspect and manage cluster resources, and view logs._

## Basic Commands

Get configured contexts: `kubectl config get-contexts`  
Switch context: `kubectl config use-context <NAME>`  
Get pods: `kubectl get pods -n <NAMESPACE>`  
Kill pod: `kubectl delete pods -n <NAMESPACE> <POD_NAME> --force --grace-period=0`  
Describe pod: `kubectl describe pod -n <NAMESPACE> <POD_NAME>`  
Get persistent volumes: `kubectl get pvc`  
Get node labels: `kubectl get nodes --show-labels`

Get pods filtered on label: `kubectl get pods --all-namespaces -l app=nginx`  
Open container shell: `kubectl exec -n <NAMESPACE> --stdin --tty <POD_NAME> --container <CONTAINER_NAME> -- /bin/sh`  
Apply from pipe: `<STRING> | kubectl apply -f -`


## Advanced Commands

Sort by (for example pod names): `kubectl get pods --all-namespaces --sort-by=.metadata.name`  
Sort by (for example persistent volumes): `kubectl get pods --all-namespaces --sort-by=.spec.capacity.storage`  
Sort by (for example events): `kubectl get events --sort-by=.metadata.creationTimestamp`  
Help for a CRD (example "matchers" in Kind=AlertmanagerConfig): `kubectl explain alertmanagerconfig.spec.route.matchers`  
Get all CRD versions: `kubectl get crd --output=custom-columns="CRD:.metadata.name,version:.spec.versions[*].name"`

Get all unhealthy Pods: `kubectl get pods --field-selector=status.phase!=Running,status.phase!=Succeeded --all-namespaces`

Get privileged Pods: `kubectl get pod -A -o custom-columns=NAMEPSACE:.metadata.namespace,POD:.metadata.name,PRIVILEGED:.spec.containers[].securityContext.privileged | grep true`

Check rollout status: `kubectl rollout status daemonsets,deployments,statefulsets --timeout=300s -n <NAMESPACE>`

Get Pod YAML without internal fields ([kubectl-neat](https://github.com/itaysk/kubectl-neat) alternative): `kubectl get pod <POD_NAME> -o yaml | yq eval 'del(.metadata.resourceVersion,.metadata.uid,.metadata.selfLink,.metadata.creationTimestamp,.metadata.annotations,.metadata.generation,.metadata.ownerReferences,.metadata.managedFields,.metadata.generateName,.status)' -`

Decode base64 secret with a data file: `kubectl get secret promtail -o 'go-template={{index .data "promtail.yaml"}}' | base64 -d`

Delete multiple CRDs: `kubectl delete crd $(kubectl get crd -A | grep "logging.banzaicloud.io" | awk '{print $1}')`

Get enabled Kubernetes feature gates: `kubectl get --raw /metrics | grep kubernetes_feature_enabled`

Debug a node: `kubectl debug node/<NODE_NAME> -it --image=alpine --profile=sysadmin`

Get all roles of a service account: 
```yaml
kubectl get rolebindings,clusterrolebindings \
  --all-namespaces  \
  -o custom-columns='KIND:kind,NAMESPACE:metadata.namespace,NAME:metadata.name,SERVICE_ACCOUNTS:subjects[?(@.kind=="ServiceAccount")].name' | grep "<SERVICE_ACCOUNT_NAME>"
```

Create file and apply (secret example)

_Because `kubectl create` can only be run once, you can output the secret as YAML and pipe this to `kubectl apply`._

`kubectl create secret generic <SECRET_NAME> -n <NAMESPACE> --from-literal=<USERNAME_VARIABLE>=<USERNAME> --from-literal=<PASSWORD_VARIABLE>=<PASSWORD> --dry-run=client -o yaml | kubectl apply -f -`

Get all Kubernetes resources of a namespace: `kubectl get --show-kind --ignore-not-found $(kubectl api-resources --verbs=list --namespaced -o name | paste -s -d, -) $@ -n <YOUR_NAMESPACE>`

Get [priority](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) of all pods: `kubectl get pods --all-namespaces -o custom-columns=NAME:.metadata.name,PRIORITY:.spec.priorityClassName,VALUE:.spec.priority`

Get all failed pods: `kubectl get pods --field-selector=status.phase=Failed --output=custom-columns="NAMESPACE:metadata.namespace,POD:metadata.name,STATUS:status.phase,REASON:status.reason,Message:status.message" --all-namespaces`

Remove all failed pods: `kubectl delete pods --field-selector=status.phase=Failed --all-namespaces`

-> More in the [Cheatsheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)



## Namespaces
Get all namespaces: `kubectl get namespace`

Create namespace: `kubectl create namespace <NAMESPACE_NAME>`

Create namespace (example YAML): 
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: <NAMESPACE>
```
-> Apply namespace: `kubectl apply -f .\namespace.yml`



## Port-Forward
You can connect to any app running in a Kubernetes Cluster with `port-forward` even when there is no service or ingress.

`kubectl port-forward <WORKLOAD_TYPE>/<WORKLOAD_NAME> <LOCAL_PORT>:<CONTAINER_PORT> -n <NAMESPACE>`

Example:

`kubectl port-forward service/minio-console 9001:9001 -n minio`




## Examples
### Deployment of a basic Nginx Server
deployment.yaml:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: <DEPLOYMENT_NAME>
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```
-> Apply deployment: `kubectl apply -f .\deployment.yml -n <NAMESPACE>`


service.yaml:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: <SERVICE_NAME>
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
  # By default and for convenience, the `targetPort` is set to the same value as the `port` field.
  - port: 80
    targetPort: 80
    # Optional field
    # By default and for convenience, the Kubernetes control plane will allocate a port from a range (default: 30000-32767)
    # nodePort: 30011
```
-> Apply service: `kubectl apply -f .\service.yml -n <NAMESPACE>`


ingress.yaml:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: <INGRESS_NAME>
spec:
  rules:
  - host: nginx.apps.yourdomain.ch
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: <SERVICE_NAME>
            port:
              number: 80
```
-> Apply ingress: `kubectl apply -f .\ingress.yaml -n <NAMESPACE>`



## Windows: Auto-completion
Add the following lines to your PowerShell profile (`notepad $PROFILE`):
```powershell
Set-Alias -Name k -Value kubectl
kubectl completion powershell | Out-String | Invoke-Expression
Register-ArgumentCompleter -CommandName k -ScriptBlock $__kubectlCompleterBlock
```

## Windows: automatically merge multiple kubeconfigs
Add the following lines to your PowerShell profile (`notepad $PROFILE`):
```powershell
## Multiple Kubeconfigs to One (reads all config* in folder .kube and merges to .kube\config)
$env:KUBECONFIG="$((Get-ChildItem $HOME\.kube\ -Filter config*).fullname | Join-String -Separator ';')"
kubectl config view --merge --flatten > $HOME\.kube\config
$env:KUBECONFIG=""
```

## Dynamically set $KUBECONFIG
```fish
# Dynamically set KUBECONFIG to include default config and all config-* files 
set -l kubeconfigs
test -f $HOME/.kube/config; and set -a kubeconfigs $HOME/.kube/config
for f in $HOME/.kube/config-*
    test -f $f; and set -a kubeconfigs $f
end
if set -q kubeconfigs[1]
    set -gx KUBECONFIG (string join : $kubeconfigs)
end
```

## Copy Files between K8s Clusters with tar
The following commands copies the contents of `/folder1` and `/folder2` from `pod-1` to the same location in `pod-2`. This requires both pods to have `tar` installed, but assuming it is then you can copy data from one pod to another pod. Run this command **on a Linux/WSL** machine.
```bash
kubectl exec pod-1 -n <NAMESPACE> --kubeconfig=<KUBECONFIG> --context=<CONTEXT> -- tar cf - /folder1 /folder2 | kubectl exec -i pod-2 -n loki --kubeconfig=<KUBECONFIG> --context=<CONTEXT> -- tar xvf - -C /
```

> **Note**: This passes all of the traffic through your local machine which may limit the effective throughput for the transfer when working with remote Kubernetes clusters. Add `-z` to enable compression if needed. [*Source*](https://justyn.io/til/copy-files-directories-from-one-kubernetes-pod-to-another-kubernetes-pod/)



## Expand Persistent Volume of a StatefulSet
*Unfortunately expanding a PV of a StatefulSet is not supported ([GitHub Issue](https://github.com/kubernetes/kubernetes/issues/68737#issuecomment-1168654436)). But there is a little trick, I pieced this procedure together based on other [comments](https://github.com/kubernetes/kubernetes/issues/68737).*

1. `kubectl edit pvc <NAME>` for each PVC in the StatefulSet, to increase its capacity.
2. `kubectl delete sts --cascade=orphan <NAME>` to delete the StatefulSet and leave its pods.
3. `kubectl apply -f <NAME>` to recreate the StatefulSet.
4. `kubectl rollout restart sts <NAME>` to restart the pods, one at a time. During restart, the pod's PVC will be resized.



---
## Troubleshooting Kubernetes
### Kubectl: Get Containers Resource Configuration (find Containers without configured Resources)
**JSONPATH**

`kubectl get pods -n <NAMESPACE> -o jsonpath="{range .items[*]}{.metadata.name}{'\t'}{.spec.containers[*].resources}{'\n'}{end}"`

**Custom Columns**

`kubectl get pods -n grafana --output=custom-columns="POD:.metadata.name,CONTAINERS:.spec.containers[*].name,REQUESTS:.spec.containers[*].resources.requests,LIMITS:.spec.containers[*].resources.limits"`


### Kubectl: Remove Finalizers
In this example we remove all finalizers from `VolumeSnapshotContents`:

`kubectl get VolumeSnapshotContent -o json -n <NAMESPACE> | jq '.items[].metadata.finalizers = []' | kubectl replace -f -`


### Kubectl: Remove Namespace Finalizers (the hardcore way)
```bash
kubectl get ns <YOUR_NAMESPACE> -o json | jq '.spec.finalizers=[]' | \
  curl -X PUT http://localhost:8001/api/v1/namespaces/<YOUR_NAMESPACE>/finalize -H "Content-Type: application/json" --data @-
```


### Running tcpdump inside a Container
`kubectl debug -it <POD> -n <NAMESPACE> --image=dockersec/tcpdump --target <CONTAINER> -- sh`

For example output all DNS queries: `tcpdump -l port 53 2>/dev/null | grep --line-buffered ' A? ' | cut -d' ' -f8`

