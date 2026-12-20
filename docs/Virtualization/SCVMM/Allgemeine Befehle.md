# Allgemeine Befehle

## VM

### Suchen

#### Alle VMs mit einem bestimmten Tag suchen

``` powershell
Get-SCVirtualMachine | ? {$_.Tag -match "<VMM-VM-Tag>"} | select Name 
```

#### Alle VMs ohne Tag suchen

``` powershell
Get-SCVirtualMachine | Select Name, Tag | ? {$_.Tag -eq "(none)"} | Sort Name 
```

#### VM mit VM-ID suchen

``` powershell
Get-SCVirtualMachine | ? {$_.VMId -match "1f5312df-fad0-4681-9165-7f2a2323a681"} | select Name 
```

#### Alle VMs mit "Dynamic" MAC-Adressen-Typ anzeigen

``` powershell
Get-SCVirtualMachine | Get-SCVirtualNetworkAdapter | select Name, MACAddressType | ? {$_.MACAddressType -eq "Dynamic"}
```

## Hyper-V Hosts

### Dynamic Optimization aller VM-Host-Gruppen anzeigen

``` powershell
Get-SCVMHostGroup | Get-SCDynamicOptimizationConfiguration | Select ConnectedHostGroup, Automatic, Aggressiveness, FrequencyMinutes 
```

## VMM Jobs

### VMM-Job per ID suchen

``` powershell
Get-SCJob -ID <Task-ID> 
```

## VMM Summierung des Used space aller CSVs

``` powershell
Get-SCStorageVolume | ? {$_.VolumeLabel -ne "System" -and $_.VolumeLabel -ne "OS"} | select VolumeLabel, @{n="Used";e={$_.Capacity - $_.FreeSpace}} -Unique | Measure-Object -Property Used -Sum 
```

## Patching

### Installierte Patches aller Hyper-V Hosts in einem Cluster anzeigen

``` powershell
Get-ClusterNode -Cluster <Cluster-Name> | foreach {Get-HotFix -ComputerName $_; write-host "--------------------"}
```

## VMM Library

### Suche ein Answer File "Unattend" in der VMM Library

``` powershell
Get-SCScript | Where-Object {$_.Directory -like "*\Unattend" -and $_.Name -match "2022"}
```
