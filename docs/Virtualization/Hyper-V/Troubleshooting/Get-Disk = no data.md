# Get-Disk = no data
## Problem

No response from the following PowerShell Commands:

- Get-Disk
- Get-Volume

## Solution

Restart the Service *smphost*:

```powershell
Get-Service smphost | Restart-Service
```


