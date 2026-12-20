
# PrometheusRule to GrafanaManaged Alerts

## Prerequisites

- yq
- kubectl
- mimirtool

```bash
# Get all PrometheusRules (alerting rules) and write it to a temporary file
kubectl get prometheusrules -A -o yaml | yq '
  .items |= map(
    .metadata.namespace as $ns |
    .metadata.name as $name |
    .spec.groups[] |= (
      .name = $ns + "-" + $name + "-" + .name |
      .rules |= map(select(has("alert")))
    )
  ) |
  .items | map(.spec.groups[]) | {"groups": .}
' > all-rules.yaml

# Check and validate the rules
mimirtool rules check all-rules.yaml

# Load the rules to your Grafana or Mimir instance
mimirtool rules load all-rules.yaml
```

### What this command does:

2. Loops through every `PrometheusRule` item across all namespaces (`-A`).
3. Captures its source `namespace` and resource `name`.
4. Rewrites every group's `.name` to become: `<namespace>-<resource-name>-<original-group-name>`.
5. Flattens them cleanly into the root `groups:` array without name collisions.