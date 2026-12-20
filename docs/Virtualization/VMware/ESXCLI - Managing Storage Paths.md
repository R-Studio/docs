# ESXCLI - Managing Storage Paths

*The following commands can be run directly in the shell of the ESXi host. Of course, this is also possible via an SSH connection to the ESXi host.*

## Storage

### Storage Path Policies

| Storage Path Policies | Description |
|----|----|
| **VMW_PSP_FIXED** (fixed path) | The host uses the designated preferred path, if it has been configured. Otherwise, the host selects the first working path discovered at system boot time. If you want the host to use a particular preferred path, specify it through the vSphere Client or by the command. The default policy for active-active storage devices is VMW_PSP_FIXED. **Important:** VMware does not recommend you use VMW_PSP_FIXED for devices that have the VMW_SATP_ALUA storage array type policy assigned to them. |
| **VMW_PSP_MRU** (most recently used path) | The host selects the path that it used most recently. When the path becomes unavailable, the host selects an alternative path. The host does not revert back to the original path when that path becomes available again. There is no preferred path setting with the MRU policy. MRU is the default policy for active-passive storage devices. |
| **VMW_PSP_RR** (Round-Robin) | The host uses an automatic path selection algorithm that rotates through all active paths when connecting to active-passive arrays, or through all available paths when connecting to active-active arrays. Automatic path selection implements load balancing across the physical paths available to your host. Load balancing is the process of spreading I/O requests across the paths. The goal is to optimize throughput performance such as I/O per second, megabytes per second, or response times. VMW_PSP_RR is the default for a number of arrays and can be used with both active-active and active-passive arrays to implement load balancing across paths for different LUNs. |

### Storage Commands

#### Show all connected LUNs:

```bash
esxcli storage nmp device list
```

or

```bash
esxcli storage core device list
```

#### Show all connected LUNs that have the storage path policy (VMW_PSP_RR) assigned

```bash
esxcli storage nmp device list | grep -B4 <Storage-Path-Policy> | grep ^naa.
```

#### Set all LUNs to fixed

*Change all LUNs that have a certain storage path policy assigned to a different storage path policy (example: Round-Robin to Fixed)*

```bash
for i in `esxcli storage nmp device list | grep -B4 VMW_PSP_RR | grep ^naa.`
do
esxcli storage nmp device set --device $i --psp VMW_PSP_FIXED
done
```

#### Mask out LUNs (used for RDM LUNs) (RDM = Raw Device Mapping)

```bash
esxcli storage core device setconfig -d <naa_id> --perennially-reserved=true
```

**More information:**

<http://kb.vmware.com/kb/1017760>

<https://pubs.vmware.com/vsphere-50/index.jsp?topic=%2Fcom.vmware.vcli.examples.doc_50%2Fcli_manage_storage.6.5.html>

***Similar page:** [PowerCLI - Verwaltung von Storage Pfaden](PowerCLI%20-%20Verwaltung%20von%20Storage%20Pfaden.md)*
