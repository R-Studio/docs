# Kubestr

*[Kubestr](https://kubestr.io/) is a collection of tools to discover, validate and evaluate your Kubernetes storage options.*

Kubestr can assist in the following ways:

- Identify the various storage options present in a cluster.
- Validate if the storage options are configured correctly.
- Evaluate the storage using common bench-marking tools like FIO.
- View the contents of a PersistentVolumeClaim in a graphical filesystem browser.

## Commands

**Discover available storage options:** `kubestr`  
**Run an FIO test:** `kubestr fio -s <storage class>`  
**Check a CSI drivers snapshot and restore capabilities:** `kubestr csicheck -s <STORAGECLASS> -v <VOLUMESNAPSHOTCLASS>`  
**View PersistentVolumeClaim content graphical filesystem browser**: `kubestr browse pvc <PVC_NAME> -n <NAMESPACE> -v <VOLUMESNAPSHOTCLASS>`  

