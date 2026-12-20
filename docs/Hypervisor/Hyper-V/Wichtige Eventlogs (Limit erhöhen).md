# Wichtige Eventlogs (Limit erhöhen)

## Limit der wichtigsten Eventlogs aller Hyper-V Nodes im VMM erhöhen

``` powershell
$HyperVNodes = (Get-SCVMHost).ComputerName | Sort

foreach ($HyperVNode in $HyperVNodes) {
    Invoke-Command -ComputerName $HyperVNode -ScriptBlock { #Ändert das Limit auf 100MB pro Eventlog Provider
        wevtutil sl /ms:104857600 /e:true Microsoft-Windows-Hyper-V-Config-Admin
        wevtutil sl /ms:104857600 /e:true Microsoft-Windows-Hyper-V-Hypervisor-Admin
        wevtutil sl /ms:104857600 /e:true Microsoft-Windows-Hyper-V-High-Availability-Admin
        wevtutil sl /ms:104857600 /e:true Microsoft-Windows-Hyper-V-VMMS-Admin
        wevtutil sl /ms:104857600 /e:true Microsoft-Windows-Hyper-V-Worker-Admin
    }
    Write-Host "INFO: Das Eventlog-Limit wurde für folgenden Hyper-V Node gesetzt: $HyperVNode" -ForegroundColor Green
}
```


