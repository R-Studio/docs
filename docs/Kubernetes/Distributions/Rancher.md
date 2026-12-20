# Rancher

## Change Kubeconfig Token TTL

Change the kubeconfig token TTL to unlimited ([more in the official docs](https://ranchermanager.docs.rancher.com/api/api-tokens#kubeconfig-default-token-ttl-minutes)):
```bash
kubectl patch settings.management.cattle.io kubeconfig-default-token-ttl-minutes --type='json' -p='[{"op":"replace", "path":"/value", "value":"0"}]'

kubectl patch settings.management.cattle.io auth-token-max-ttl-minutes --type='json' -p='[{"op":"replace", "path":"/value", "value":"0"}]'
```


## Networking
### Use Rancher to Access a Service that have no Ingress
`https://<YOUR_DOMAIN>/k8s/clusters/<YOUR_CLUSTER_ID>/api/v1/namespaces/<NAMESPACE_OF_THE_SERVICE>/services/http:<SERVICE_NAME>:<SERVICE_PORT>/proxy`

-> *Maybe this doesn't work if your service uses a login.*


## Troubleshooting
### Re-Register Kubernetes Node in Rancher
- Switch to root and run (https://rancher.com/docs/rancher/v2.5/en/cluster-admin/cleaning-cluster-nodes/#docker-containers-images-and-volumes)
```bash
docker rm -f $(docker ps -qa)
docker rmi -f $(docker images -q)
docker volume rm $(docker volume ls -q)

for mount in $(mount | grep tmpfs | grep '/var/lib/kubelet' | awk '{ print $3 }') /var/lib/kubelet /var/lib/rancher; do umount $mount; done

rm -rf /etc/ceph \
       /etc/cni \
       /etc/kubernetes \
       /opt/cni \
       /opt/rke \
       /run/secrets/kubernetes.io \
       /run/calico \
       /run/flannel \
       /var/lib/calico \
       /var/lib/etcd \
       /var/lib/cni \
       /var/lib/kubelet \
       /var/lib/rancher/rke/log \
       /var/log/containers \
       /var/log/kube-audit \
       /var/log/pods \
       /var/run/calico

sudo reboot
```


### `crictl`: command not found

**Error:** `crictl: command not found`  
**Cause:** RKE binaries are not in the environment variable `PATH`   
**Workaround/Solution:** Add the following temporary variables:  
```bash
export CRI_CONFIG_FILE=/var/lib/rancher/rke2/agent/etc/crictl.yaml
export CONTAINERD_ADDRESS=unix:///run/k3s/containerd/containerd.sock
export PATH=$PATH:/var/lib/rancher/rke2/bin
```


### Service rke2-server.service does not start

**Error**
```console
rke2-server.service: Scheduled restart job, restart counter is at 9.
Stopped Rancher Kubernetes Engine v2 (server).
Starting Rancher Kubernetes Engine v2 (server)...
time="2026-09-09T08:47:48+02:00" level=info msg="Applying Pod Security Admission Configuration"
time="2026-09-09T08:47:48+02:00" level=info msg="Starting rke2 v1.35.7+rke2rl (382a8b3la8fd78e376ab6fO2c4bbeec5592aada2)"
time="2026-09-09T08:47:48+02:00" levelsinfo msg="Managed etcd cluster bootstrap already complete and initialized"
time="2026-09-09T08:47:48+02:00" level-info msg="Reconciling bootstrap data between datastore and disk"
time="2026-09-09T08:47:48+02:00" level-info msg="Opening etcd client connection with endpoints [https://127.0.0.1:2379]"
("level":"warn","ts" : "2026-09-09T08:47:58.775061+0200","logger":"k3s.remotestore","caller":"v36v3.6.14-k3s1/retry_interceptor.go:68","msg":"retrying of unary invoker failed","target":"etcd-endpoints://0xcQ00B5ed20/12:
-0.0.1:2379","peer":"Peer(Addr: '127.0.0.1:2379', LocalAddr: '127.0.0.1:39702', AuthInfo: 't1s')"„"method":"/etcdserverpb.KV/Range"„"attempt":0,"error":"rpc error: code = DeadlineExceeded desc = context deadline exc
ded")
time="2026-09-09T08:47:58+02:00" level-fatal msg="Error: preparing server: failed to bootstrap cluster data: failed to reconcile with local datastore: context deadline exceeded"
rke2-server.service: Main process exited, codesexited, status=1/FAILURE
rke2-server.service: Failed with result 'exit-code'.
rke2-server.service: Unit process 5037 (containerd-shim) remains running after unit stopped.
Failed to start Rancher Kubernetes Engine v2 (server).
```

**Cause:** Because rke2-server crashed mid-startup, it left behind orphaned containerd shims. You need to wipe the slate clean before trying to start it again.

**Solution**

- Clean up orphaned RKE2 processes by running: `sudo /usr/local/bin/rke2-killall.sh`


### Rancher managed RKE2 cluster stuck in "Waiting for probes: kube-controller-manager, kube-scheduler"

**Error (stuck in reconciling):** `Waiting for probes: kube-controller-manager, kube-scheduler`  

**Cause:** The reason for this are expired certificates. Unfortunately there is a [bug in Rancher](https://github.com/rancher/rancher/issues/41125) that cannot overwrite existing certificates.  

**Workaround:** There is no official solution right now, but here is the manual fix that worked for me, you may launch these commands on every nodes that is stuck in `Waiting for probes: kube-controller-manager, kube-scheduler` state (aka: controlplane nodes):  

- Force certificate rotation by running:
    ```bash
    echo "Rotating kube-controller-manager certificate"
    rm -f /var/lib/rancher/rke2/server/tls/kube-controller-manager/kube-controller-manager.{crt,key}
    crictl rm -f $(crictl ps -q --name kube-controller-manager)
  
    echo "Rotating kube-scheduler certificate"
    rm -f /var/lib/rancher/rke2/server/tls/kube-scheduler/kube-scheduler.{crt,key}
    crictl rm -f $(crictl ps -q --name kube-scheduler)
    ```
- Check whether new containers have been created: `crictl ps`
- Check probes:
    ```bash
    (
    curl --cacert /var/lib/rancher/rke2/server/tls/kube-controller-manager/kube-controller-manager.crt \
      https://127.0.0.1:10257/healthz >/dev/null 2>&1 \
      && echo "[OK] Kube-Controller probe" \
      || echo "[FAIL] Kube-Controller probe";
  
    curl --cacert /var/lib/rancher/rke2/server/tls/kube-scheduler/kube-scheduler.crt \
      https://127.0.0.1:10259/healthz >/dev/null 2>&1  \
      && echo "[OK] Scheduler probe" \
      || echo "[FAIL] Scheduler probe";
    )
    ```


### Error (Active Directory): Unable to fetch principal info

**Error (in Active Directory Auth Provider):** `Unable to fetch principal info`

**Cause:** If you want to add an Active Directory user in the Rancher UI that have German Umlauts in their names, you get the mentioned error and the user cannot log in or does not get correct permissions.

This is a known bug:

- https://github.com/rancher/rancher/issues/39080
- https://github.com/rancher/rancher/issues/49772
- https://github.com/rancher/rancher/issues/52528

**Workaround 1 - change the User in Active Directory:** 

- The easiest and best way is to replace the German Umlauts in the name of the user in Active Directory and add it again.

**Workaround 2 - edit the User in Rancher:**

- Start the kubectl-shell in the local Rancher cluster from the Rancher UI.
- Search the affected user using the display name and copy the ID of the user: `kubectl get users -o jsonpath='{range .items[?(@.displayName=="<NAME_OF_THE_USER>")]}{.metadata.name}{"\n"}{end}'`
- Edit the user and replace all German Umlauts with the "normal" character (for example, ä=a, ö=o, ü=u,...): `kubectl edit users <COPIED_USER_ID_>`

> The last workaround, works because Rancher uses [ldapsearch](https://superuser.com/a/636273) to find the users in Active Directory.