# Allgemeine Befehle

## VM

*Under the registry path `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Virtual Machine\Guest\Parameters\` are very useful information's about the Hyper-V Node.*
### Get the Registry-Keys

```powershell
Get-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Virtual Machine\Guest\Parameters\"
```

### Get VM ID

```powershell
Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Virtual Machine\Guest\Parameters\" -Name "VirtualMachineId"
```

### Get Hostname of the Host
```powershell
# Run the following command inside the VM (InGuest)
(get-item "HKLM:\SOFTWARE\Microsoft\Virtual Machine\Guest\Parameters").GetValue("HostName")`
```



## VHDs / VHDXs

### Convert VHD in VHDX

```powershell
Convert-VHD -Path c:\test\testvhd.vhd -DestinationPath c:\test\testvhdx.vhdx
```

### VHDX Type (dynamic to fixed)

```powershell
Convert-VHD -Path c:\test\testvhddynmic.vhdx  -DestinationPath c:\test\testvhdfixed.vhdx -VHDType Fixed
```

## Checkpoints / Snapshots

### Checkpoint Progress-Status anzeigen

```powershell
Get-WmiObject -Namespace "root\virtualization\v2" -Query "select * from Msvm_ConcreteJob" | select Name, PercentComplete
```

## PowerShell-Remoting

### Datei über eine PowerShell Session auf eine VM kopieren (VMBus / Voraussetzung: Integrations Services)

```powershell
$PSSession = New-PSSession -VMName 'Nano-Server' -Credential (Get-Credential)
Copy-Item -ToSession $PSSession -Path C:\testfile.txt -Destination C:\
```

## Failover Cluster

### Virtual Machine Cluster Ressourcen aktualisieren

```powershell
Get-ClusterResource -Cluster <Cluster> | ? {$_.Resourcetype.name -eq 'virtual machine configuration'} | Update-ClusterVirtualMachineConfiguration
```

## Konfiguration

### Nested Virtualization aktivieren/zulassen

```powershell
Set-VMProcessor -VMName "Nano-Server" -ExposeVirtualizationExtensions $true
```

deaktivieren:

```powershell
Set-VMProcessor -VMName "Nano-Server" -ExposeVirtualizationExtensions $false
```

## Debugging

### VM für einen Memory Dump crashen (NMI-Crash)

```powershell
debug-vm <"VM to Debug"> -InjectNonMaskableInterrupt -Force
```

### VMs with bad Heartbeat

```powershell
hyper-v\get-vm -computername (Get-ClusterNode -Cluster <CLUSTER_NAME>).name | ? State -ne "Off" | Get-VMIntegrationService -Name heartbeat* | ? PrimaryStatusDescription -ne "OK"
```
