# Longhorn
*[Longhorn](https://longhorn.io/) is a lightweight, reliable and easy-to-use distributed block storage system for Kubernetes.*

## Restore PVC
- Navigate to the **Longhorn WebGUI**
- In the Volume tab, **click on the PVC** to be restored
- **Detach** the volume
- **Attach** the volume choose any node and **check Maintenance**
- In the "Snapshots and Backups" tile select your Snapshot/Backup and click **Revert**
- **Detach** the volume
- **Attach** the volume choose any node
- _Maybe you have to delete the affected Pod and let K8s recreate it_

## Restore PVC (if PVC is completely gone)
- **Downscale** StatefulSet to **0**
- **Restore** and check **Use Previous Name**
- _Wait until the restored volume is in "Detached" state_
- **Create PV/PVC** and check **Create PVC** and **Use Previous PVC**
- **Remove PVC** and **change the `storageClassName` of the PV** 
- And again **Create PV/PVC** and check **Create PVC** and **Use Previous PVC**
- **Attach** volume choose any node
- **Upscale** StatefulSet to **previous value**



## Delete Snapshots
**Delete snapshots older than 10d** using `awk` by doing a regex `^[1-9][0-9]+d` directly on the `AGE` ($8, 8th column) column and then printing the corresponding `NAME` ($2, first column):

`kubectl delete snapshots -n longhorn-system (kubectl get snapshots -A | awk 'match($8,/^[1-9][0-9]+d/) {print $2}')`

To test what's matching (`$0` means all columns): `kubectl get snapshots -A | awk 'match($8,/^[1-9][0-9]+d/) {print $0}'`



---
## Troubleshooting
### Error: Cannot find disk config file, maybe due to a mount error
**Reason:** DiskFilesystemChanged

**Solution:** 

- Disable the scheduling for the disk
- Delete the disk 
- Create a new disk with the same path



### Error: MountVolume.MountDevice failed for volume "pvc-..." : rpc error: code = Internal desc = format of disk "/dev/longhorn/pvc-..." failed: type:("ext4") target:("/var/lib/kubelet/plugins/kubernetes.io/csi/pv/pvc-.../globalmount") options:("defaults") errcode:(exit status 1) output:(mke2fs 1.43.8 (1-Jan-2018) /dev/longhorn/pvc-... is apparently in use by the system; will not make a filesystem here!)

**Reason:** This is caused by multipath creating a multipath device for any eligible device path including every Longhorn volume device not explicitly blacklisted.

**Solution:**

- Create the default configuration file `/etc/multipath.conf` if it does not exist.
- Add following to the blacklist section in `/etc/multipath.conf` to prevent the multipath service from adding additional block devices created by longhorn:
```text
blacklist {
    devnode "^sd[a-z0-9]+"
    devnode "^nvme[a-z0-9]+"
}
```
- Restart multipath service: `systemctl restart multipathd.service`
- Verify that configuration is applied: `multipath -t`

-> *[Source](https://longhorn.io/kb/troubleshooting-volume-with-multipath/)*


### Error: Mount wrong fs type, bad option, bad superblock
*In the following example I had a pod that cannot mount the persistent volume `pvc-3a6d66f1-816c-4dda-9558-862862ad7c06`.*

**Longhorn Error:** 
```
MountVolume.MountDevice failed for volume "pvc-3a6d66f1-816c-4dda-9558-862862ad7c06" : rpc error: code = Internal desc = mount failed: exit status 32 Mounting command: mount Mounting arguments: -t xfs -o defaults /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06 /var/lib/kubelet/plugins/kubernetes.io/csi/pv/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06/globalmount Output: mount: /var/lib/kubelet/plugins/kubernetes.io/csi/pv/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06/globalmount: wrong fs type, bad option, bad superblock on /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06, missing codepage or helper program, or other error.
```

**Mounting Error by executing `mount -t xfs /dev/longhorn/pvc-... <TEMPORARY_MOUNT>` :**  
```
mount: <TEMPORARY_MOUNT>: wrong fs type, bad option, bad superblock on /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06 missing codepage or helper program, or other error.
```

**Reason:** The reason is unknown but in all probability this is because the PVs filesystem is corrupt caused by a crash.

#### Workaround:
Open the shell of the instance-manager that manages the affected persistent volume and run following commands:

- First remove Longhorn instance-managers that are running with an old container image (*if exists, for example you have Longhorn 1.5.1 installed but there are some instance-manager pods with container image tag 1.5.0*).  
- Check the filesystem (*this changes nothing*): `xfs_repair -n /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06`  
- Try to manually mount the filesystem: `mount -t xfs /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06 <TEMPORARY_MOUNT>`  
	- If this works, unmount the filesystem: `umount <TEMPORARY_MOUNT>`
- Try to repair the filesystem: `xfs_repair /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06`  
- If the following error occurs:
```
ERROR: The filesystem has valuable metadata changes in a log which needs to be replayed.  Mount the filesystem to replay the log, and unmount it before re-running xfs_repair.  If you are unable to mount the filesystem, then use the -L option to destroy the log and attempt a repair. 	
```
- Repair the filesystem and destroy the log: `xfs_repair -L /dev/longhorn/pvc-3a6d66f1-816c-4dda-9558-862862ad7c06`
> **Note destroying the log may cause corruption -- please attempt to mount of the filesystem before doing this.**
- If you now can mount the filesystem, then you have solved the issue.



### Error: Structure needs cleaning
*In the following example I had a pod that cannot mount the persistent volume `pvc-a8a7d13b-b2d7-4bc0-93c4-328e6a44d149`.*
```
MountVolume.MountDevice failed for volume "pvc-a8a7d13b-b2d7-4bc0-93c4-328e6a44d149" : rpc error: code = Internal desc = mount failed: exit status 32 Mounting command: mount Mounting arguments: -t xfs -o defaults /dev/longhorn/pvc-a8a7d13b-b2d7-4bc0-93c4-328e6a44d149 /var/lib/kubelet/plugins/[kubernetes.io/csi/driver.longhorn.io/515cd695c33b000a6e87d6c837718a24afc13a1b9cfe490a5c627cf61fb63d52/globalmount](http://kubernetes.io/csi/driver.longhorn.io/515cd695c33b000a6e87d6c837718a24afc13a1b9cfe490a5c627cf61fb63d52/globalmount) Output: mount: /var/lib/kubelet/plugins/[kubernetes.io/csi/driver.longhorn.io/515cd695c33b000a6e87d6c837718a24afc13a1b9cfe490a5c627cf61fb63d52/globalmount](http://kubernetes.io/csi/driver.longhorn.io/515cd695c33b000a6e87d6c837718a24afc13a1b9cfe490a5c627cf61fb63d52/globalmount): mount(2) system call failed: Structure needs cleaning.
```

**Reason:** The reason is unknown but in all probability this is because the PVs filesystem is corrupt caused by a crash.

**Workaround:** Same [workaround](#workaround) as the error above.
