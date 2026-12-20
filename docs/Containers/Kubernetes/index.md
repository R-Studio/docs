# Kubernetes
*Kubernetes, also known as K8s, is an open-source system for automating deployment, scaling, and management of containerized applications.*

## Resources
### Secrets
*A [Secret](https://kubernetes.io/docs/concepts/configuration/secret) is an object that contains a small amount of sensitive data such as a password, a token, or a key. Such information might otherwise be put in a [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) specification or in a [container image](https://kubernetes.io/docs/reference/glossary/?all=true#term-image). Using a Secret means that you don't need to include confidential data in your application code.*

#### Creating Secrets
**Kubectl (example for USERNAME and PASSWORD)**
```console
kubectl create secret generic <SECRET_NAME> -n <NAMESPACE> --from-literal=<USERNAME_VARIABLE>=<USERNAME> --from-literal=<PASSWORD_VARIABLE>=<PASSWORD>
```

**YAML**
```yaml
apiVersion: v1
kind: Secret
metadata:
 name: <SECRET_NAME>
stringData:
 <USERNAME_VARIABLE>: <USERNAME>
 <PASSWORD_VARIABLE>: <PASSWORD>
```

[Useful article](https://medium.com/avmconsulting-blog/secrets-management-in-kubernetes-378cbf8171d0#:~:text=Kubernetes%20Secrets%20are%20secure%20objects%20which%20store%20sensitive%20data%2C%20such,how%20sensitive%20data%20is%20used) 


### Workload Resource
| Workload Resource         | Description / Use Case                                                                                                                                                                  |
| ------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Deployment and ReplicaSet | ReplicaSets are managed via declarative statements in a Deployment. Deployments are used for stateless applications such as API gateways or an Nginx webserver.                                                                                 |
| StatefulSet               | StatefulSets are often used for stateful applications. StatefulSets can also be used for highly available applications and applications that need multiple pods and server leaders. For example, a highly available RabbitMQ messaging service. |
| DaemonSet                 | DaemonSets ensures that every node in the cluster runs a copy of pod. For use cases where you’re collecting logs or monitoring node performance, this daemon-like workload works best.                                                          |
| Job and CronJob           | CronJobs and Jobs are used to run pods that only need to run at specific times, such as creating a database backup.                                                                                                                             |



### Deployment: Volume Mounts
#### ConfigMap as a File (Volume Mount)
You can use a ConfigMap as a file, respectively as a VolumeMount in your pod.  
Example: 

The binary of an container application is in /app and will be run when the containers starts (ENTRYPOINT -> Image).

> **IMPORTANT:** Don't mount the volume in /app because you get an error and the application not works. Instead mount the volume to an unused directory name (in this example /app/config (red)).

![](attachments/kubernetes-deployment-configmap-as-volume.png)

-> [Official Documentation](https://kubernetes.io/docs/concepts/configuration/configmap/#using-configmaps-as-files-from-a-pod)



## Liveness, Readiness and Startup Probes
- The [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/) uses **liveness** probes to know when to **restart a container**.
- The [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/) uses **readiness** probes to know when a container is **ready to start accepting** traffic.
- The [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet/) uses **startup** probes to know when a container **application has started**. If such a probe is configured, it disables liveness and readiness checks until it succeeds, making sure those probes don't interfere with the application startup.

### Probes
[Probes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.23/#probe-v1-core) have a number of fields that you can use to more precisely control the behaviour the probes:

- `initialDelaySeconds`: Number of seconds after the container has started before liveness or readiness probes are initiated. **Defaults to 0 seconds**. Minimum value is 0.
- `periodSeconds`: How often (in seconds) to perform the probe. **Default to 10 seconds.** Minimum value is 1.
- `timeoutSeconds`: Number of seconds after which the probe times out. **Defaults to 1 second.** Minimum value is 1.
- `successThreshold`: Minimum consecutive successes for the probe to be considered successful after having failed. **Defaults to 1.** Must be 1 for liveness and startup Probes. Minimum value is 1.
- `failureThreshold`: When a probe fails, Kubernetes will try `failureThreshold` times before giving up. Giving up in case of liveness probe means restarting the container. In case of readiness probe the Pod will be marked Unready. **Defaults to 3.** Minimum value is 1.

#### Probe Types
- **exec:** check with running commands inside the container, example:
```yaml
...
    livenessProbe:
      exec:
        command:
        - cat
        - /tmp/healthy
      initialDelaySeconds: 5
      periodSeconds: 5
```
*The `periodSeconds` field specifies that the kubelet should perform a liveness probe every 5 seconds. The `initialDelaySeconds` field tells the kubelet that it should wait 5 seconds before performing the first probe. To perform a probe, the kubelet executes the command `cat /tmp/healthy` in the target container. If the command succeeds, it returns 0, and the kubelet considers the container to be alive and healthy. If the command returns a non-zero value, the kubelet kills the container and restarts it.*

- **httpGet:** check with an HTTP GET request, example:
```yaml
...
    livenessProbe:
      httpGet:
        path: /healthz
        port: 8080
        httpHeaders:
        - name: Custom-Header
          value: Awesome
      initialDelaySeconds: 5
      periodSeconds: 5
```
*To perform a probe, the kubelet sends an HTTP GET request to the server that is running in the container and listening on port 8080. If the handler for the server's `/healthz` path returns a success code, the kubelet considers the container to be alive and healthy. If the handler returns a failure code, the kubelet kills the container and restarts it. Any code greater than or equal to 200 and less than 400 indicates success. Any other code indicates failure.*

- **tcpSocket:** check with a TCP socket, example:
```yaml
...
    livenessProbe:
      tcpSocket:
        port: 8080
      initialDelaySeconds: 5
      periodSeconds: 5
```
*The kubelet will run the liveness probe 5 seconds after the container starts. This will attempt to connect to the container on port 8080. If the liveness probe fails, the container will be restarted.*

- **grpc (K8s >= v1.23):** check with gRPC Health Checking Protocol (the application has to implement this), example:
```yaml
...
    livenessProbe:
      grpc:
        port: 2379
      initialDelaySeconds: 10
      periodSeconds: 5
```

#### Startup Probe Example
Sometimes, you have to deal with applications that might require an additional startup time on their first initialization. The trick is to set up a startup probe with the same command, HTTP or TCP check, with a `failureThreshold * periodSeconds` long enough to cover the worse case startup time.
```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: liveness-port
  failureThreshold: 1
  periodSeconds: 10

startupProbe:
  httpGet:
    path: /healthz
    port: liveness-port
  failureThreshold: 30
  periodSeconds: 10
```
*Thanks to the startup probe, the application will have a maximum of 5 minutes (30 * 10 = 300s) to finish its startup. Once the startup probe has succeeded once, the liveness probe takes over to provide a fast response to container deadlocks. If the startup probe never succeeds, the container is killed after 300s and subject to the pod's `restartPolicy`.*

[Official Kubernetes Docs](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)



## Resource Management
By default, containers run with unbounded [compute resources](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) on a Kubernetes cluster. With resource quotas, cluster administrators can restrict resource consumption and creation on a [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces) basis. Within a namespace, a Pod or Container can consume as much CPU and memory as defined by the namespace's resource quota or by its limits. 

-> [Basic Resource Management](https://www.puzzle.ch/de/blog/articles/2021/11/04/basic-kubernetes-resource-management)


### Requests & Limits (Containers)
*When you specify a [Pod](https://kubernetes.io/docs/concepts/workloads/pods/), you can optionally specify how much of each resource a [container](https://kubernetes.io/docs/concepts/containers/) needs. 

- ***Requests:** When you specify the resource **request** for containers in a Pod, the [kube-scheduler](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/) uses this information to decide **which node to place the Pod on and reserves** at least the **request** amount of that system resource specifically for that container to use.* 
- ***Limits:** When you specify a resource **limit** for a container, the kubelet **enforces those limits so that the running container is not allowed to use more** of that resource than the limit you set.*

> **Note:** If a container specifies its own cpu/memory limit, but does not specify a cpu/memory request, Kubernetes automatically assigns a cpu/memory request that matches the limit. 

#### Best Practise
- **CPU**: Only set CPU requests. Don't set CPU limits!
- **Memory**: Set Memory limits equal to your requests!

-> This [blog "stop using cpu limits"](https://home.robusta.dev/blog/stop-using-cpu-limits/) explains why.


#### Example: Request & Limit
```yaml
...
    resources:
      requests:
        cpu: "500m"
        memory: "500Mi"
      limits:
        memory: "500Mi"
```


### Compute Resource Quotas (Namespace)
*A **resource quota**, defined by a `ResourceQuota` object, provides constraints that **limit aggregate resource consumption (REQUESTS & LIMITS) per namespace**. It can limit the quantity of objects that can be created in a namespace by type, as well as the total amount of compute resources that may be requested or limited by resources in that namespace.*


### Limit Ranges
*A LimitRange is a policy to constrain resource allocations (to Pods or Containers) in a namespace and can provides constraints that can:*

- Enforce minimum and maximum compute resources usage per Pod or Container in a namespace.
- Enforce minimum and maximum storage request per PersistentVolumeClaim in a namespace.
- Enforce a ratio between request and limit for a resource in a namespace.
- Set default request/limit for compute resources in a namespace and automatically inject them to Containers at runtime.

#### Example Limit Range
```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: default-limit-range
spec:
  limits:
  - default:
      cpu: 300m
      memory: 20Mi
    defaultRequest:
      cpu: 50m
      memory: 10Mi
    type: Container
```



### Known-Errors
**Error:** *Create Pod ... failed error: pods "..." is forbidden: failed quota: <YOUR_QUOTA>: must specify limits.cpu,limits.memory*

**Solution:** Add limits to your container deployment.

**Error:** *Create Pod ... failed error: pods "..." is forbidden: exceeded quota: <YOUR_QUOTA>, requested: limits.cpu=1600m, used: limits.cpu=1, limited: limits.cpu=2500m*

**Solution:** In this example my quota is exceeded (`limited - (requested + used) = -100m`). -> Increase your quota by at least 100m.



## Persistent Volumes
[Benchmarking Kubernetes Storage Solutions](https://www.vshn.ch/blog/benchmarking-kubernetes-storage-solutions/)

### Longhorn
*[Longhorn](https://github.com/longhorn/longhorn) delivers simplified, easy to deploy and upgrade, 100% open source, cloud-native hyper-converged persistent block storage without the cost overhead of open core or proprietary alternatives.*

#### Performance
Currently there is a big discussion about Longhorns performance, more details in the [GitHub Issue](https://github.com/longhorn/longhorn/issues/1541).

*-> Maybe this will be better in the future*



## Kubernetes Health API's
The Kubernetes API server provides 3 API endpoints (`livez` and `readyz`) to indicate the current status of the API server. For all endpoints, you can use the `verbose` parameter to print out the checks and their status. This can be useful for a human operator to debug the current status of the API server, it is not intended to be consumed by a machine (more [infos](https://kubernetes.io/docs/reference/using-api/health-checks/)). 

You can check the health by running: `curl -k https://localhost:6443/livez?verbose` or from a remote host with authentication: `kubectl get --raw='/readyz?verbose'`



### Migrate Data of a Persistent Volume
The following describes how to migrate data from one PV to another PV:

- Downscale all deployments that are using the old PV
- Create a new PVC
- Deploy a Pod (that has `cp` installed) for copying the files (example below)
- Start Terminal of the Pod 
	- Kubernetes: `kubectl exec -n <NAMESPACE> --stdin --tty <POD_NAME> -- /bin/sh` 
	- OpenShift: `oc rsh <POD_NAME>`
- Copy the data: `cp -rp <SOURCE> <DESTINATION>`
- After the copy is finished, remove the "copy pod"
- Change the Deployment to use the new PVC
- Upscale the Deployments

**Pod to copy data from one PV to another PV**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-copy
spec:
  containers:
    - name: pvc-copy
      image: alpine
      command: [ "/bin/sh", "-c", "--" ]
      args: [ "while true; do sleep 30; done;" ]
      volumeMounts:
        - name: <SOURCE_VOLUME>
          mountPath: /mnt/source
          readOnly: true
        - name: <DESTINATION_VOLUME>
          mountPath: /mnt/destination
  volumes:
    - name: <SOURCE_VOLUME>
      persistentVolumeClaim:
        claimName: <SOURCE_PVC_NAME>
    - name: <DESTINATION_VOLUME>
      persistentVolumeClaim:
        claimName: <DESTINATION_PVC_NAME>
```



## Assign Pods to Nodes
You can use any of the following methods to choose where Kubernetes schedules specific Pods:

- [nodeSelector](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodeselector) field matching against [node labels](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#built-in-node-labels)
- [Affinity and anti-affinity](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity)
- [nodeName](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodename) field
- Taints & tolerations

### Node Labels & nodeSelector
Adding labels to nodes allows you to target Pods for scheduling on specific nodes or groups of nodes. You can use `nodeSelector` for this functionality to ensure that specific Pods only run on nodes with certain isolation, security, or regulatory properties.

The *NodeRestriction* admission plugin prevents the kubelet from setting or modifying labels with a `node-restriction.kubernetes.io/` prefix. That means if you use node labels because of security reasons, then always use the prefix mentioned!

**Example (adding a label *restriction=internal*)**

1. Set a label on the nodes you want to isolate the pods to it: `kubectl label nodes <NODE_NAME> <YOUR_COMPANY_NAME>.node-restriction.kubernetes.io/restriction=internal
2. Use `nodeSelector` to assign the pods to the new labelled nodes:
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    env: test
spec:
  containers:
  - name: nginx
    image: nginx
    imagePullPolicy: IfNotPresent
  nodeSelector:
   <YOUR_COMPANY_NAME>.node-restriction.kubernetes.io/restriction: internal
```

#### Remove Node Label
To remove the label from the example above use: `kubectl label nodes <NODE_NAME> <YOUR_COMPANY_NAME>.node-restriction.kubernetes.io/restriction-`



### Affinity & Anti-Affinity
Some of the benefits of affinity and anti-affinity include:

- The affinity/anti-affinity language is more expressive. `nodeSelector` only selects nodes with all the specified labels. Affinity/anti-affinity gives you more control over the selection logic.
- You can indicate that a rule is _soft_ or _preferred_, so that the scheduler still schedules the Pod even if it can't find a matching node.
- You can constrain a Pod using labels on other Pods running on the node (or other topological domain), instead of just node labels, which allows you to define rules for which Pods can be co-located on a node.

The affinity feature consists of two types of affinity:

- **Node affinity** functions like the `nodeSelector` field but is more expressive and allows you to specify soft rules.
- Inter-pod affinity/**anti-affinity** allows you to constrain Pods against labels on other Pods.


#### Node Affinity
There are two types of node affinity:

- `requiredDuringSchedulingIgnoredDuringExecution`: The scheduler can't schedule the Pod unless the rule is met. This functions like `nodeSelector`, but with a more expressive syntax.
- `preferredDuringSchedulingIgnoredDuringExecution`: The scheduler tries to find a node that meets the rule. If a matching node is not available, the scheduler still schedules the Pod.

> **Note:** In the preceding types, `IgnoredDuringExecution` means that if the node labels change after Kubernetes schedules the Pod, the Pod continues to run.

**Pod example**
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: with-node-affinity
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: kubernetes.io/os
            operator: In
            values:
            - linux
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 1
        preference:
          matchExpressions:
          - key: another-node-label-key
            operator: In
            values:
            - another-node-label-value
  containers:
  - name: with-node-affinity
    image: k8s.gcr.io/pause:2.0
```

In this example, the following rules apply:

- The node _must_ have a label with the key `kubernetes.io/os` and the value is `linux`.
- The node _preferably_ has a label with the key `another-node-label-key` and the value `another-node-label-value`.

You can use the `operator` field to specify a logical operator for Kubernetes to use when interpreting the rules. You can use `In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt` and `Lt`. `NotIn` and `DoesNotExist` allow you to define node anti-affinity behaviour.


#### Inter-Pod Affinity & Anti-Affinity
Inter-pod affinity and anti-affinity allow you to constrain which nodes your Pods can be **scheduled based on the labels of Pods already running on that node**, instead of the node labels.

> **Note:** Inter-pod affinity and anti-affinity require substantial amount of processing which can slow down scheduling in large clusters significantly. We do **not recommend using them in clusters larger than several hundred nodes.**

To use inter-pod affinity, use the `affinity.podAffinity` field in the Pod spec. For inter-pod anti-affinity, use the `affinity.podAntiAffinity` field in the Pod spec.

**Example with podAntiAffinity**

*In the following example Deployment for the redis cache, the replicas get the label `app=store`. The `podAntiAffinity` rule tells the scheduler to avoid placing multiple replicas with the `app=store` label on a single node. This creates each cache in a separate node.*
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis-cache
spec:
  selector:
    matchLabels:
      app: store
  replicas: 3
  template:
    metadata:
      labels:
        app: store
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
          - labelSelector:
              matchExpressions:
              - key: app
                operator: In
                values:
                - store
            topologyKey: "kubernetes.io/hostname"
      containers:
      - name: redis-server
        image: redis:3.2-alpine
```



### Taints & Tolerations
*[Taints](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) and [tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) are a mechanism that allows you to ensure that pods are not placed on inappropriate nodes. **[Taints](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) are added to nodes, while [tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) are defined in the pod specification.** When you taint a node, it will repel all the pods except those that have a toleration for that taint. A node can have one or many taints associated with it.

For example, most Kubernetes distributions will automatically taint the master nodes so that one of the pods that manages the control plane is scheduled onto them and not any other data plane pods deployed by users. This ensures that the master nodes are dedicated to run control plane pods.* 

-> **[Useful Guide](https://www.densify.com/kubernetes-autoscaling/kubernetes-taints)**

#### Taint Effects
| Effect           | Description                                                                                                     |
| ---------------- | --------------------------------------------------------------------------------------------------------------- |
| NoSchedule       | The Kubernetes scheduler will only **allow** scheduling **pods that have tolerations** for the tainted nodes.           |
| PreferNoSchedule | The Kubernetes scheduler will try to **avoid** scheduling **pods that don’t have tolerations** for the tainted nodes.   |
| NoExecute        | Kubernetes will **evict the running pods** from the nodes if the pods **don’t have tolerations** for the tainted nodes. |

#### Taint Operations
The default value for `operator` is `Equal`. A toleration "matches" a taint if the keys are the same and the effects are the same, and:

- the `operator` is `Exists` (in which case no `value` should be specified), or
- the `operator` is `Equal` and the `values` are equal.
> **NOTE:** There are two special cases:
    An empty `key` with operator `Exists` matches all keys, values and effects which means this will tolerate everything.
    An empty `effect` matches all effects with key `key1`.


#### Commands
Get taints of all nodes: 
```shell
kubectl get nodes -o=custom-columns=NodeName:.metadata.name,TaintKey:.spec.taints[*].key,TaintValue:.spec.taints[*].value,TaintEffect:.spec.taints[*].effect
```

Add taint to a node:
```shell
kubectl taint nodes <NODE_NAME> <KEY>=<VALUE>:<TAINT_EFFECT>

#Example
kubectl taint nodes node01 type=internal:NoSchedule

#Remove example taint
kubectl taint nodes node01 type=internal:NoSchedule-
```


#### Example: Deploy Pod on Controlplane/etcd Nodes
For example you want to monitor your Kubernetes cluster using *Prometheus Node Exporter*, but your *Prometheus Node Exporter* pods are only deployed on the worker nodes (w01, w02 & w03). This is because you forgot to define tolerations to your pods specification. To add this toleration to your pods, first check your nodes taint configurations. The following is an example:
```console
NodeName   TaintKey                                                            TaintValue   TaintEffect
cp01       node-role.kubernetes.io/controlplane,node-role.kubernetes.io/etcd   true,true    NoSchedule,NoExecute
w01        <none>                                                              <none>       <none>
w02        <none>                                                              <none>       <none>
w03        <none>                                                              <none>       <none>
```

Now you know the taints and can configure the tolerations. Because I used the *Prometheus-Operator Helm chart* to deploy all *Prometheus Node Exporter* I had to add following in my Helm values:
```yaml
prometheus-node-exporter:
  tolerations:
    - key: node-role.kubernetes.io/controlplane
      operator: Exists
      effect: NoSchedule
    - key: node-role.kubernetes.io/etcd
      operator: Exists
      effect: NoExecute
```
*-> Normally this tolerations are defined in `spec.tolerations:`*


#### Tolerating all Taints
You can configure a pod to tolerate all taints by adding an `operator: "Exists"` toleration with no `key` and `value` parameters. Pods with this toleration are not removed from a node that has taints.
```yaml
...
  tolerations: 
    - operator: "Exists"
```

#### Default Tolerations on Namespace
There is a feature called [*PodTolerationRestriction*](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#podtolerationrestriction) to define default tolerations or restrict tolerations on namespace level. Example for namespace annotations:
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: apps-that-need-nodes-exclusively
  annotations:
    scheduler.alpha.kubernetes.io/defaultTolerations: '[{"operator": "Exists", "effect": "NoSchedule", "key": "dedicated-node"}]'
    scheduler.alpha.kubernetes.io/tolerationsWhitelist: '[{"operator": "Exists", "effect": "NoSchedule", "key": "dedicated-node"}]'
```



## Network & Security
Kubernetes internal communication): 

`<KUBERNETES_SERVICE_NAME>:<APPLICATION_PORT>`

Kubernetes internal communication (pods in different namespaces): 

`<KUBERNETES_SERVICE_NAME>.<KUBERNETES_NAMESPACE>:<APPLICATION_PORT>`

Kubernetes internal communication (fully qualified): 

`<KUBERNETES_SERVICE_NAME>.<KUBERNETES_NAMESPACE>.svc.cluster.local:<APPLICATION_PORT>`

Check listening ports on the nodes: `sudo ss -tulpn`

*I don't know why but with netstat I can't see all ports that Kubernetes processes listening on. That's why I use `ss`. 

The ss command-line utility can display stats for the likes of PACKET, TCP, UDP, DCCP, RAW, and Unix domain sockets.*


### Pod & Container Hardening
#### Example: Pod Security Context
```yaml
...
  securityContext:
    runAsNonRoot: true
    seccompProfile:
      type: RuntimeDefault
```

#### Example: Container Security Context
```yaml
...
    securityContext:
      allowPrivilegeEscalation: false
      capabilities:
        drop: [ "ALL" ]
      privileged: false
      readOnlyRootFilesystem: true
      runAsNonRoot: true
```



### Service Types
- **ClusterIP**: Exposes the service **on a cluster-internal IP**. Choosing this value makes the service only reachable from within the cluster. This is the default ServiceType
- **NodePort**: Exposes the service **on each Node’s IP at a static port (the NodePort)**. A ClusterIP service, to which the NodePort service will route, is automatically created. You’ll be able to contact the NodePort service, from outside the cluster, by requesting `<NodeIP>:<NodePort>`.
- **LoadBalancer**: Exposes the service **externally using a cloud provider’s load balancer**. NodePort and ClusterIP services, to which the external load balancer will route, are automatically created.



### Network Policies
If you want to control traffic flow at the IP address or port level (OSI layer 3 or 4), then you might consider using Kubernetes [NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) for particular applications in your cluster.

The entities that a Pod can communicate with are identified through a combination of the following 3 identifiers:

- Other pods that are allowed (exception: a pod cannot block access to itself)
- Namespaces that are allowed
- IP blocks (exception: traffic to and from the node where a Pod is running is always allowed, regardless of the IP address of the Pod or the node)

There are two types of pod isolation:

- Ingress = Incoming traffic
- Egress = Outgoing traffic


#### Conditions
They are two conditions (OR, AND) for `ingress.from` and `egress.to`.

If you want to use the OR condition write `-` before the selector like the following example:

![](attachments/kubernetes-network-policies-or-condition.png)

If you want to use the AND condition then remove the "minus" like this example:

![](attachments/kubernetes-network-policies-and-condition.png)


**Example: Allow Pods from a Namespace to communicate with my NGINX Pod on Port 80** 
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: nginx-allow-ns-80
spec:
  podSelector:
    matchLabels:
      app: nginx
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - namespaceSelector:
        matchLabels:
          kubernetes.io/metadata.name: ingress-nginx-2
    ports:
    - port: 80
  egress:
  - to:
    ports:
    - protocol: TCP
      port: 80
```

-> **Guide**: [Five mistakes with Network Policies](https://cilium.io/blog/2021/02/10/network-policy-editor)


## Permissions
### Aggregated ClusterRoles
*You can _aggregate_ several ClusterRoles into one combined ClusterRole. A controller, running as part of the cluster control plane, watches for ClusterRole objects with an `aggregationRule` set. The `aggregationRule` defines a label [selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) that the controller uses to match other ClusterRole objects that should be combined into the `rules` field of this one.*

Example adding the following ClusterRole "aggregate-vpa-view" to the default ClusterRole "view":
```yaml
## Add vpa view permissions to the "view" default role
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: aggregate-vpa-view
  labels:
    rbac.authorization.k8s.io/aggregate-to-view: "true"
rules:
  - apiGroups:
      - "autoscaling.k8s.io"
    resources:
      - verticalpodautoscalers
    verbs:
      - get
      - list
      - watch
```

This only works because the default ClusterRole "view" has the following aggregationRule defined:
```yaml
aggregationRule:
  clusterRoleSelectors:  
    - matchLabels:  
        rbac.authorization.k8s.io/aggregate-to-view: "true"
```

More details: https://kubernetes.io/docs/reference/access-authn-authz/rbac/#aggregated-clusterroles


## Create a Pod with full privileges of the underlying Node (like a SSH connection to node)

- Replace the *<NODE_NAME>* with the hostname of your Kubernetes node you want to connect.
```yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-shell-<NODE_NAME>
spec:
  restartPolicy: Never
  terminationGracePeriodSeconds: 0
  nodeName: <NODE_NAME>
  hostNetwork: true
  hostPID: true
  hostIPC: true
  tolerations: 
    - operator: Exists
  containers:
    - name: shell
      image: docker.io/alpine:latest
      command: ["nsenter"]
      args: ["-t", "1", "-m", "-u", "-i", "-n", "sleep", "14000"]
      securityContext:
        privileged: true
```
- Access to container with kubectl: `kubectl exec -n kube-system --stdin --tty node-shell-<NODE_NAME> -- /bin/bash`
- *You can change the lifetime of the container by changing the last argument "14000" (lifetime in seconds)*

### DaemonSet Version
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-shell
  labels:
    app: node-shell
spec:
  selector:
    matchLabels:
      app: node-shell
  template:
    metadata:
      labels:
        app: node-shell
    spec:
      terminationGracePeriodSeconds: 0
      hostNetwork: true
      hostPID: true
      hostIPC: true
      tolerations: 
        - operator: Exists
      containers:
        - name: shell
          image: docker.io/alpine:3.13
          command: ["nsenter"]
          args: ["-t", "1", "-m", "-u", "-i", "-n", "sleep", "14000"]
          securityContext:
            privileged: true
```

*This solution is inspired by [Lens](https://github.com/lensapp/lens)*

## Kubernetes Tools
### Kubernetes local (Testing purposes)
Recommended: https://rancherdesktop.io/

### Kaniko
[Kaniko](https://github.com/GoogleContainerTools/kaniko) is a tool to build container images from a Dockerfile, inside a container or Kubernetes cluster.

Kaniko solves two problems with using the [Docker-in-Docker build](https://docs.gitlab.com/ee/ci/docker/using_docker_build.html#use-docker-in-docker) method:

- Docker-in-Docker requires [privileged mode](https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities) to function, which is a significant security concern.
- Docker-in-Docker generally incurs a performance penalty and can be quite slow.

**Example: Build Image with Kaniko running from a GitLab Pipeline**
```yaml
kaniko-build-image:
  stage: build
  image:
    name: gcr.io/kaniko-project/executor:debug
    entrypoint: [""]
  script:
    - cat <YOUR_CA_CERT_CONTENT> >> /kaniko/ssl/certs/additional-ca-cert-bundle.crt
    - mkdir -p /kaniko/.docker
    - |
      cat <<EOF > /kaniko/.docker/config.json
      {
        "auths": {
          "<REGISTRY_URL>": {
            "auth": "$(echo -n <REGISTRY_USER>:<REGISTRY_PW> | base64)"
           }
        }
      }
      EOF
    - >-
      /kaniko/executor
      --context "${CI_PROJECT_DIR}"
      --dockerfile "${CI_PROJECT_DIR}/Dockerfile"
      --destination "${<REGISTRY_URL>}/${<IMAGE>}:${TAG}"
```
-> *[GitLab Kaniko Documentation](https://docs.gitlab.com/ee/ci/docker/using_kaniko.html)*

---


## Troubleshooting
- [Kubectl: Get Containers Resource Configuration](Kubectl.md#kubectl-get-containers-resource-configuration-find-containers-without-configured-resources) / [Prometheus: Find Containers without configured Resources](../../Observability/Prometheus/index.md#find-containers-without-configured-resources)


### Prometheus: [Find Containers without configured Resources (limits)](../../Observability/Prometheus/index.md#find-containers-without-configured-resources)

### Error: unable to retrieve the complete list of server APIs: custom.metrics.k8s.io/v1beta1:
**Error / Issue:**
```
error: unable to retrieve the complete list of server APIs: custom.metrics.k8s.io/v1beta1: the server is currently unable to handle the request
```

**Cause**

*Unfortunately I am not sure.*

**Solution**

- Look which API service is not available (AVAILABLE = False): `kubectl get apiservice`
- If you don't need this API any more, delete it (example "custom.metrics.."): `kubectl delete apiservice v1beta1.custom.metrics.k8s.io ` 



### Error: MountDevice failed for volume already mounted or mount point busy
**Error / Issue**
```
MountVolume.MountDevice failed for volume "pvc-73042ba2-cf3d-4ca0-9ee1-1d719d6dc711" : rpc error: code = Internal desc = mount failed: exit status 32 Mounting command: mount Mounting arguments: -t ext4 -o defaults /dev/longhorn/pvc-73042ba2-cf3d-4ca0-9ee1-1d719d6dc711 /var/lib/kubelet/plugins/kubernetes.io/csi/pv/pvc-73042ba2-cf3d-4ca0-9ee1-1d719d6dc711/globalmount Output: mount: /var/lib/kubelet/plugins/kubernetes.io/csi/pv/pvc-73042ba2-cf3d-4ca0-9ee1-1d719d6dc711/globalmount: /dev/longhorn/pvc-73042ba2-cf3d-4ca0-9ee1-1d719d6dc711 already mounted or mount point busy.
```

**Cause**

*Root Cause is not clear but it has to do with multipath.*

**Workaround**

*This workaround solves the issue only temporary.*

- List the multipath devices:
```text
multipath -l
mpatha (360000000000000000e00000000010001) dm-4 IET,VIRTUAL-DISK
size=5.0G features='0' hwhandler='0' wp=rw
`-+- policy='service-time 0' prio=0 status=active
  `- 2:0:0:1 sda 8:0 active undef running
```
- Remove the multipath for that device:
```bash
multipath -f mpatha
```

**Solution**

The following solution prevents multipath daemon from adding additional block devices created by Longhorn.

- First check devices created by Longhorn using `lsblk` 
- Create the default configuration file `/etc/multipath.conf` if not existed
- Add the following line to blacklist section `devnode "^sd[a-z0-9]+"`
```text
blacklist {
    devnode "^sd[a-z0-9]+"
}
```
- Restart multipath service: `systemctl restart multipathd.service`
- Verify that configuration is applied: `multipath -t`

*[Source](https://github.com/longhorn/longhorn/issues/1210), thanks to @meldafrawi!*


### DiskPressure - imagefs.available
**Error / Issue**

My Kubernetes nodes are repeatedly having DiskPressure and evict some pods.

**Cause**

*In my case this was because `imagefs.available` > 15% (default Kubernetes eviction thresholds). Because I use RKE and RKE uses Docker as  container engine, the imagefs is the docker mountpoint `/var/lib/docker`. This mountpoint had less than 15% available space left and that's why the node falling in DiskPressure.*

-> *The reason of evictions can be found in the Prometheus metric `kubelet_evictions` for example `rate(kubelet_evictions[5m])` or `kube_node_status_condition{condition="DiskPressure",status!="false"}`*

**Workaround**

As a workaround you can change these default threshold of "`imagefs.available` > 15%" in the Kubelet configuration.

**Solution**

- Expand the mountpoint of imagefs (in my case `/var/lib/docker`).


### Error: Fatal glibc error: CPU does not support x86-64-v2
**Error / Issue**

Pod is CrashLoopBackOff with error message: `Fatal glibc error: CPU does not support x86-64-v2`

**Cause**

The problem is caused by the underlying CPU architecture. 

In my case the Kubernetes nodes are VM's on Proxmox (hypervisor) with CPU type `kvm64` which causes the problem.

**Workaround**

Use a different container image for your pod.

**Solution - Change CPU type**

- If all of your Proxmox nodes has the same physical CPU's: change the CPU type for each Kubernetes VM to `host`.
- If your Proxmox nodes has different physical CPU's: try to change the CPU type for each Kubernetes VM to `x86-64-v2-AES`.

*More about [Proxmox CPU types](https://pve.proxmox.com/wiki/Qemu/KVM_Virtual_Machines#CPU%20Type).*