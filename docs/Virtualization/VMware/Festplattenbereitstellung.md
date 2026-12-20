# Festplattenbereitstellung

## Thick-Provisioning

![Diagramm: Durchsatz (MBps) von Thick- und Thin-Disks beim Zeroing und nach dem Zeroing](attachments/festplattenbereitstellung-durchsatz-thick-vs-thin.png)

Der komplette Speicherplatz wird verbraucht. Sprich wird eine Festplattendatei (VMDK) mit 100 GB erstellt, werden 100 GB Speicherplatz auf dem Storage sofort verwendet.

**Vorteil:** Keine Überprovisionierung des Storage möglich ist.

**Nachteil:** Teurer Speicherplatz kann verloren gehen.

### Lazy-Zeroed

Beim Thick-Provisioning Lazy-Zeroed (Standardformat) wird die Festplattendatei neu zugewiesen, evtl. vorhandene Altdaten werden **erst beim Blockzugriff überschrieben**.

### Eager-Zeroed

Beim Thick-Provisioning Eager-Zeroed wird die Festplattendatei komplett **mit Nullen überschrieben**, die Erstellung der Festplattendatei dauert sehr lange. Diese VMDK bietet die **beste Performance**.

*Eagerzeroedthick ist die sichere Variante --> da die Festplatte mit Nullen überschrieben wird ist kein Data Leaking von Altdaten möglich.*

## Thin-Provisioning

Der Speicherplatz **wächst dynamisch**. Wird eine Festplattendatei erstellt, wird auf dem Storage nur so viel Speicherplatz verwendet wie Daten auf der Festplattendatei vorhanden sind. Sprich bei 30 GB Nutzdaten auf einer 100 GB Festplattendatei (VMDK) (Thin provisioned) werden nur 30 GB auf dem Storage verwendet.

**Vorteil:** Effektiven Speicherplatzausnutzung.

**Nachteil:** Der Speicherplatz sollte überwacht werden, da es zum vollaufen des Storage kommen kann. Durch häufige SCSI Reservierungen bei Datenwachstum im Gast wird der Host belastet.
