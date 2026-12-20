# Custom Discovery PowerShell-Script

## Example Monitor Windows Storage Mountpoints

### PowerShell-Script on the target System

Write a PowerShell-Script "Get-CSVsForDiscovery.ps1" with the following content and save this in "C:\Program Files\Zabbix Agent":

``` powershell
$json = (Get-ChildItem "C:\ClusterStorage\" | Select @{Name='{#CSVNAME}';Expression={$_.Name}} | ConvertTo-Json)
$final = ('{"data":'+$json+'}')
$final
```

*The PowerShell-Script searches items in the Location "C:\ClusterStorage\\". If the location of your mountpoints in another location, then you have to change this.* *For each mountpoint it creates a Key-Value pair and converts this in JSON. After that it added some characters to make it zabbix compatible*

### Zabbix Agent Configuration (zabbix_agentd.conf)

Add the following line:

```ini
UserParameter=custom.discovery.csvnames,powershell -File "C:\Program Files\Zabbix Agent\Get-CSVsForDiscovery.ps1"
```

### Zabbix Discovery

Create a new Zabbix Discovery:

![Zabbix discovery rule "CSV Discovery" with key custom.discovery.csvnames](attachments/custom-discovery-powershell-script-discovery-rule.png)

With filter rules that matches your Naming:

![Discovery rule filters matching {#CSVNAME} against regular expressions](attachments/custom-discovery-powershell-script-discovery-filters.png)

### Zabbix Items Prototypes

Create new Zabbiy Item Prototypes:

![Item prototype "Used space on CSV Volume {#CSVNAME}" with key vfs.fs.size](attachments/custom-discovery-powershell-script-item-prototype.png)

### Zabbix Triggers Prototypes

Create new Zabbix Trigger Prototypes:

![Trigger prototype "More than 80% on CSV Volume {#CSVNAME}"](attachments/custom-discovery-powershell-script-trigger-prototype.png)

**After all this steps, restart the Zabbix Agent on your target system.**

-> Done, have fun! :)
