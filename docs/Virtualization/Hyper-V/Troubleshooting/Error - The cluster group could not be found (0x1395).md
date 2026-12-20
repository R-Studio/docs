# Error - The cluster group could not be found (0x1395)

![VMM error 12711: VMM cannot complete the WMI operation, the cluster group could not be found (0x1395)](attachments/error-the-cluster-group-could-not-be-found-0x1395-vmm-error-12711.png)

## Error Message

- **Error (12711):** VMM cannot complete the WMI operation on the server (xxx) because of an error: \[MSCluster_ResourceGroup.Name="21cd6d14-2aef-4472-bf76-624ba257bd63"\] The cluster group could not be found. The cluster group could not be found (0x1395)
- **Eventid 21066:** Failed to verify collection registry for virtual machine 'VM name': The system cannot find the file specified. (0x80070002). (Virtual Machine ID xxxx).

-> The error message appears as soon as you want to migrate a VM. This migration then fails with the error message mentioned above.

## Cause

*For the cluster resource "Virtual Machine Cluster WMI", the parameter "ConfigStoreRootPath" is wrong or points to an invalid path.*

The path can be checked with the following command:

```powershell
Get-Cluster -Name <ClusterName> | Get-ClusterResource "Virtual Machine Cluster WMI" | Get-ClusterParameter ConfigStoreRootPath
```

If the displayed path does not exist, the following solution must be applied.

## Solution

```powershell
$path = <"Pfad einer CSV-LUN">
Get-Cluster -Name <ClusterName> | Get-ClusterResource "Virtual Machine Cluster WMI" | Set-ClusterParameter -Name ConfigStoreRootPath -Value $path
```

**The path must exist!** If this is not the case, simply create the folders.

If this path cannot be changed, the bug has not yet been fixed by Microsoft and the workaround must be applied.

### Workaround

- Stop the cluster service on ALL node
- From one node, open up the registry key
- Click on HKEY_LOCAL_MACHINE and then click on file, then select load hive
- Browse to c:\windows\cluster, and select CLUSDB
- Click ok, and then name it DB
- Expand DB, then expand Resources
- Select the GUID of Virtual Machine WMI
- Click on parameters, on (configStoreRootPath) you will find the value
- Double click on it, and delete it
- Start the cluster service
- Then start the cluster service from all nodes, node by node

More information:

- <https://blog.workinghardinit.work/tag/configstorerootpath/>
- <https://social.technet.microsoft.com/Forums/windowsserver/en-US/3453b83e-c719-4bdf-a3cb-cc32c5316dfe/change-configstorerootpath-value?forum=winserverhyperv>
- <https://www.veeam.com/kb2194>
