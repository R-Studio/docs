# Bug - Windows Server 2022 - Answer File (Unattend) Firewall Rule not set (0x1)

![setupact.log in UnattendGC showing netsh firewall rules that returned exit code 0x1](attachments/bug-windows-server-2022-answer-file-unattend-firewall-rule-not-set-0x1-setupact-log.png)

## Error

In the File C:\Windows\Panther\UnattendGC\setupact.log:

**\[SETUPUGC.EXE\] Process returned with exit code 0x1.**

## Cause

*Most likely, this is because Windows Defender Firewall (mpssvc) is not running at the time you set the rule.*

## Workaround

- Start the Windows Defender Firewall (mpssvc) before adding your Firewall Rules.

### Example

```xml
...
<RunSynchronousCommand wcm:action="add">
	<Description>Start Windows Defender Firewall to prevent errors while adding Firewall-Rules</Description>
	<Order>1</Order>
	<Path>net start mpssvc</Path>
</RunSynchronousCommand>
<RunSynchronousCommand wcm:action="add">
	<Description>ADD FW ICMP</Description>
	<Order>2</Order>
	<Path>netsh advfirewall firewall add rule profile=any name="All ICMP V4" dir=in action=allow protocol=icmpv4</Path>
</RunSynchronousCommand>
...
```
