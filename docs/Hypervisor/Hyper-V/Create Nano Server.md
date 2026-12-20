# Create Nano Server

## Prerequisites

1. Mount the Windows Server ISO
2. Copy the folder *NanoServer* from the ISO to another path

## Basic Commands

``` powershell
# Change Working Directory
cd D:\NanoServer

# Import Module
Import-Module .\NanoServerImageGenerator.psm1

# Create Nano Server Image VHDX
New-NanoServerImage -MediaPath <Laufwerksbuchstabe der ISO> -BasePath .\Base -TargetPath .\Images\NanoVMTemplate.vhdx -MaxSize 20GB -DeploymentType Guest -Edition Datacenter -ComputerName <"Servername">
```

## Create Nano Server with static IP

``` powershell
# Create Nano Server with IP address
New-NanoServerImage -MediaPath <Laufwerksbuchstabe der ISO> -BasePath .\Base -TargetPath .\Images\NanoVMSetupUI.vhdx -MaxSize 20GB -DeploymentType Guest -Edition Datacenter -ComputerName <"Servername"> -Ipv4Address "172.21.22.101" -Ipv4SubnetMask "255.255.255.0" -Ipv4Gateway "172.21.22.1" -Ipv4Dns "8.8.8.8"
```

## Nano Server mit Packages und Variablen erstellen

``` powershell
# Nano Server Packages for Image
$NanoPackages = "Microsoft-NanoServer-Compute-Package",
"Microsoft-NanoServer-DCB-Package",
"Microsoft-NanoServer-DSC-Package",
"Microsoft-NanoServer-FailoverCluster-Package",
"Microsoft-NanoServer-OEM-Drivers-Package",
"Microsoft-NanoServer-Storage-Package"

# $ServicingPackagePath = ".\Updates\Windows10.0-KB3176936-x64.cab", ".\Updates\Windows10.0-KB3176936-x64.cab"

$UnattanedXML = ".\XMLs\unattend.xml"
$MaxSize = 20GB
$Edition = "Datacenter"
$VHDXName = ".\Images\NanoHost01.vhdx"
$DeploymentType = "Host"
$DriverPath = ".\Drivers"
$MediaPath = ".\Files"
$BasePath = ".\Base"
$ComputerName = <"Servername">
$DomainName = <"Domain-Name">

#IP Configuration if not DHCP
#$Ipv4Address = "172.21.22.101"
#$Ipv4SubnetMask = "255.255.255.0"
#$Ipv4Gateway = "172.21.22.1"
#$Ipv4Dns = "8.8.8.8"
# Nano Image
New-NanoServerImage -MediaPath $MediaPath -BasePath $BasePath -TargetPath $VHDXName -DriversPath $DriverPath -DeploymentType $DeploymentType -Edition $Edition -Packages $NanoPackages -MaxSize $MaxSize -ServicingPackagePath $ServicingPackagePath -UnattendPath $UnattanedXML -ComputerName $ComputerName -DomainName $DomainName
```

## More Commands

``` powershell
# Boot from VHDX
Mount-VHD C:\VHDX\NanoHost01.vhdx -Passthru | get-disk | Get-Partition | where Size -GE 3GB | Set-Partition -NewDriveLetter V

# Set Boot Partition
cd v:\windows\system32
bcdboot v:\windows

# Unmounted
Get-VHD C:\VHDX\NanoHost01.vhdx | Dismount-VHD
```


