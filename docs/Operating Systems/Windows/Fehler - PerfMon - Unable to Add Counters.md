# Fehler - PerfMon - Unable to Add Counters

Beim Öffnen des PerfMon (Performance Monitor) erscheint folgende Fehlermeldung. Der Fehler behebt zudem das Problem bei allen Zabbix Items eines Servers mit dem Key *perf_count* die den Status *Not supported* haben.

## Fehler

```text
Unable to add these counters:

\Memory\Available MBytes
\Memory\% Committed Bytes In Use
\Memory\Cache Faults/sec
\Memory\Cache Faults/sec
\PhysicalDisk(*)\%Idle Time
\PhysicalDisk(*)\Avg. Disk Queue Length
\Network Interface(*)\Bytes Total/sec
```

## Lösung

- CMD als Administrator ausführen
- In das Verzeichnis C:\Windows\System32 wechseln
- **lodctr /r** ausführen

![Command prompt output of lodctr /r rebuilding the performance counter settings](attachments/fehler-perfmon-unable-to-add-counters-lodctr.png)

*Diese Lösung repariert unter Anderem den Wert des Registry-Eintrags HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Perflib\009\Counter.*
