# Loki
*[Loki](https://grafana.com/oss/loki/) is a horizontally scalable, highly available, multi-tenant log aggregation system inspired by Prometheus. It is designed to be very cost effective and easy to operate. It does not index the contents of the logs, but rather a set of labels for each log stream. The Loki project was started at Grafana Labs in 2018.*


## LogQL
*[LogQL](https://grafana.com/docs/loki/latest/logql/) is Grafana Loki’s PromQL-inspired query language.*

### Common Queries
**Count the number of Logs by host:** `sum by(host) (count_over_time({host=~".+"}[$__range]))`


### Advanced Queries
**Shorten IPv6 Addresses**
*This is maybe not the best solution, but I didn't find a better way to do this.*
```
## Input (label "sourceIP")
fe80:0000:0000:0000:2283:f8ff:fe8d:54db

## Query
{<YOUR_QUERY>}
  | label_format sourceIP=`{{ regexReplaceAllLiteral "\\b(?:0+:){2,}" .sourceIP  ":"}}`
  | label_format sourceIP=`{{ regexReplaceAllLiteral "(:0+){1}" .sourceIP ":"}}`

## Output
fe80::2283:f8ff:fe8d:54db
```



### Parsing
#### JSON
##### The Logs don't look pretty
*If your logs starts and ends with a curly bracket `{}` and double quotes are escaped `"` then your log format are in a JSON format.*
**Before parsing**
Query: `{namespace="<NAMESPACE>"}`
![](../zz/images/loki_longhorn_json_logs_before.png)

**After parsing**
Query: `{namespace="<NAMESPACE>"} | json | line_format "{{.log}}"`
Explanation: *The `| json` interprets the JSON and extract new labels & fields. Then the `| line_format "{{.log}}"` displays the values of the extracted label `log` instead of the old `log` field.*
![](../zz/images/loki_longhorn_json_logs_after.png)


##### Parse nested JSON
The field "log" is again JSON formatted: `{namespace="<NAMESPACE>"} | json | line_format "{{.log}}" | json`


#### Access to original (unparsed) message in line_format template
```
<YOUR_QUERY> | pattern `<message>` | line_format " foo {{.message}}"
```



## Collect Logs
### Docker Logs
*In this guide we install the [Loki Docker log driver](https://grafana.com/docs/loki/latest/clients/docker-driver/) & configure Docker to use it as a default log driver for all Docker container:*

#### Manual Configuration
- **Install the Loki Docker log Driver**: `docker plugin install grafana/loki-docker-driver:latest --alias loki --grant-all-permissions`
- **Add following config to** `/etc/docker/daemon.json` **or create the file**:
```json
{
    "debug" : true,
    "log-driver": "loki",
    "log-opts": {
        "loki-url": "https://<YOUR_LOKI_INSTANCE>/loki/api/v1/push",
        "loki-tls-insecure-skip-verify": "true",
        "loki-batch-size": "400",
        "loki-retries": "5",
        "loki-external-labels": "job=docker,container_name={{.Name}}"
    }
}
```
- **Restart Docker:** systemctl restart docker
- **Recreate all Docker containers to apply the Docker log driver.**


#### With Ansible
- **Install [Ansible Docker module](https://docs.ansible.com/ansible/latest/collections/community/docker/docker_plugin_module.html):** `ansible-galaxy collection install community.docker`
- **Install the Loki Docker Driver**:
```yaml
- name: Install Loki Docker plugin
  community.docker.docker_plugin: 
    alias: loki
    plugin_name: grafana/loki-docker-driver:latest
    state: enable
```
- **Configure your container to use the Docker Driver** - Add following to `docker_container`:
```yaml
  log_driver: loki
  log_options:
    loki-url: https://<YOUR_LOKI_INSTANCE>/loki/api/v1/push
    loki-tls-insecure-skip-verify: 'true'
    loki-batch-size: '400'
    loki-retries: '5'
    loki-external-labels: job=docker,container_name={{'{{'}}.Name{{'}}'}}
```



## Configurations (Deep Dive)
### replication_factor
*Loki stores multiple copies of logs in the ingester component, based on a configurable replication factor. This can be configured in `common.replication_factor`.*
- For a **HA** setup you have to configure a **minimum of 3 with 3 nodes**.
- **Max Failure** can be calculated by `replication_factor / 2 + 1` -> this means with a replication_factor of 3 two nodes can being down while still accepting all read/write traffic (3/2+1 = 2.5)
- This multiplies the incoming data to the ingesters which impacts how much data a single ingester can process.


### chunk_enconding
*The chunk encoding determines which compression algorithm is used for our chunks in storage. `gzip` is the default and has the **best compression ratio**, but we suggest `snappy` for its faster decompression rate, which results in **better query speeds**. This can be configured in `ingester.chunk_encondig`*.

-> *Sources: [Blog](https://grafana.com/blog/2021/02/16/the-essential-config-settings-you-should-use-so-you-wont-drop-logs-in-loki/) & [Webinar](https://grafana.com/go/webinar/logging-with-loki-essential-configuration-settings/?pg=docs-loki&plcmt=footer-resources-2)*



## Loki Alerting
Working with alerts in Loki are not really convenient, because you have to use a tool ([cortex-tool](https://github.com/grafana/cortex-tools)) instead of using Kubernetes CRDs. I hope a stable version of the [Loki-Operator](https://loki-operator.dev/) will be released soon, because the current state is: *This is the Kubernetes Operator for Loki provided by the Grafana Loki SIG operator. This is currently a work in progress and is subject to large scale changes that will break any dependencies. Do not use this in any production environment.*

### Cortextool
Cortextool can be downloaded here: https://github.com/grafana/cortex-tools/releases

>**IMPORTANT**: The filename is the namespace of the alert! The command `rules sync` removes manually created rules (for example rules created by the Grafana GUI)!

#### Commands
-   **Get rules:** `.\cortextool.exe rules print --backend=loki --id=fake --address=https://<LOKI_ADDRESS>/`
-   **Get difference against the currently managed ruleset:** `.\cortextool.exe rules diff --rule-dirs=.\output --backend=loki --id=fake --address=https://<LOKI_ADDRESS>/`
-   **Sync rules:** `.\cortextool.exe rules sync --rule-dirs=.\output --backend=loki --id=fake --address=https://<LOKI_ADDRESS>/`

**Example Rule (File)**
```yaml
groups:
    - name: testruleGroup
      rules:
        - alert: toMuchLogsHeavy
          expr: sum by (namespace,job) (rate({namespace=~".+"}[5m])) > 22
          for: 1m
          labels:
            ns: '{{ $labels.namespace }}'
            job: '{{ $labels.job }}'
          annotations:
            description: The following namespace logs to much {{ $labels.namespace }} with job {{ $labels.job }}.
```

**Example currently managed ruleset:**
```yaml
namespace_heavy:
    - name: testruleGroup
      rules:
        - alert: toMuchLogsHeavy
          expr: sum by (namespace,job) (rate({namespace=~".+"}[5m])) > 22
          for: 1m
          labels:
            job: '{{ $labels.job }}'
            ns: '{{ $labels.namespace }}'
          annotations:
            description: The following namespace logs to much {{ $labels.namespace }} with job {{ $labels.job }}.
namespace_high:
    - name: testruleGroup
      rules:
        - alert: toMuchLogsHigh
          expr: sum by (namespace,job) (rate({namespace=~".+"}[5m])) > 20
          for: 1m
          labels:
            job: '{{ $labels.job }}'
            ns: '{{ $labels.namespace }}'
          annotations:
            description: The following namespace logs to much {{ $labels.namespace }} with job {{ $labels.job }}.
```


### Grafana Managed Rules
![](../zz/images/loki_alerting_grafana_managed.png)



## LogCLI
*[LogCLI](https://grafana.com/docs/loki/latest/tools/logcli/) is the command-line interface to Grafana Loki. It facilitates running [LogQL](https://grafana.com/docs/loki/latest/logql/) queries against a Loki instance.*

### Export Logs
Grafana and the Loki data source has some line count limits that is not useful for exporting a lot of logs. To bypass this limitations you can export the logs directly with LogCLI.
- Download LogCLI: https://github.com/grafana/loki/releases
- Forward Loki Port (only required if Loki is not reachable outside the K8s cluster): `kubectl port-forward svc/loki-read -n loki 3100:3100`
- Start a terminal (git bash) and run: 
  `./logcli.exe query '{namespace="test"}' -o default --limit=1000000 --from="2023-06-08T08:00:00Z" --to="2023-06-08T12:00:00Z" -q -z Local > exported_logs.txt`
-> *If you want the raw logs you can change `-o default` to `-o raw`*

> **Important:** `--from` & `--to` is the timestamp in UTC and not your local timezone. 
> The first timestamp in the logs are in your local timezone and the second timestamp is in the timezone of the log source (pod).



---
## Troubleshooting
### Test Loki Push API with curl
```
curl -v -H "Content-Type: application/json" -XPOST -s "https://<YOUR_LOKI>/loki/api/v1/push" --data-raw '{"streams": [{"stream": {"label_key":"label_value"}, "values": ["1656418266000000000", "Here is my fancy message!"]("1656418266000000000",%20"Here%20is%20my%20fancy%20message!")}]}'
```

### Test Loki by generating logs with a flog deployment
[Flog](https://github.com/mingrammer/flog) is a fake log generator for common log formats such as apache-common, apache error and RFC3164 syslog.
**Example:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: flog-generator
  namespace: loki
  labels:
    app: flog-generator
spec:
  selector:
    matchLabels:
      app: flog-generator
  replicas: 3
  template:
    metadata:
      labels:
        app: flog-generator
    spec:
      containers:
      - name: flog-generator
        imagePullPolicy: Always
        image: mingrammer/flog
        command: ["flog"]
        args:
          - "-f"
          - "json"
          - "-d"
          - "1ms"
          - "-l"
        resources:
          requests:
            cpu: 50m
            memory: 50Mi
          limits:
            cpu: 100m
            memory: 100Mi
```


### Loki Gateway - Nginx: Host not found in resolver
**Error / Issue**
`nginx: [emerg] host not found in resolver "kube-dns.kube-system.svc.cluster.local" in /etc/nginx/nginx.conf:25`

**Cause**
*The Nginx containers cannot contact DNS-Server "kube-dns.kube-system.svc.cluster.local". In my case the issue was that RKE2 renames the service `kube-dns` to `rke2-coredns-rke2-coredns`.*

**Solution**
Because I use [Loki-Simple-Scalable Helm Chart](https://artifacthub.io/packages/helm/grafana/loki-simple-scalable), I have to add following Helm values:
```yaml
global:
  dnsService: rke2-coredns-rke2-coredns #RKE2 config
```



### All my Logs are in JSON instead of Logfmt
**Error / Issue**
Cannot use parser `logfmt` directly after my steam selector, resp. all my Logs looking bad because they are JSON formatted.

**Cause**
*Because I use RKE1 and RKE1 uses Docker as container runtime, the [default Helm values of Promtail](https://github.com/grafana/helm-charts/blob/main/charts/promtail/values.yaml) has the wrong `pipeline_stages` of `- cri: {}`. This means if you run Kubernetes with containerd as the container runtime, for example RKE2, then this issue should not occurs.*  
*Here the same Loki/Promtail configuration first on RKE1 and then on RKE2, with this example query `{job="grafana/grafana-operator"}`:* 

RKE1:  
![](../zz/images/loki_rke1_json.png)

RKE2:  
![](../zz/images/loki_rke2_logfmt.png)

**Workaround**
First parse the JSON, then format the log line and optionally parse the log again with logfmt: `{job="grafana/grafana-operator"} | json | line_format "{{.log}}" | logfmt` **-> This is only a workaround and recommended because of slow performance with multiple parsing!**

**Solution**
If you are using a Kubernetes distribution that uses Docker as container runtime, then change the `pipeline_stages` of Promtail to `- docker: {}`.
In my case I use [Grafana Promtail Helm Chart](https://github.com/grafana/helm-charts/tree/main/charts/promtail) that means to fix this issue you have to add following Helm value:
```yaml
config:
  snippets:
    pipelineStages:
      - docker: {} #This must be set if you are using Kubernetes with Docker as runtime (for example RKE1)
```
*After deploying this solution your Logs should look like the RKE2 example above.*



