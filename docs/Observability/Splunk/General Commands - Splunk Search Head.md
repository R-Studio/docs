# General Commands - Splunk Search Head

![Splunk logo](attachments/general-commands-splunk-search-head-splunk-logo.png)

## Search all Versions of the Splunk Universal Forwarder (Agent)

```text
index=_internal source=*metrics.log component=Metrics group=tcpin_connections
| dedup hostname
| table hostname, sourceIp, os, arch, version
```

## Unique Table (only one row per property "host")

```text
index=<Index-Name> | dedup <Feld-Name> | table <Feld-Name>
```

## Show all Indexes and their Usage (grouped by month)

```text
index=_internal source="*license_usage.log" type=usage idx="*" | eval MB = round(b/1048576,2) | eval st_idx = st.": ".idx | timechart span=1mon sum(MB) by st_idx | addtotals
```

## Show the last communication/log of a host (by field "vmid")

```text
| tstats latest(_time) as time latest(vmid) as vmid where index=_internal by host | eval time=strftime(time, "%d.%m.%Y %H:%M:%S")
```
