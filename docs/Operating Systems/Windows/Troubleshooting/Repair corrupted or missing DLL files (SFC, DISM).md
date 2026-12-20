# Repair corrupted or missing DLL files (SFC, DISM)

*The System File Checker is a utility in Windows that allows users to scan Windows system files for corruption and restore corrupted files.*

```text
sfc /scannow
```

*More information: <https://support.microsoft.com/de-ch/help/929833/use-the-system-file-checker-tool-to-repair-missing-or-corrupted-system>*

**Run sfc /scannow on external/different drives:**

```text
sfc /scannow /offbootdir=<DRIVE_LETTER>: /offwindir=<DRIVE_LETTER>:\Windows
```

## DISM

**CheckHealth (fast, no repair)**

```text
DISM /Online /Cleanup-Image /CheckHealth
```

**ScanHealth (slow, advanced scan, no repair)**

```text
DISM /Online /Cleanup-Image /ScanHealth
```

**RestoreHealth (slow, repair corruption)**

```text
DISM /Online /Cleanup-Image /RestoreHealth
```

### DISM repair with different source

**RestoreHealth with different source (Example: Remote Windows directory as a source, Windows version must be the same! | Solution for 0x800f081f)**

```text
DISM /Online /Cleanup-Image /RestoreHealth /Source:\\<HOSTNAME>\c$\Windows /LimitAccess
```

**RestoreHealth with different source (Example: Windows ISO-Image mounted as H:)**

```text
DISM /Online /Cleanup-Image /RestoreHealth /Source:H:\sources\install.wim /LimitAccess
```

*More informations: <https://www.windowscentral.com/how-use-dism-command-line-utility-repair-windows-10-image>*
