# RKE2

## etcd
### Check etcd Performance
```powershell
$etcdPods = kubectl -n kube-system get pod -l component=etcd --no-headers -o custom-columns=NAME:.metadata.name

foreach ($etcdPod in $etcdPods) {
    kubectl -n kube-system exec $etcdPod -- etcdctl check perf `
        --cert /var/lib/rancher/rke2/server/tls/etcd/server-client.crt `
        --key /var/lib/rancher/rke2/server/tls/etcd/server-client.key `
        --cacert /var/lib/rancher/rke2/server/tls/etcd/server-ca.crt `
}
```

### Fix Alert EtcdDatabaseHighFragmentationRatio `etcdctl defrag`
```powershell
$etcdPods = kubectl -n kube-system get pod -l component=etcd --no-headers -o custom-columns=NAME:.metadata.name

foreach ($etcdPod in $etcdPods) {
    kubectl -n kube-system exec $etcdPod -- etcdctl defrag --cluster `
        --cert /var/lib/rancher/rke2/server/tls/etcd/server-client.crt `
        --key /var/lib/rancher/rke2/server/tls/etcd/server-client.key `
        --cacert /var/lib/rancher/rke2/server/tls/etcd/server-ca.crt `
}
```

*Source: https://gist.github.com/superseb/3b78f47989e0dbc1295486c186e944bf*



---
## Troubleshooting
### NodeFilesystemSpaceFillingUp - /var/lib/rancher
**Problem:** The file system `var/lib/rancher` is filling up.

**Cause:*** Images and temporary files are located in `/var/lib/rancher` and can fill up the space.

**Solution:** Remove these files by running following command on the worker node (as root): `/var/lib/rancher/rke2/bin/crictl --runtime-endpoint unix:///run/k3s/containerd/containerd.sock rmi --prune`