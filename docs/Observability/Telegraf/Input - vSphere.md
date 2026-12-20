# Input - vSphere

## Troubleshooting

### Error 'vpxd.stats.maxQueryMetrics'

**Error: \[inputs.vsphere\] Error in plugin: while collecting datastore: ServerFaultCode: This operation is restricted by the administrator - 'vpxd.stats.maxQueryMetrics'. Contact your system administrator.**

**Solution:**

- Add or change the vSphere vCenter Advanced setting **vpxd.stats.maxQueryMetrics** to **-1** (this disables the limit)

![vCenter advanced settings with vpxd.stats.maxQueryMetrics set to -1](attachments/input-vsphere-vmware-advanced-setting-max-query.png)

More information's: <https://kb.vmware.com/s/article/2107096>
