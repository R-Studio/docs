# WSL

## Free up Memory
To free up memory by deleting the cache inside WSL run: `sudo sync; echo 3 | sudo tee /proc/sys/vm/drop_caches`


---

## Error: Errorcode: Wsl/Service/HCS_E_CONNECTION_TIMEOUT

**Cause:** In my case, I use [Portmaster](https://safing.io/), and traffic to WSL is blocked, so I get the following error message: `Errorcode: Wsl/Service/HCS_E_CONNECTION_TIMEOUT`

**Solution:** Since Portmaster uses the Windows firewall under the hood, we need to allow this traffic.

```powershell
New-NetFirewallRule -Name "WSL Portmaster Workaround" -DisplayName "WSL Portmaster Workaround" -Direction Inbound -InterfaceAlias "vEthernet (WSL (Hyper-V firewall))" -Action Allow -PolicyStore PersistentStore
```

