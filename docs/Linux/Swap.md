# Swap

### Check / Monitoring

**Swap File Usage:** `swapon --show`

```
NAME           TYPE SIZE USED PRIO
/swap/swapfile file  34G 4.6M   -1
```

**Memory Pressure (PSI)**: `cat /proc/pressure/memory`

```
some avg10=0.00 avg60=0.00 avg300=0.00 total=3598424
full avg10=0.00 avg60=0.00 avg300=0.00 total=3554887
```

**Understanding the output:** You will see two lines (`some` and `full`), each showing 10-second, 60-second, and 300-second averages, plus a total time in microseconds.

|**Metric**|**What it means**|**Danger Zone**|
|---|---|---|
|**`some`**|At least one process is stalled waiting for memory.|If `avg10` stays above **20-30%**, your system is actively struggling and slowing down.|
|**`full`**|ALL non-idle processes are stalled. The system is entirely locked up trying to free memory.|If `avg10` stays above **5-10%**, an OOM freeze or application crash is imminent.|

**Swap Thrashing** (thrashing: the kernel desperately reading and writing to SSD): `vmstat 1`

```
Prozesse --------Speicher-------- ---Swap-- ----E/A---- -System-- -------CPU-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 4  1 2163196 3403104   36 13063852 33  145   718  2037 19460  15  7  2 83  7  0  0
 0  2 2163196 3404756   36 13063916  0    0     0     8 8833 10958 3  2 84 12  0  0
 0  2 2163196 3407460   36 13064080  0    0     0    36 8694 10905 3  2 84 12  0  0
```

**procs** – Process Statistics

- **r** – **Active** **process** count.
- **b** – **Sleeping** **process** count.
**memory** – Memory statistics

- **swpd** – Total **virtual memory**. The swap space is initially unoccupied. However, the kernel starts using swap space as the system’s physical memory reaches its limit.
- **free** – Total **free** **memory**.
- **buff** – Total **memory** temporarily used as a **data buffer**.
- **cache** – Total **cache memory**.
**swap** – Swap space Statistics

- **si** – The **rate** of **swapping-in** memory from disk.
- **so** – The **rate** of **swapping-out** memory to disk.
**io** – Input/Output Statistics

- **bi** – Blocks **received** from [a block device](https://phoenixnap.com/glossary/block-device) per second.
- **bo** – Blocks **sent** to a block device per second.
**system** – Scheduling statistics

- **in** – The number of **system interrupts**.
- **cs** – The number of **context switches** per second.
**cpu** – CPU Statistics

- **us** – The percentage of **CPU** time spent on **non-kernel processes**.
- **sy** – The percentage of **CPU** time spent on **kernel processes**.
- **id** – The percentage of **idle CPU.**
- **wa** – The percentage of **CPU** time spent waiting for **Input/Output**.
- **st** – The percentage of **CPU** time **stolen** by a virtual machine.


## zswap

[Zswap](https://www.kernel.org/doc/html//latest/admin-guide/mm/zswap.html) is a lightweight compressed cache for swap pages. It takes pages that are in the process of being swapped out and attempts to compress them into a dynamically allocated RAM-based memory pool. zswap basically trades CPU cycles for potentially reduced swap I/O. This trade-off can also result in a significant performance improvement if reads from the compressed cache are faster than reads from a swap device.

Zswap evicts pages from compressed cache on an Least Recently Used (LRU) basis to the backing swap device when the compressed pool reaches its size limit. 

### Why zswap is Better then zram

Zswap is integrated directly into the kernel’s core memory management subsystem, the kernel maintains full visibility of what is hot and what is cold. When your RAM gets full and a new “warm” application needs to be swapped, ZSWAP looks at its pool and says: _“I am full, but I see an old browser tab from six hours ago. I am going to kick that old tab down to the physical SSD, and put this newer application into my fast compressed RAM.”_

By strictly using zswap with a backing swap file, you guarantee that your fastest swap tier is always reserved for the data you are most likely to need next.

### View all raw zswap statistics

The kernel maintains a live counter of everything zswap is doing. You can print all of these stats at once by running:

```bash
sudo grep -r . /sys/kernel/debug/zswap
```

**Key metrics:**

- **`pool_total_size`**: The current size of the compressed memory pool in your RAM (in bytes).
- **`stored_pages`**: The number of memory pages currently compressed in the pool. (On most systems, 1 page = 4096 bytes).
- **`written_back_pages`**: The total number of pages that zswap was forced to evict and write to your physical SSD. If this number is climbing rapidly, it means your zswap pool is full and is actively pushing data to the drive.
- **`reject_compress_poor`**: Pages that zswap tried to compress, but the compression was so bad (barely saved any space) that it rejected them and sent them straight to the SSD instead.

### Default Configurations

- **`max_pool_percent` (Default: 20)** This is the absolute hard limit for how much of your physical RAM the compressed `zswap` pool is allowed to consume. By default, it will not grow beyond 20% of your total system memory. Once this limit is hit, `zswap` stops storing new pages in RAM and forces them directly to your SSD.
- **`accept_threshold_percent` (Default: 90)** This acts as a buffer to prevent system "thrashing." If your `zswap` pool hits the 20% maximum limit, the kernel won't just immediately accept new pages the second a single byte is freed. Instead, it refuses all new compressions until the pool size drops down to **90% of the maximum limit**. (So, if your max pool is 20% of RAM, it won't accept new pages again until the pool shrinks to 18% of RAM).
- **`shrinker_enabled` (Default: Y / ON)** In modern kernels, `zswap` doesn't just passively wait to hit the 20% maximum limit. If the kernel's memory management subsystem detects heavy memory pressure, the "shrinker" proactively hunts down the absolute oldest, coldest compressed pages in the pool and writes them back to your physical disk to free up room early.


### Example Configurations
#### Recommended Configuration for Lenovo Yoga Pro 7
Notebook: Lenovo Yoga Pro 7 (AMD Ryzen 7 7840HS, 16 logical cores, 32 GiB Memory, 1TB NVMe )

##### Migration from zram to zswap on CachyOS

**Creating a btrfs snapshot**
```bash
# First create a btrfs snapshot
sudo snapper -c root create -d "Before switching to zswap"

# Check if snapshot was created
sudo snapper ls
```

**Disable zram**

CachyOS ships a udev rule that explicitly disables ZSWAP to prevent conflicts with ZRAM. We need to override it with an empty file.
```bash
sudo touch /etc/udev/rules.d/30-zram.rules
```

**Create a BTRFS Swapfile**

Since I want hibernation support, the swapfile needs to be larger than my 32GiB of RAM. A 34GiB file covers the worst-case hibernation image while leaving headroom for zswap overflow. You can’t just use `dd` or `fallocate` on BTRFS because of Copy-On-Write (COW). You have to use the built-in BTRFS tools to ensure the file has the `nocow` flag.

```bash
# Create a dedicated BTRFS subvolume
sudo btrfs subvolume create /swap

# Create the swap file
sudo btrfs filesystem mkswapfile --size 34g --uuid clear /swap/swapfile

# Activate it
sudo swapon /swap/swapfile

# Make it persistent across reboots
echo "/swap/swapfile none swap defaults 0 0" | sudo tee -a /etc/fstab
```

**Get Resume Values for Hibernation**

To wake up from hibernation, the kernel needs to know exactly where the memory image is on the disk. On BTRFS, you need the physical offset. Do not use `filefrag` for this. It reports logical offsets, and your system will silently fail to resume.

```bash
# Get the partition UUID
findmnt -no UUID -T /swap/swapfile

# Get the physical resume offset
sudo btrfs inspect-internal map-swapfile -r /swap/**swapfile**
```

**Configure the Bootloader (Limine)**

On CachyOS, you configure kernel parameters in `/etc/default/limine`. Don’t touch `/boot/limine.conf` as it gets overwritten on updates.

Open `/etc/default/limine` and find the `KERNEL_CMDLINE[default]+=` line. Append the following parameters, replacing the UUID and offset with your own (from the step before this):
```bash
systemd.zram=0 zswap.enabled=1 zswap.shrinker_enabled=1 zswap.compressor=zstd zswap.max_pool_percent=15 resume=UUID=<YOUR-UUID-HERE> resume_offset=<YOUR-OFFSET-HERE>
```

**Update Initramfs**

The kernel needs the `zstd` compression module and the `resume` hook loaded early in the boot process.

Edit `/etc/mkinitcpio.conf`:

1. Find the `MODULES=()` array and add `zstd`.
2. Find the `HOOKS=()` array and add `resume` **after** `filesystems` 

Rebuild the initramfs:
```bash
sudo limine-mkinitcpio
```

**GNOME Hibernation Config**

GNOME intentionally hides the hibernate button from the power menu. Since different distros handle swap files differently, they don’t enable it by default. First, tell systemd that hibernation is allowed:
```bash
sudo mkdir -p /etc/systemd/sleep.conf.d/
sudo vi /etc/systemd/sleep.conf.d/hibernate.conf
```

And add the following:
```ini
[Sleep]
AllowHibernation=yes
HibernateMode=platform shutdown
```

**Configure Suspend then Hibernate**

This feature will instantly suspend your laptop to RAM when you close the lid (allowing for that 1-2 second wake-up time), start a countdown timer, and then automatically wake up in the background and move the RAM contents to your SSD if you leave the lid closed beyond the time limit. 

```bash
sudo vi /etc/systemd/logind.conf
```

Find the line that says `#HandleLidSwitch=suspend` (it might be commented out with a `#`) and change it to:
```
HandleLidSwitch=suspend-then-hibernate
```

Now you need to tell the `suspend-then-hibernate` target how long to wait. The default is usually 2 hours, but I want 20 minutes:
```bash
sudo vi /etc/systemd/sleep.conf
```

Done, reboot


**Why this configuration fits:**

- **`max_pool_percent=15`:** On a 32 GiB system, 15% gives `zswap` about **4.8 GiB** of raw RAM to play with. Because memory compresses at roughly a 1:3 ratio, this pool can hold nearly **15 GiB of uncompressed background data** (like idle browser tabs) before it ever needs to touch your NVMe drive. Setting it to 15% instead of the default 20% leaves more uncompressed RAM immediately available for heavy foreground tasks like gaming or VMs.
- **`accept_threshold_percent=90`:** Leave this at the kernel default. It prevents your CPU from wasting cycles trying to compress pages the exact microsecond the pool hits its limit.
- **`compressor=zstd`:** The Lenovo Yoga 7 Pro has a powerful modern CPU. `zstd` provides vastly superior compression ratios compared to older algorithms like `lzo` or `lz4`, meaning you fit more data into RAM. Your CPU is more than fast enough to handle `zstd` compression without any noticeable latency.
- **`shrinker_enabled=1`:** Ensures that when you do launch a massive workload, the kernel actively streams the coldest compressed data to your NVMe in the background.

---

**Sources**

- https://chrisdown.name/2026/03/24/zswap-vs-zram-when-to-use-what.html
- https://bernardtapiru.com/posts/cachyos-zswap
- https://wiki.cachyos.org/configuration/general_system_tweaks/#switching-from-zram-to-zswap