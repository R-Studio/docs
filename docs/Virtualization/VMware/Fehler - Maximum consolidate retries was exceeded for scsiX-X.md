# Fehler - Maximum consolidate retries was exceeded for scsiX-X

![Fehlerdialog "Consolidate virtual machine disk files": The maximum consolidate retries was exceeded for scsi0:0](attachments/fehler-maximum-consolidate-retries-was-exceeded-for-scsix-x-error-dialog.png)

## Fehlermeldungen

- **Maximum consolidate retries was exceeded for scsix:x**
- **Consolidate Disks message: The virtual machine has exceeded the maximum downtime of 12 seconds for disk consolidation**

## Ursache

*This message is reported if the virtual machine is powered on and the asynchronous consolidation fails after 10 iterations. An additional iteration is performed if the estimated stun time is over 12 seconds. This occurs when the virtual machine generates data faster than the consolidated rate.*

*Bei mir entstand dieser Fehler da Veeam (Backup Software) nicht mehr konsolidieren konnte. Da jedoch Veeam den Befehl die VM zu konsolidieren nur an VMware bzw. das vCenter weitergibt, liegt das Problem bei VMware und nicht bei Veeam.*

## Lösungen

Die Lösung kann im laufenden Betrieb der VMs nur mit PowerCLI umgesetzt werden.

Wenn jedoch die Möglichkeit, die VM herunterzufahren besteht, kann man die Parameter mit dem vSphere Client setzen.

### Lösung 1 - Paramter AsyncConsolidate

**VM-Parameter AsyncConsolidate hinzufügen:** snapshot.asyncConsolidate.forceSync = TRUE

**Parameter mit PowerCLI hinzufügen:**

PowerCLI mit dem Server verbinden:

```powershell
Connect-VIServer <vCenter- oder ESXi-Server> -User <Benutzername> -Password <Passwort>
```

Parameter hinzufügen:

```powershell
Get-VM <VM-Name> | New-AdvancedSetting -Name snapshot.asyncConsolidate.forceSync -Value true -Confirm:$False
```

Kontrolle ob der Parameter gesetzt wurde:

```powershell
Get-VM <VM-Name>| Get-AdvancedSetting
```

#### Lösung rückgängig machen

Der Wert bzw. der Parameter kann nicht gelöscht werden (Remove-AdvancedSetting) und muss deshalb deaktiviert werden:

```powershell
Get-VM <VM-Name>| Get-AdvancedSetting -Name snapshot.asyncConsolidate.forceSync | Set-AdvancedSetting -Value false -Confirm:$false
```

### Lösung 2 - Consolidation Time

**!!! Diese Lösung wurde von mir noch nicht getestet !!!**

**VM-Parameter Consolidation Time Limit hinzufügen (Default = Eintrag nicht vorhanden -> 6):** snapshot.maxConsolidateTime = 30

## Links

KB-Artikel: <http://kb.vmware.com/selfservice/microsites/search.do?language=en_US&cmd=displayKC&externalId=2082886>

AdvancedSetting: <https://www.vmware.com/support/developer/PowerCLI/PowerCLI41U1/html/AdvancedSetting.html>

<https://blogs.vmware.com/vsphere/2012/03/acessing-virtual-machine-advanced-settings.html>
