# Find missing drivers

*If you boot from a WinPE image, for example in a baremetal deployment workflow, and the deployment stuck, the reason for this is maybe missing drivers.*

*In this article you can learn you to find missing drivers in an WinPE image.*

## Find missing drivers

![wbemtest connected to root\cimv2 with the Win32_PnPEntity error query](attachments/find-missing-drivers-wbemtest-query.png)

- **Open a remote console** (iLO for example) of the system that stucks in the WinPE deployment.
- Press **Shift + F10** to open CMD.
- Open Windows Management Instrument Tester: Run **wbemtest** in CMD.
- Press **Connect...** and check the Namespace. It should be **root\cimv2**
- Press **Query...** and run following query

```sql
select * from win32_pnpentity where status LIKE ‘%error%’
```

- Now you can see all devices in error state.
- You can see the device when you **double click on an entry** and in **Properties** scroll down to **Caption**.

![wbemtest object editor showing the Caption property of a device with missing driver](attachments/find-missing-drivers-wbemtest-device-caption.png)

**Other informations**

- The **apostrophe** on a swiss german keyboard but with an english keyboard layout is on the key "**ä**".
