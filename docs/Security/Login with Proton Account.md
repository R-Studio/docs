# Login with Proton Account

## Pass CLI

[Proton Pass CLI documentation](https://protonpass.github.io/pass-cli/commands/login/).

```bash
# Login with Proton Account
pass-cli login

# Create Personal Access Token
pass-cli pat create --name cachyos --expiration 3m   # possible values: 1d, 1w, 1m, 3m, 6m, 1y

# Grant Access to Personal Access Token
pass-cli pat access grant --pat-name "cachyos" --role viewer --vault-name <VAULT_NAME>

# Logout
pass-cli logout --force

# Login with Personal Access Token
PROTON_PASS_PERSONAL_ACCESS_TOKEN=pst_xxxx...xxxx::TOKENKEY pass-cli login
```

