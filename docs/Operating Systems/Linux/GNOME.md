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

---

## Get Usage Score per App

The following fish function `app-usage` lists your GNOME apps by how much you use them, with a usage score and the last day each was used. Run app-usage 10 to see only the top 10.

```
function app-usage --description 'Show GNOME app usage (score, last used, app)'
    set -l file ~/.local/share/gnome-shell/application_state
    printf '%8s  %-10s  %s\n' SCORE LAST-USED APP
    printf '%8s  %-10s  %s\n' ----- --------- ---
    for line in (string match -r '<application .*/>' < $file)
        set -l id (string match -rg 'id="([^"]*)\.desktop"' -- $line)
        set -l score (string match -rg 'score="([0-9]+)' -- $line)
        set -l seen (string match -rg 'last-seen="([0-9]+)"' -- $line)
        set -l day never
        test "$seen" -gt 0; and set day (date -d @$seen +%F)
        printf '%8s  %-10s  %s\n' $score $day $id
    end | sort -rn | head -n (set -q argv[1]; and echo $argv[1]; or echo 1000)
end
```
