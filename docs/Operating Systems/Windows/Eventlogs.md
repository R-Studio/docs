# Eventlogs

## Standard EventLogs (Windows Logs)

### Letze 10 Application EventLogs anzeigen

```powershell
Get-EventLog -Newest 10 -LogName "Application"
```

## Spezielle EventLogs (Application and Services Logs)

### Beispiel *Microsoft-Windows-Hyper-V-VMMS* EventLogs

```powershell
Get-WinEvent -ComputerName <Hostname> -ProviderName 'Microsoft-Windows-Hyper-V-VMMS' -MaxEvents 10 | ft -Property TimeCreated, MachineName, Id, LevelDisplayName, Message
```

## Eventlogs mit WMI abfragen

```powershell
Get-WmiObject Win32_NTLogEvent -Filter "LogFile='System' AND EventCode=7036" -ComputerName <Hostname>
```

## Beispiele / Tipps

### Eventlogs auf bestimmte EventIDs durchsuchen

```powershell
Get-EventLog -LogName System -ComputerName <Hostname> -InstanceId <EventID>
```

oder

```powershell
Get-EventLog -LogName System -ComputerName <Hostname> | ? {$_.EventID -eq <EventID>}
```

#### Beispiel *Microsoft-Windows-Hyper-V-VMMS* EventLogs der letzten zwei Tage

```powershell
Get-WinEvent -ComputerName <Hostname> -ProviderName 'Microsoft-Windows-Hyper-V-VMMS' | ? {$_.LevelDisplayName -eq "Error"} | ? {$_.TimeCreated -ge ((get-date).AddDays(-2))}
```

#### Eventlog mittels HashTable filtern (performanter) der letzten drei Tage

```powershell
Get-WinEvent -ComputerName <Hostname> -FilterHashtable @{LogName = "Microsoft-Windows-Hyper-V-VMMS-Admin"; ID = 16000; StartTime = ((Get-Date).AddDays(-3)); EndTime = (Get-Date)}
```

#### Eventlog-Eintrag erstellen (Dummy)

```powershell
Write-EventLog –LogName System –Source “Microsoft-Windows-FailoverClustering” –EntryType Information –EventID 5121 -message "Manual"
```

#### Eventlog-Limit mit wevtutil erhöhen (Microsoft-Windows-Hyper-V-VMMS-Admin auf 100MB erhöhen)

```powershell
wevtutil sl /ms:104857600 /e:true Microsoft-Windows-Hyper-V-VMMS-Admin
```

#### Alle Eventlogs (inklusiv "Applications and Services Logs")

```powershell
(Get-WinEvent -ListLog *).LogName | foreach {Get-WinEvent -LogName $_}
```

#### Eventlog Provider Tasks "Informationen/Beschreibung"

```powershell
(Get-WinEvent -ListProvider <Eventlogprovider-Name>).Tasks
```

#### Hyper-V nach LiveMigrationen einer bestimmten VM durchsuchen

```powershell
Get-WinEvent -FilterHashtable @{LogName="Microsoft-Windows-FailoverClustering/Operational";ID=1641} -ComputerName <Hyper-V-Hostname> | ? {$_.Message -match "<VM-Name>"}
```

#### Eventlog mittels XPath filtern (Filter: System, EventID 1 in den letzten 24h (in ms))

```powershell
Get-WinEvent -LogName System -FilterXPath "*[System[EventID=1 and TimeCreated[timediff(@SystemTime) <= 86400000]]]"
```

- [More Information](https://blogs.technet.microsoft.com/heyscriptingguy/2014/06/06/understanding-xml-and-xpath/)

See also: [Wichtige Eventlogs (Limit erhöhen)](../../Virtualization/Hyper-V/Wichtige%20Eventlogs%20(Limit%20erh%C3%B6hen).md)
