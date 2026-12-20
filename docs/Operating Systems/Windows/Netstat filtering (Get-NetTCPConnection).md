# Netstat filtering (Get-NetTCPConnection)

## Port-Filter (example Port 443)

```powershell
netstat -ano | findstr :443
```

or

```powershell
Get-NetTCPConnection -RemotePort 9998
```

## IP-Filter (example IP 192.168.1.100)

```powershell
netstat -ano | findstr 192.168.1.100:
```

## IP- & Port-Filter (example IP = 192.168.1.100, Port = 443) and only established connections

```powershell
netstat -ano | findstr 192.168.1.100:443 | findstr ESTABLISHED
```

## Port-Filter in a loop (example Port 443)

```powershell
while($true){netstat -ano | findstr :443}
```

## Count with Port & Connection-State Filter

```powershell
netstat -an|find /i "9998"|find /i "ESTABLISHED" /c
```

or

```powershell
((Get-NetTCPConnection -RemotePort 9998 -State Established).State).count
```

**More Information about netstat:** <https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/netstat>
