# VM Import failed
![Hyper-v-not-enough-space.png](attachments/vm-import-failed-not-enough-space.png "Hyper-v-not-enough-space.png")

## Fehlermeldung

**Hyper-V encountered an error while loading the virtual machine configuration from xxx**
**Import failed. Import task failed to copy file.**
**There ist not enough space on the disk. (0x80070070).**

## Ursache

*Der Hyper-V Host kann unter dem Pfad C:\\ProgramData\\Microsoft\\Windows\\Hyper-V\\Planned Virtual Machines\\ die .VMRS Datei nicht importieren, da im Laufwerk C: zu wenig freier Speicherplatz zur Verfügung steht. Sprich die .VMRS Datei ist zu gross um diese zu importieren.*

## Workaround

  - Die angegebene Datei **(.VMRS)** von einer **anderen VM in den gleichen Pfad kopieren**. (Natürlich eine die nicht so viel Speicherplatz braucht.)
  - Die angegebene Datei **(.VMRS) in .VMRS-old** umbenennen.
  - Die **kopierte (.VMRS) in *VMID.VMRS* umbenennen** (siehe .VMCX)
  - **VM** nochmals **importieren**.
  - **VMMS-Prozess**, auf dem Hyper-V Host auf dem die VM importiert wurde, **killen**.
  - Die **kopierte (.VMRS) löschen und die .VMRS-old wieder in den original Name umbenennen** *VMID.VMRS*.
  - **VMMS-Service starten und VM starten**


