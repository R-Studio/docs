# Talos Linux

*[Talos Linux](https://www.talos.dev/) is Linux designed for Kubernetes – secure, immutable, and minimal.*

## Talosctl

**Get Kubelet `systemReserved`:** `talosctl -n <NODE/IP> get kubeletspec -o yaml`
**Get cgroups resource usage:** `talosctl -n <NODE/IP> cgroups --preset=<cpu/cpuset/io/memory/process/swap>`

### kubeReserved & systemReserved

*Setting these values creates a hardware "safety zone" that prevents application pods from starving the operating system or Kubelet of resources, which would otherwise cause the node to stop responding or crash. It ensures that even during a massive traffic spike or a memory leak, the Talos API and Kubernetes management layer remain stable enough to evict failing pods and recover the cluster automatically.*

**Example for a 8 Cores & 32 GiB Node**

| **Resource**          | **systemReserved** | **kubeReserved** | **evictionHard** | **Total Reserved**   |
| --------------------- | ------------------ | ---------------- | ---------------- | -------------------- |
| **CPU**               | 400m               | 100m             | —                | **500m (0.5 Cores)** |
| **Memory**            | 1.4 GiB            | 600 MiB          | 500 MiB          | **~2 GiB**           |
| **Ephemeral Storage** | 1 GiB              | 1 GiB            | 10%              | **Varies**           |

**Example for a 32 Cores & 96 GiB Node**

| **Resource**          | **systemReserved** | **kubeReserved** | **evictionHard** | **Total Reserved**   |
| --------------------- | ------------------ | ---------------- | ---------------- | -------------------- |
| **CPU**               | 600m               | 200m             | —                | **800m (0.8 Cores)** |
| **Memory**            | 5.0 GiB            | 1.5 GiB          | 1 GiB            | **7.5 GiB**          |
| **Ephemeral Storage** | 4 GiB              | 2 GiB            | 10%              | **Varies**           |



```yaml
machine:
  kubelet:
    extraConfig:
      systemReserved:
        cpu: "400m"
        memory: "1.4Gi"
      kubeReserved:
        cpu: "100m"
        memory: "600Mi"
```

To patch this without a reboot use:

```bash
talosctl patch mc --nodes <NODE/IP> --mode=no-reboot --patch '
machine:
  kubelet:
    extraConfig:
      systemReserved:
        cpu: "400m"
        memory: "1.4Gi"
        ephemeral-storage: 1Gi
        pid: "100"
      kubeReserved:
        cpu: "100m"
        memory: "600Mi"
'
```


### OOM Score

This Bash script below connects to a Talos Linux node using `talosctl` and retrieves a list of running processes. For each process, it:

- Extracts the **PID** and **command name**
- Retrieves the **OOM score** and **OOM score adjustment** from `/proc/[PID]/oom_score` and `/proc/[PID]/oom_score_adj`
- Displays the data in a human-readable, sorted format—sorted by `oom_score_adj` in **descending** order (i.e., processes most likely to be killed by the OOM killer appear first)

How to use it: `./get_oom_score.sh -n <TALOS_NODE>`

*Useful for **debugging memory pressure scenarios** and identifying which processes are most at risk of being killed under low-memory conditions.*

**`get_oom_score.sh`**
```bash
#!/bin/bash

# Parse command line arguments
while getopts "n:" opt; do
  case $opt in
    n) NODE="$OPTARG"
    ;;
    \?) echo "Usage: $0 [-n node]" >&2
        exit 1
    ;;
  esac
done

# Temporary file to hold the output
TEMP_FILE=$(mktemp)

echo "INFO: The higher the OOM_SCORE_ADJ is, the more likely the process gets killed when the system runs out of memory."
echo "Fetching process list from node $NODE..."

# Collect process data and store it in TEMP_FILE
talosctl -n "$NODE" ps | tail -n +2 | while read -r line; do
  # Extract PID (2nd field)
  PID=$(echo "$line" | awk '{print $2}')

  # Ensure there's enough data for further processing (at least 8 fields)
  if [| $(echo "$line" | awk '{print NF}') -lt 8 ](%20-z%20"$PID"%20); then
    continue  # Skip lines with insufficient data
  fi

  # Extract the command (everything from the 8th field onward)
  COMMAND=$(echo "$line" | awk '{for (i=10; i<=NF; i++) printf "%s ", $i; print ""}' | sed 's/ *$//')

  # Trim command to max 100 characters
  if [ ${#COMMAND} -gt 100 ]; then
    COMMAND_DISPLAY="${COMMAND:0:97}..."
  else
    COMMAND_DISPLAY="$COMMAND"
  fi

  # Fetch the OOM score and OOM score adjustment
  OOM_SCORE=$(talosctl -n "$NODE" read "/proc/$PID/oom_score" 2>/dev/null | tr -d '\n')
  OOM_SCORE_ADJ=$(talosctl -n "$NODE" read "/proc/$PID/oom_score_adj" 2>/dev/null | tr -d '\n')

  # Only print results if both OOM score and adjustment are present
  if [ -n "$OOM_SCORE" && -n "$OOM_SCORE_ADJ" ](%20-n%20"$OOM_SCORE"%20&&%20-n%20"$OOM_SCORE_ADJ"%20); then
    # Store results in TEMP_FILE
    echo "$OOM_SCORE $PID $COMMAND_DISPLAY $OOM_SCORE_ADJ" >> "$TEMP_FILE"
  fi
done

# Sort the collected results by OOM_SCORE_ADJ in decreasing order and print
sort -nr "$TEMP_FILE" | while read -r line; do
  OOM_SCORE_ADJ=$(echo "$line" | awk '{print $NF}')
  OOM_SCORE=$(echo "$line" | awk '{print $1}')
  PID=$(echo "$line" | awk '{print $2}')
  COMMAND_DISPLAY=$(echo "$line" | awk '{for (i=3; i<=NF-1; i++) printf "%s ", $i; print ""}' | sed 's/ *$//')

  # Print the sorted output
  printf "PID: %-8s NAME: %-100s OOM_SCORE: %-6s OOM_SCORE_ADJ: %-6s\n" "$PID" "$COMMAND_DISPLAY" "$OOM_SCORE" "$OOM_SCORE_ADJ"
done

# Clean up the temporary file
rm "$TEMP_FILE"
```

