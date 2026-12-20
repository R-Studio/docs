# Testing Zabbix-Item

## Testing Zabbix-Item on Destination Host (with Zabbix Agent)

```powershell
zabbix_agentd.exe -c <zabbix-config.conf> -t system.cpu.num
```

## Testing Zabbix-Item on Zabbix Server or Proxy (Perfmon-Example)

```bash
zabbix_get -s <Hostname> -k perf_counter["\Network Adapter(HP Ethernet 10G 2-port 546FLR-SFP+ Adapter #2)\Output Queue Length"]
```

## Testing Zabbix-Item (Active) on Target System (Windows Example)

```powershell
.\zabbix_agentd.exe -t "vfs.fs.size[C:\ClusterStorage\<MountpointName>\,used]"
```
