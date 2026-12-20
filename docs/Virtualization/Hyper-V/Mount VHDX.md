# Mount VHDX

## Mount/Dismount VHD/VHDX with DISM

**Mount**

```text
dism /mount-image /imagefile:<full_path_to_vhd> /mountdir:<mount_path> /index=1
```

**Dismount**

```text
dism /unmount-image /mountdir:<mount_path> /commit
```

## Mount/Dismount VHD/VHDX with Diskpart

![Diskpart session that selects and attaches a VHDX file](attachments/mount-vhdx-diskpart-attach-vdisk.png)

**Mount**

```text
diskpart
select vdisk file="<full_path_to_vhd>"
attach vdisk
```

**Dismount**

```text
diskpart
select vdisk file="<full_path_to_vhd>"
detach vdisk
```

## Mount/Dismount VHD/VHDX with PowerShell

**Mount**

```powershell
Mount-VHD –Path "<full_path_to_vhd>"
```

**Dismount**

```powershell
Dismount-VHD –Path "<full_path_to_vhd>"
```
