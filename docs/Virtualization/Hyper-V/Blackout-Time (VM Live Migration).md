# Blackout-Time (VM Live Migration)

![Timeline of a live migration: migration setup, memory transfer and state transfer (blackout) between source and target computer](attachments/blackout-time-vm-live-migration-timeline.png)

## Description

### Live Migration

The following points are the chronological sequence of a live migration:

- Establish connection between source and target computer
- Transfer VM configuration and device information
- Transfer VM memory
- Suspend source VM and transfer state
- Resume target VM

*The goal is to not get a TCP/IP timeout.*

### Blackout-Time

The blackout time is the time between the Hyper-V host stopping the source VM, transferring the state and "starting" the target VM. (See the image above.) The blackout time of a VM occurs during a live migration and is visible in the event log of the Hyper-V node under the provider *Microsoft-Windows-Hyper-V-VMMS-Admin*. *"Blackout time" and "stun time" mean the same thing.*

## Query the Blackout-Time with a PowerShell Script (V5)

**-> This function/script is moved to [GitHub](https://github.com/R-Studio/PSTools)!**

```powershell
Function Get-LiveMigrationBlackoutTime {
    [CmdletBinding()]

    param(
        [Parameter(Position=0,mandatory=$true)][string] $Cluster,
        [Parameter(Position=1,mandatory=$true)][int] $EventlogAge,
        [ValidateSet("VMName", "BlackoutTime","TimeCreated")]
        [String]$Sortby = "BlackoutTime"
    )

    process{
        $ErrorActionPreference = "SilentlyContinue"

        $eventsnormal = (Get-ClusterNode -Cluster $Cluster).Name | foreach {Get-WinEvent -ComputerName $_ -FilterHashtable @{LogName = 'Microsoft-Windows-Hyper-V-VMMS-Admin'; ID = 20415,20417; StartTime = ((Get-Date).AddDays($EventlogAge))}} #| select TimeCreated, Id, Message, MachineName
        $HyperVNode = $events.MachineName

        $obj = foreach ($event in $eventsnormal) {
            If ($event.id -eq 20417) {
                $Level = "Critical"
            } Else {
                $Level = "Normal"
            }

            $EventVM = $event.properties.value[0]
            $EventVMID = $event.properties.value[1]
            $EventBlackoutTime = $event.properties.value[2]
            $HyperVNode = $event.MachineName
            $TimeCreated = $event.TimeCreated

            [PSCustomObject]@{
                VMName = $EventVM
                BlackoutTime = $EventBlackoutTime
                VMID = $EventVMID
                HyperVNode = $HyperVNode
                TimeCreated = $TimeCreated
                Level = $Level
            }
        }
        $obj | Sort-Object -Descending $Sortby
    }
}
```
