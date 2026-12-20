# GNOME

## Import Wireguard VPN Conf File

GNOME’s Network Manager already supports Wireguard connections. 

You can add it by running: `nmcli connection import type wireguard file <PATH_TO_FILE>`

> **Important:** The name of the config file must be less then 15 characters, otherwise it will fail!


## Extensions

### Disable Version Validation

```bash
gsettings set org.gnome.shell disable-extension-version-validation true
```
