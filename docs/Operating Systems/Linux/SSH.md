# SSH

## SSH Tunnel for Kubeconfig

Example Kubeconfig
```yaml
apiVersion: v1
kind: Config
clusters:
- cluster:
    insecure-skip-tls-verify: true
    server: https://YOUR_KUBERNETES_API_URL:6443
    proxy-url: socks5://localhost:8002
  name: test-cluster-01
...
```

Start SSH Tunnel for socks5 tunnel:
```console
ssh -D 8002 -q -N <YOUR_JUMPHOST_USER>@<YOUR_JUMPHOST>
```

