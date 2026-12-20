# Hyper-V_Throttle_LiveMigration_Performance
\== "Performance Option" = TCP ==

``` powershell
New-NetQosPolicy "<YourPolicyName>" -CimSession <Hostname> -AppPathNameMatchCondition vmms.exe -IPProtocolMatchCondition TCP -ThrottleRateActionBitsPerSecond 1500Mb
```

\== "Performance Option" = SMB (RDMA) ==

``` powershell
Add-WindowsFeature -Name FS-SMBBW
Set-SmbBandwidthLimit -Category LiveMigration -BytesPerSecond 750MB
```


