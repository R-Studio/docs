# Hyper-V_VM_im_Hyper-V_neu_registrieren
*Bei gewissen Problemen muss eine VM auf dem Hyper-V Host neu registriert werden.*

Dazu müssten folgende Schritte gemacht werden:

1.  Ordner, indem die komplette VM ist, kopieren. (Dienst als Backup)
2.  Cluster Resource der VM, im Failover Cluster Manager, löschen.
3.  Falls es im VM Ordner ein Verzeichnis "Snapshot" hat diesen auf Files mit Dateiendung .vmcx kontrollieren. Falls es solche Files hat, diese in .vmcx-old umbenennen.
4.  VM im Hyper-V Manager importieren (Import Virtual Machine)
5.  Failover Cluster Resource erstellen (Roles -\> Configure Roles -\> VM auswählen)
6.  VM starten & Fertig

Falls die VM nicht importiert werden kann, da folgende Fehlermeldung erscheint:
![Hyper-v-not-enough-space.png](Troubleshooting/attachments/vm-import-failed-not-enough-space.png "Datei:Hyper-v-not-enough-space.png")

\-\> Weitere Informationen und Lösung: [Hyper-V: Error: Import failed. Import task failed to copy file](Hyper-V:_Error:_Import_failed._Import_task_failed_to_copy_file "wikilink")


