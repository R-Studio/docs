# Search - Get Splunk Universal Forwarder Version

## Splunk Query

```text
index="_internal" source="*metrics.lo*" group=tcpin_connections
| dedup guid
| eval sourceHost=if(isnull(hostname), sourceHost,hostname)
| eval connectionType=case(fwdType=="uf","universal forwarder", fwdType=="lwf", "lightweight forwarder",fwdType=="full", "heavy forwarder", connectionType=="cooked" or connectionType=="cookedSSL","Splunk forwarder", connectionType=="raw" or connectionType=="rawSSL","legacy forwarder")
| eval build=if(isnull(build),"n/a",build)
| eval version=if(isnull(version),"pre 4.2",version)
| eval guid=if(isnull(guid),sourceHost,guid)
| eval os=if(isnull(os),"n/a",os)
| eval arch=if(isnull(arch),"n/a",arch)
| table sourceHost connectionType sourceIp sourceHost ssl ack build version os arch guid
```

## Output

![Splunk Universal Forwarder version table](attachments/search-get-splunk-universal-forwarder-version-splunk-version-table.png)
