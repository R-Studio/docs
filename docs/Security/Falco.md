# Falco
*The Falco Project, originally created by [Sysdig](https://sysdig.com/), is an incubating [CNCF](https://cncf.io/) open source cloud native runtime security tool.*

**Get all default Falco rules with priority "CRITICAL"**
```powershell
kubectl exec -n falco --stdin --tty falco-6hw5g --container falco -- cat /etc/falco/falco_rules.yaml | yq '.[] | select(.priority==\"ERROR\") | [{\"RULE\": .rule, \"DESC\": .desc, \"DISABLED\": (has(\"enabled\") and (.enabled==\"false\")) }]'
```

```bash
kubectl exec -n falco --stdin --tty falco-6hw5g --container falco -- cat /etc/falco/falco_rules.yaml | yq '.[] | select(.priority=="ERROR") | [{"RULE": .rule, "DESC": .desc, "DISABLED": (has("enabled") and (.enabled=="false")) }]'
```



---
## Troubleshooting
### Rocky Linux - unexpected argument '1'
*After deployment of the Falco Helm Chart with eBPF enabled my pods were crash looping because of the following error:*

**Error:** 
```
expr: syntax error: unexpected argument '1'
make[1]: *** /lib/modules/4.18.0-425.3.1.el8.x86_64/build: No such file or directory. Stop.
```

**Cause:** This is because the kernel headers are missing and Falco are unable to compile eBPF probe. 

**Solution:**

- Install kernel headers by running: `yum install kernel-devel-$(uname -r)`





