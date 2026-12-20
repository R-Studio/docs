# Availability Sets

## Get all Availability Sets

``` powershell
Get-SCAvailabilitySetName
```

## Get all VMs with Availability Sets configured

``` powershell
Get-SCVirtualMachine | ? {$_.AvailabilitySetNames -ne $null} | Sort Name | select Name, VMHost, AvailabilitySetNames 
```

## Remove all Availability Sets of a VM

``` powershell
$AvailabilitySetNames= @()
Get-SCVirtualMachine <VM-Name> | Set-SCVirtualMachine -AvailabilitySetNames $AvailabilitySetNames
```

## Preferred Owner Nodes

### Remove all Preferred Node Owner of a VM

``` powershell
$ClusterPreferredOwner = @()
Get-SCVirtualMachine <VM-Name>  | Set-SCVirtualMachine -ClusterPreferredOwner $ClusterPreferredOwner
```
