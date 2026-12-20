# Proxy

## Set WinHTTP Proxy with a bypass list

```powershell
netsh winhttp set proxy proxy-server="<your_proxy:port>" bypass-list="<*your_bypass.ch>"
```

## Proxy (GET)

**\#WinINet User:**

```powershell
Get-ItemProperty -Path "HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" | fl *Auto*, *Proxy*
```

**\#WinINet Machine:**

```powershell
Get-ItemProperty -Path "HKLM:\Software\Microsoft\Windows\CurrentVersion\Internet Settings" | fl *Auto*, *Proxy*
```

**\#WinHTTP User:**

```powershell
((Get-ItemPropertyValue -Path "HKCU:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\Connections" -Name "WinHttpSettings") | ForEach{ [char]$_ }) -join "" -replace ([char]0)
```

**\#WinHTTP Machine:**

```powershell
((Get-ItemPropertyValue -Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Internet Settings\Connections" -Name "WinHttpSettings") | ForEach{ [char]$_ }) -join "" -replace ([char]0)
```

<span style="color:red">Don't forget the Proxy settings in context of **NT Authority\System**, for example the WinINet:</span>

- Start PowerShell as System: **`.\psexec64.exe -i -s powershell.exe`**
- Type following and press Enter: **`inetcpl.cpl`**
- Change the Proxy settings: **Connections -> LAN settings**

## Proxy (Remove)

**WinHTTP:**

```powershell
netsh winhttp reset proxy
```

## Import Proxy Settings from IE

**WinHTTP:**

```powershell
netsh winhttp import proxy source=ie
```
