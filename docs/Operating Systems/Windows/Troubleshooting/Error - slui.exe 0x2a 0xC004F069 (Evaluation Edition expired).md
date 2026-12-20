# Error - slui.exe 0x2a 0xC004F069 (Evaluation Edition expired)

*Run ‘slui.exe 0x2a 0xC004F069’ to display the error text*

## Error

**“Error: 0xC004F069 On a computer running Microsoft Windows non-core edition, run ‘slui.exe 0x2a 0xC004F069’ to display the error text”**

## Cause

*Issue occurs when trying to activate an expired evaluation copy of Windows Server 2019.*

## Solution

- Find available target editions

```text
DISM.exe /Online /Get-TargetEditions
```

- Change your target edition and activate with the Key

```text
DISM /online /Set-Edition:ServerDatacenterCor /ProductKey:00000-00000-00000-00000-00000 /AcceptEula
```
