# PowerCLI - Verwaltung von Storage Pfaden

## Storage Befehle

### Anzeigen aller RDM-LUNs auf einem ESXi-Host

```powershell
Get-VM -Server esxi01.example.com | Get-HardDisk -DiskType "RawPhysical", "RawVirtual" | select Parent,Name,Disktype,ScsiCanonicalName
```

### Anzeigen aller RDMs in einem VMware ESXi-Cluster (mit PowerCLI direkt auf den vCenter-Server verbinden)

```powershell
Get-VM -Location "<Cluster-Name>" | Get-HardDisk -DiskType "RawPhysical", "RawVirtual" | select Parent,Name,Disktype,ScsiCanonicalName
```

### RDM-LUN ausmaskieren

```powershell
$esxcli = Get-EsxCli
$esxcli.storage.core.device.setconfig($false, "<naa_id>", $true)
```

### RDM-LUN an gewünschten Storage-Pfad fixieren

```powershell
Set-ScsiLun -MultipathPolicy Fixed -ScsiLun <ScsiLun> -PreferredPath "<preferred path (fc...)>"
```

***Ähnliche Seite:** [ESXCLI - Managing Storage Paths](ESXCLI%20-%20Managing%20Storage%20Paths.md)*
