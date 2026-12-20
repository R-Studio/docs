# CachyOS

*[CachyOS](https://cachyos.org/) is a performance-optimized Arch Linux distribution with CPU-specific package builds, advanced kernel scheduling, and an effortless installation.*


## Useful Commands

### Find the most recently installed packages (`pacman` & `paru`). 

Because `paru` is an AUR helper that uses `pacman`'s backend (libalpm) to install packages, both native and AUR package installations are recorded in the same place.

```bash
# Using the logfile
grep " installed" /var/log/pacman.log | tail -n 20

# Using expac
expac --timefmt='%Y-%m-%d %T' '%l\t%n' | sort | tail -n 20
```

---
## Troubleshooting

### Error: Mouse drag & drop interrupts

In CachyOS, when a Logitech mouse exhibits "click interrupts", meaning clicks are delayed, ignored, or stutter after a brief moment of inactivity, the culprit is almost always aggressive USB Auto-suspend (selective suspend) power management.

Follow these steps to disable USB auto-suspend specifically for your Logitech device.

- Identify Your Mouse's USB ID: `lsusb | grep -i logitech`
- You should see an output line similar to this: `Bus 007 Device 012: ID 046d:c08b Logitech, Inc. G502 SE HERO Gaming Mouse`
    Note down your Vendor ID (e.g., `046d`) and Product ID (e.g., `c08b`).
- Create a Custom Udev Rule: `sudo vi /etc/udev/rules.d/99-logitech-no-suspend.rules`
- Add the Configuration Rule:
```bash
# Disable USB autosuspend for Logitech Mouse/Receiver
ACTION=="add", SUBSYSTEM=="usb", ATTR{idVendor}=="046d", ATTR{idProduct}=="c08b", ATTR{power/control}="on"
```
- Apply the changes immediately without needing a system reboot: `sudo udevadm control --reload-rules && sudo udevadm trigger`

