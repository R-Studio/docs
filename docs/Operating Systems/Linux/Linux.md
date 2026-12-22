# Linux

## VI / VIM

Copy line: `yy + p`

Copy 3 lines: `3 + yy + p`

Undo: `u`

Remove line: `dd`

Remove character: `x`

New line & insert mode: `o`

Search and replace: `:%s/<SEARCH_STRING>/<REPLACE_STRING>/g`

### Commenting multiple Lines

1.  First, press `ESC`
2.  Go to the line from which you want to start commenting. Then, press `Ctrl + v`, this will enable the visual block mode.
3.  Use the `down arrow` to select multiple lines that you want to comment.
4.  Now, press `Shift + I` to enable insert mode.
5.  Press `#` and it will add a comment to the first line. Then press `ECS` and wait for a second, `#` will be added to all the lines.

### Un-commenting multiple Lines

1.  Press `Ctrl + V` to enable visual block mode.
2.  Move down and select the lines till you want to uncomment.
3.  Press `x` and it will uncomment all the selected lines at once.


## Storage

List block devices: `lsblk`
Show used space: `du -h -d1`
Show used space (without files that are marked for deletion): `du -d1 -mx -h`
Get inodes usage: `df -i`
Find disk re-scan path: `find /sys -iname 'rescan'`  
Trigger disk re-scan (example): `echo 1 > /sys/devices/pci0000:00/0000:00:15.0/0000:03:00.0/host0/target0:0:2/0:0:2:0/rescan` or `echo 1 > /sys/block/sdd/device/rescan`  

### Mismatch between disk usage reported by `df` and `du`

*Perhaps the most common cause is files that are still open by an application, but have been unlinked (deleted).  This may be intentional, for example an application may use this technique to create hidden scratch files; or it may be accidental, a user may delete a large file without realising that it is currently open by an application ([Source](https://www.ibm.com/support/pages/causes-mismatch-between-disk-usage-reported-df-and-du)). In my case `du` reported wrong usage of `/var/lib/docker`.*

-> As a "workaround" you can use `du -d1 -mx -h`, this should be close enough.

### Mounts

#### Faster SMB mount of a Synology NAS Share

This mounts a Synology SMB share at `/mnt/nas` with the Linux kernel's SMB client, for use over a VPN tunnel.

##### Why

Copies to the NAS over the VPN ran at only about 4 MB/s, for two reasons:

- **The NAS only allowed SMB 2.0.** SMB 2.0 moves data in 64 KiB pieces and mostly waits for each one before sending the next.
- **GNOME's file manager uses its own SMB client (gvfs).** It also waits after every chunk.

Over a tunnel with a 10–16 ms round trip, that limits a copy to about 64 KiB per round trip, which is about 4 MB/s.

**Fix:** allow SMB3 on the NAS and mount the share with the kernel's SMB client.

##### SMB3 automount with systemd

1. **NAS (DSM)**: Control Panel → File Services → SMB → Advanced Settings → **Maximum SMB protocol: SMB3**
2. Credentials

```bash
sudo mkdir -p /mnt/nas
sudo nano /etc/nas-credentials
```

```bash
username=<SHARE_USER>
password=<SHARE_PASSWORD>
```

```bash
sudo chmod 600 /etc/nas-credentials
```

3. **/etc/fstab**

Add this as one line:

```bash
//<NAS_IP>/<SHARE>  /mnt/nas  cifs  credentials=/etc/nas-credentials,uid=1000,gid=1000,vers=3.1.1,soft,nofail,_netdev,noauto,x-systemd.automount,x-systemd.idle-timeout=300,x-systemd.mount-timeout=10,x-gvfs-show,x-gvfs-name=NAS  0  0
```

Set `uid`/`gid` to your own user and group IDs (`id -u`, `id -g`).

| Option | Purpose |
|---|---|
| `noauto,x-systemd.automount` | Mount on first access, not at boot |
| `nofail,_netdev` | A failed mount never blocks booting |
| `x-systemd.mount-timeout=10` | Give up after 10 s if the VPN is down |
| `soft` | If the tunnel drops, return an I/O error instead of hanging |
| `x-systemd.idle-timeout=300` | Unmount after 5 minutes without use |
| `x-gvfs-show,x-gvfs-name=NAS` | Show "NAS" in the GNOME file manager's sidebar |

4. Turn it on

```
sudo systemctl daemon-reload
sudo systemctl start mnt-nas.automount
ls /mnt/nas
```

##### Troubleshooting

| Symptom                               | Check                                                         |
| ------------------------------------- | ------------------------------------------------------------- |
| Any mount error                       | `sudo dmesg \| grep -i cifs \| tail`                          |
| `error(95)` / "Dialect not supported" | The NAS doesn't allow SMB3. Recheck step 1, or try `vers=3.0` |
| `error(13)`                           | Wrong login in `/etc/nas-credentials`                         |


### LVM

Physical Volume = **PV**
Volume Group = **VG**
Logical Volume = **LV**

List physical volumes: `pvs`
List volume group: `vgs`
List logical volumes: `lvs`

Show LVM to device Map: `sudo lvdisplay | awk '/LV Name/{n=$3} /Block device/{d=$3; sub(".*:","dm-",d); print d,n;}'`

**Create Volume**
```bash
pvcreate /dev/<DEVICE_NAME>
vgcreate <VG_Name> /dev/<DEVICE_NAME>
lvcreate -n <LV_NAME> -l 100%FREE <VG_NAME>
mkfs.ext4 /dev/<VG_NAME>/<LV_NAME>
mkdir /mnt/<LV_NAME>
mount /dev/<VG_NAME>/<LV_NAME> /mnt/<LV_NAME>/

#fstab:
sudo vim /etc/fstab
/dev/<VG_NAME>/<LV_NAME> /mnt/<LV_NAME> ext4 defaults 0 0
mount -a
```

**Extend Volume (incl. Filesystem)**
```bash
pvresize /dev/<DISK>
lvresize -r -L+1g /dev/<VG_NAME>/<LV_NAME>
lvresize -r -l+100%FREE /dev/<VG_NAME>/<LV_NAME>
```

**New Volume in VG with all free space**
```bash
lvcreate -n robin_2 -l100%FREE robin
mkfs.xfs /dev/robin/robin_2
```



## Network
### Test Port with Bash (cat)
Bash has been able to to access TCP and UDP:
```
/dev/tcp/host/port
    If host is a valid hostname or Internet address, and port is an integer port number
    or service name, bash attempts to open a TCP connection to the corresponding socket.
/dev/udp/host/port
    If host is a valid hostname or Internet address, and port is an integer port number
    or service name, bash attempts to open a UDP connection to the corresponding socket.
```

**Examples:** 

Test Port TCP-22 on localhost: `cat < /dev/tcp/127.0.0.1/22`

Test Port TCP-22 on localhost (timeout of 2 seconds, 0 = success, 1 = failed): `timeout 2 bash -c "</dev/tcp/127.0.0.1/22"; echo $?`


### Test Port with Netcat (nc)

**Example: Test Port TCP-22 on localhost**: `nc -zv 127.0.0.1 22`


### Netstat without Netstat

*The following function can be useful to use it inside containers (if you have no netstat).*
```bash
# Based on gist https://gist.github.com/staaldraad/4c4c80800ce15b6bef1c1186eaa8da9f
# - added TCP states

awk 'BEGIN{states["01"]="TCP_ESTABLISHED"
states["02"]="TCP_SYN_SENT"
states["03"]="TCP_SYN_RECV"
states["04"]="TCP_FIN_WAIT1"
states["05"]="TCP_FIN_WAIT2"
states["06"]="TCP_TIME_WAIT"
states["07"]="TCP_CLOSE"
states["08"]="TCP_CLOSE_WAIT"
states["09"]="TCP_LAST_ACK"
states["0A"]="TCP_LISTEN"
states["0B"]="TCP_CLOSING"
states["0C"]="TCP_NEW_SYN_RECV"
}
function hextodec(str,ret,n,i,k,c){
    ret = 0
    n = length(str)
    for (i = 1; i <= n; i++) {
        c = tolower(substr(str, i, 1))
        k = index("123456789abcdef", c)
        ret = ret * 16 + k
    }
    return ret
}
function getIP(str,ret){
    ret=hextodec(substr(str,index(str,":")-2,2));
    for (i=5; i>0; i-=2) {
        ret = ret"."hextodec(substr(str,i,2))
    }
    ret = ret":"hextodec(substr(str,index(str,":")+1,4))
    return ret
}
NR > 1 {{if(NR==2)print "Local - Remote";local=getIP($2);remote=getIP($3)}{print local" - "remote" "states[$4]}}' /proc/net/tcp
```
*Source: [staaldraad](https://gist.github.com/staaldraad/4c4c80800ce15b6bef1c1186eaa8da9f) + addition [gistoph](https://gist.github.com/qistoph/1b0708c888f078c3720de6c6f9562997)*



### cURL get all redirect URLs

`curl -v -L http://picasaweb.google.com 2>&1 | grep -i "^< location:"`


## Managing Applications
### Accidentally deleted folder in /etc

If you accidentally deleted a folder in /etc and you want to "rebuild" this folder, follow this steps (in my example syslog-ng):

- Check which owns this folder: `dpkg -S /etc/syslog-ng` -> output `syslog-ng-core: /etc/sslog-ng`
- Reinstall it: `apt-get -o DPkg::options::=--force-confmiss install --reinstall syslog-ng-core`


## SED
#### Regex using only the captured group: 
```bash
echo KUBECONFIG=Your_Content-That Your want! | sed -n "s/^KUBECONFIG.*=\(\S*\)/\1/p"

# Output:
Your_Content-That Your want!
```

##### Explanation
```
-n          suppress printing
s           substitute
^           starts with
KUBECONFIG  initial search match
.*          any character (zero, one or multiple times)
=           character "="
\(          start capture group
\S*         capture any non-white space character (word)
\)          end capture group
/\1         substitute everything with the 1st capture group
p           print it
```

**-> [SED Cheatsheet](https://quickref.me/sed)**


## Logs

Write log to systemd journal:
```bash
echo 'This is a test log with the log level/priority info'      | systemd-cat -p info
echo 'This is a test log with the log level/priority warning'   | systemd-cat -p warning
echo 'This is a test log with the log level/priority error'     | systemd-cat -p err
echo 'This is a test log with the log level/priority alert'     | systemd-cat -p alert
echo 'This is a test log with the log level/priority emergency' | systemd-cat -p emerg
```


### Autostart

#### Create a Skript that runs at Startup

Create the following `.desktop` file in `~/.config/autostart` run a script at startup:

```bash
[Desktop Entry]
Hidden=false
Name=My Fancy script which runs at startup
Comment=Tokens expire from time to time and need to be replaced.
Terminal=false
Exec=/home/path/to/your/script/your_script.sh
Type=Application
```


---
## Troubleshooting
#### Error: Kernel panic - not syncing: VFS: Unable to mount root fs on unknown-block(0,0)

**Cause:** Missing the initramfs for that kernel (maybe this occurs because of a crash).

**Solution:** 

- Choose another kernel from the GRUB menu under **Advanced options for Ubuntu**
- Generating new initrd by running (replace kernel version e.g. `5.15.0-79-generic`): `sudo update-initramfs -u -k <VERSION>`
- Update GRUB: `sudo update-grub`


#### Error: failed to create fsnotify watcher: too many open files

**Cause:** This is quite possibly caused by one of the limits set too low. It is common when using Promtail (with Loki for example) to tail log files.

To get current configured limit run `cat /proc/sys/fs/inotify/max_user_instances` and `cat /proc/sys/fs/inotify/max_user_watches`

**Solution (permanent):** Create a file `99-fsnotify.conf` in `/etc/sysctl.d/` with following content:
```bash
fs.inotify.max_user_watches=100000
fs.inotify.max_user_instances=100000
```

**Solution (temporary):** Run following commands:
```bash
sysctl -w fs.inotify.max_user_watches=100000 
sysctl -w fs.inotify.max_user_instances=100000
```
