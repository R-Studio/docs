# QEMU-img (VHDX, VMDK Converter)

![PowerShell: qemu-img converts an image to VHDX, Get-VHD shows the result](attachments/qemu-img-vhdx-vmdk-converter-convert-to-vhdx-example.png)

*QEMU disk image utility for Windows. It is used for converting, creating and consistency checking of various virtual disk formats. It’s compatible with Hyper-V, KVM, VMware, VirtualBox and Xen virtualization solutions.This build has been optimized for Windows Server (x64), including Windows Nano Server.*

**My recommendation: Never use a converted disk in production!**

## Examples

### Converting

#### VHDX to VDMK

```text
qemu-img.exe convert -f vhdx source.vhdx -O vmdk -o subformat=streamOptimized dest.vmdk -p
```

#### QCOW2, RAW, VMDK or VDI image to VHDX

```text
qemu-img.exe convert source.img -O vhdx -o subformat=dynamic dest.vhdx
```

#### QCOW2, RAW, VMDK or VDI image to VHD

```text
qemu-img.exe convert source.img -O vpc -o subformat=dynamic dest.vhd
```

### Consistency Check

#### Check a virtual disk for consistency

```text
qemu-img.exe check source.qcow2
```

#### Get info about a virtual disk

```text
qemu-img.exe info image.qcow2
```

**More information:**

- <https://cloudbase.it/qemu-img-windows/>
- <https://www.windowspro.de/tool/vmdk-vhdx-vdi-virtuelle-disks-konvertieren-qemu-img-fuer-windows>
- <https://qemu.weilnetz.de/doc/qemu-doc.html#qemu_005fimg_005finvocation>
- <https://qemu.weilnetz.de/>
