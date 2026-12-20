# Error - The Virtual Machine service stopped while this job was running

![VMM Error 1700: The Virtual Machine Manager service stopped while this job was running](attachments/error-the-virtual-machine-service-stopped-while-this-job-was-running-vmm-error-1700.png)

*This error can occurs for example with a Storage Migration.*

## Error

**Error (1700): The Virtual Machine Manager service on the XXX server stopped while this job was running. This may have been caused by a system restart.**

## Cause

This may have been caused by a system restart of the VMM-Server or the VMM-Cluster is not available.

## Solution

<span style="color:red">**Do not use the function "Retry" because the Job "Storage Migration" is still running on the Hyper-V Nodes! -> The vmm-server doesn't know about this.**</span>

*Now it can happen that the job is already finished on Hyper-V level. This means that the data is only on the destination.* *When you run "Retry" in VMM, VMM first cleans up the destination and then wants to copy the data from the source again.* *However, these have already been deleted by the completed storage migration job at Hyper-V level. This can lead to data loss of the whole VM.*

- **Wait for completion** of the "Storage Migration"
- Go to the VM and select **Repair** in the context-menu.
- Use the repair-method **Ignore**
- Check the VM status and configuration
- Run the Job again
