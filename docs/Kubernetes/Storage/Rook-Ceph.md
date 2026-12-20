# Rook-Ceph

## Basic Commands

**List pools:** `ceph df` or `rados df`  
**List Ceph crashes:** `ceph crash ls`

**Get Ceph crash info:** `ceph crash info <ID>`

**Archive Ceph crashes:** `ceph crash archive <ID>` or `ceph crash archive-all`

**List RBD images:** `rbd ls <POOL_NAME>`  
**Get Ceph Image Name, Pool from PV:** `kubectl get pv <PV_NAME> -o custom-columns=PVC:.metadata.name,Ceph-ImageName:.spec.csi.volumeAttributes.imageName,Ceph-Pool:.spec.csi.volumeAttributes.pool,Ceph-ClusterId:.spec.csi.volumeAttributes.clusterID`

**Delete Object Bucket:** `radosgw-admin bucket rm --bucket="<BUCKET_NAME>" --purge-objects`

---

## Troubleshooting
### Cannot Map RBD in Pod "rook-ceph-tools"

**Error**
```
rbd: failed to add secret 'client.admin' to kernel 
In some cases useful info is found in syslog - try "dmesg | tail". 
rbd: map failed: (1) Operation not permitted
```

**Workaround**

- Start container shell of a `csi-rbdplugin-*` pod.
- Start container shell of the `rook-ceph-tools` pod.
- Copy the file content `/etc/ceph/keyring` from pod `rook-ceph-tools` to `/etc/ceph/keyring` in pod `csi-rbdplugin-*`.
- Map RBD: `rbd map <CEPH_BLACKPOOL_NAME>/<CSI_IMAGE_NAME> -m rook-ceph-mon-a.rook-ceph.svc.cluster.local`.
- Run your commands to repair a volume, for example: 
    - Check and repair filesystem: `fsck -cvf /dev/rbd2`
    - Unmap RBD: `rbd unmap /dev/rbd2`


### Full OSDs cause that PV can not be deleted

**Workaround to reduce storage utilization**

- Check the OSD full_ratio (default should be 0.95): `ceph osd dump | grep full_ratio`
- Temporarily increase it to 0.97: `ceph osd set-full-ratio 0.97`
- Watch the cluster state: `ceph -w`
- When the cluster is healthy again, delete volume(s) as required to reduce storage utilization
- Revert the full_ratio: `ceph osd set-full-ratio 0.95`


### Failed to remove subvolume csi-vol... has snapshots

**Error**
```
Failed to remove subvolume csi-vol-11f1463e-8c92-4fb3-acf1-47e0f3b20c63: subvolume 'csi-vol-11f1463e-8c92-4fb3-acf1-47e0f3b20c63' has snapshots
```

**Workaround - delete Subvolume Snapshot**
```bash
# List Volume Names
ceph fs ls

# List Subvolume Group Names
ceph fs subvolumegroup ls <VOLUME_NAME>

# List Subvolume Names
ceph fs subvolume ls <VOLUME_NAME> <SUBVOLUME_GROUP_NAME>

# List Subvolume Snapshot Names
ceph fs subvolume snapshot ls <VOLUME_NAME> <SUBVOLUME_NAME> --group_name <SUBVOLUME_GROUP_NAME>

# Delete Subvolume Snapshot
ceph fs subvolume snapshot rm <VOLUME_NAME> <SUBVOLUME_NAME> <SUBVOLUME_SNAPSHOT_NAME> --group_name <SUBVOLUME_GROUP_NAME>
```

---

## Storage Performance Test

```yaml
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: px-fio-pvc
  namespace: portworx
spec:
  storageClassName: px-fa-direct-access
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: fio-benchmark
  namespace: portworx
spec:
  restartPolicy: Never
  volumes:
    - name: data-vol
      persistentVolumeClaim:
        claimName: px-fio-pvc
  containers:
    - name: fio
      image: openebs/alpine-fio:latest
      command: ["/bin/sh", "-c"]
      args: 
        - |         
          echo "======================================================" &&
          echo "1. Testing IOPS and Latency (4K Random 70R/30W)..." &&
          echo "======================================================" &&
          fio --name=latency-iops --filename=/data/test.file --size=5G \
              --direct=1 --rw=randrw --rwmixread=70 --bs=4k \
              --ioengine=libaio --iodepth=64 --numjobs=1 \
              --time_based --runtime=60 --group_reporting &&
          
          echo "======================================================" &&
          echo "2. Testing Read Bandwidth (1M Sequential Read)..." &&
          echo "======================================================" &&
          fio --name=read-bw --filename=/data/test.file --size=5G \
              --direct=1 --rw=read --bs=1m \
              --ioengine=libaio --iodepth=32 --numjobs=1 \
              --time_based --runtime=60 --group_reporting &&

          echo "======================================================" &&
          echo "3. Testing Write Bandwidth (1M Sequential Write)..." &&
          echo "======================================================" &&
          fio --name=write-bw --filename=/data/test.file --size=5G \
              --direct=1 --rw=write --bs=1m \
              --ioengine=libaio --iodepth=32 --numjobs=1 \
              --time_based --runtime=60 --group_reporting &&
          
          echo "======================================================" &&
          echo "Tests complete! Sleeping so you can read the logs..." &&
          sleep 86400
      volumeMounts:
        - name: data-vol
          mountPath: /data
```