# Dateiendungen unter VMware

| Datei | Bedeutung |
|----|----|
| **VM1.vmx** | Das ist die eigentliche Konfigurationsdatei, in der unter anderem der Anzeigename, die gewählte Hardware und der Speicherort der virtuellen Maschine vermerkt sind. |
| **VM1.vmxf** | Die erweiterte Konfigurationsdatei zur .vmx-Datei. Einzige Datei im XML-Format. |
| **VM1.nvram** | Die BIOS-oder EFI Eisntellungen der virtuellen Maschine. |
| **vmware.log** | Die Protokolldateien der VM, in der Sie Statusmeldungen, Konfiguration der VM und Weiteres finden. (Anzahl: max 7). |
| **VM1-XXX.hlog** | Eine Protokolldatei, die während vMotion Fehler aufzeichnet. Startet die VM nach vMotion, kann die Datei gelöscht werden. |
| **VM1-flat.vmdk** | Die eigentliche Festplatte der VM. Darin liegen die Daten des Gastbetriebssystems. (Kann aber auch in der normalen VMDK liegen) |
| **VM1.vmdk** | Diese Datei enthält die geometrischen Daten zur Festplatte (Köpfe, Zylinder, Sektoren), den Erstellungstyp und den namen der Festplattendatei. Kann die Daten des Gastbetriebssystems enthalten. |
| **VM1-XXX.vmdk** | Virtuelle Festplatte, die Änderungen z.B. beim Snapshot festhält. |
| **VM1.dsk** | Altes, monolithisches Festplattensystem des alten ESXi-Servers. |
| **VM1.vmdk.redo** | Änderungen an der Festplatte werden hier aufgezeichnet. Liegt immer dort, wo auch die Festplatte der VM liegt, ausser bei RDM. |
| **VM1-Snapshot1.vmsn** | Hauptspeicherinhalt der VM zum Zeitpunkt des Snapshots. Zu jedem Snapshot gibt es eine eigene Datei. |
| **VM1.vmsd** | Informationen zu Snapshots. Ohne Snapshotgrösse 0. |
| **VM1-XXX.vmss** | Virtual Machine Suspend State. Diese Datei enthält den Hauptspeicherinhalt der VM zum Zeitpunkt des Auslösens des Snapshosts. |
| **VM1.vmdk.lck** | Schreibschutzanzeige zur virtuellen Festplatte. |
| **VM1-XXX.vswp** | RAM-Auslagerungsdatei der VM. Frühere ESXi-Versionen hatten eine zentrale Swap-Datei, jetzt besitzt jede VM eine eigene. |
| **VM1.vmdk-delta.redo_XXX** | Das ist eine Differenzdatei (auch "REDO-Log" genannt). Dabei ist zu beachten, dass Änderungen nach einem erfolgten Snapshot in die Deltadatei(en) geschrieben werden. |
| **VM1.vmxt** | Virtual Machine-Template-Datei |

**XXX = Ist ein Platzhalter für Buchstaben und/oder Zahlen.**
