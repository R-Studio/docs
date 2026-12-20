# Hyper-V_Troubleshooting
## Host not Responding

### Fehlermeldung

**Host not Responding**

### Erklärung / Beschreibung

Der VMMS-Prozess des entsprechende Hyper-V Hosts (Hat nichts mit SCVMM zu tun), reagiert nicht mehr. Es bleibt nichts anderes übrig, als den VMMS-Prozess zu killen und dann wieder zu starten mit der Hoffnung, dass sich dieser wieder erholt. Ansonsten muss der entsprechende Hyper-V Host gebootet werden, wobei die sich darauf befindlichen VMs nicht mehr auf einen anderen gemoved werden können, da ja der VMMS-Prozess nicht mehr reagiert.

### Lösung

VMMS Prozess wie folgt killen und neu starten:

``` powershell
Enter-PSSession -ComputerName <Hyper-V Host>
Get-Process VMMS
 # Handles  NPM(K)    PM(K)      WS(K)     CPU(s)     Id  SI ProcessName
 # -------  ------    -----      -----     ------     --  -- -----------
 #    3102    5161   174864     196836  84'865.86   4688   0 vmms

Get-Process VMMS | kill -force
Start-Service vmms
```

**Dieser Vorgang kann durchaus ca. 15 - 20 Minuten dauern bis die VMs im VMM wieder im Status Running sind (bzw. Host not Responding nicht mehr angezeigt wird).**


