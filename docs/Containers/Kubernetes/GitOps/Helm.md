# Helm
_Helm helps you manage [Kubernetes](../index.md) applications — Helm Charts help you define, install, and upgrade even the most complex [Kubernetes](../index.md) application. Helm has over 60 available functions. Some of them are defined by the [Go template language](https://godoc.org/text/template) itself. Most of the others are part of the [Sprig template library](https://masterminds.github.io/sprig/)._


Get Helm Default Values (example for project "prometheus-community/kube-prometheus-stack"):

`helm show values prometheus-community/kube-prometheus-stack`

Testing Helm Chart (only local)

`helm template <RELEASE_NAME> .\<HELM-CHART_ROOT_LOCATION> -f <VALUES_FILE>.yaml`

Upgrade & Installing Helm Chart

`helm upgrade --install <RELEASE_NAME> -n <NAMESPACE> .\<HELM-CHART_ROOT_LOCATION>`

List Helm release 

`helm list --namespace test-ns1 `

Uninstall Helm release

`helm uninstall <RELEASE_NAME> -n <NAMESPACE>`


## Templates
### Accessing a JSON-File
The function to accessing a JSON-File inside a template (yaml) is **.Files.Get** and with indent you define how many whitespaces helm uses.

> **Important:** You have to write _{{ .Files.Get...}}_ at the very beginning of the line!

**Example:**
```yaml
 ...
  json: |-
{{ .Files.Get "<YOUR_JSON_FILE>.json" | indent 4 }}
```


### Escaping Curly Braces
In some cases you have to escape curly braces (`{{` and `}}`) inside Helm templates, for example if you want to deploy a `PrometheusRule` as a Helm template with defined variables in it. To escape the curly braces you have to add two curly braces and a back tick:
```yaml
# Example (not escaped)
{{ $labels.<LABEL> }}

# Example (escaped)
{{`{{ $labels.<LABEL> }}`}}
```


### Arrays
Helm Rendering of values from values.yaml to template.yaml:
```yaml
# values.yaml
sites:
  - dataprovider: abcd
  - dataprovider: xyzx
```

```yaml
# template.yaml
sites: {{ toYaml .Values.sites | nindent 2 }}
```



### Range (foreach)
The *range* function is like a foreach function inside your Helm templates. 

#### Example: Basic
In the following example we create a DaemonSet foreach Pre-Pull image defined in the Helm values *values.yaml*.

**Helm Template (daemonset.yaml)**
```yaml
{{- range .Values.prePullImages }}
---
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: {{ .containerName }}
spec:
  selector:
    matchLabels:
      name: {{ .containerName }}
  template:
    metadata:
      labels:
        name: {{ .containerName }}
    spec:
      containers:
      - name: {{ .containerName }}
        image: {{ .image }}
        imagePullPolicy: Always
        command: ["sleep", "3600"]
        resources:
          limits:
            cpu: 30m
            memory: 20Mi
          requests:
            cpu: 5m
            memory: 10Mi
{{- end }}
```

**Helm Values (values.yaml)**
```yaml
prePullImages:
  - containerName: <IMAGE_NAME>
    image: <IMAGE>
```


#### Example: Range with Filenames and Content
I have a folder *dashboards* that contains multiple Grafana Dashboards (JSON-Files). Because I use the Grafana-Operator I have a new CRD for kind *GrafanaDashboard*.

**What I want:** A Helm template that generates foreach dashboard (JSON-File) a Kubernetes resource from kind *GrafanaDashboard*. So that I no longer have to change the Helm template when I create a new dashboard.
```yaml
{{ range $path, $bytes := .Files.Glob "dashboards/*" }}
---
apiVersion: integreatly.org/v1alpha1
kind: GrafanaDashboard 
metadata:
  name: {{ base $path }}
  labels:
    app: grafana
spec:
  customFolderName: "<FOLDER_NAME>"
  json: |-
{{ $.Files.Get $path | indent 4}}
{{ end }}
```

`.Files.Glob` = returns the names of all files matching pattern or nil if there is no matching file. Glob ignores directories.



#### Use a Helm Value outside the "range" (root value)
To use a Helm value outside the range for example from the root values you have to use "$" before the values path like this:

`{{ $.Values.<YOUR_VALUENAME_AT_ROOT_PATH> }}`


### If
#### Example: If boolean true then add Key & Value in Template
**What I want:** If I add for example `isDefault: true` in my values file, then it should add in the rendered template (only if isDefault = true). To reach this, add following in your Helm template:
```yaml
{{ if .Values.<YAML_PATH>.isDefault }} 
isDefault: true 
{{- end }}
```


#### Example: If namespaces exists (lookup())
**What I want:** If the namespace "minio" exists, deploy my MinIO Dashboard (deploys a resource with kind GrafanaDashboard). To make this working I need the Helm function lookup()

*The `lookup` function can be used to look up resources in a running cluster. The synopsis of the lookup function is `lookup apiVersion, kind, namespace, name -> resource or resource list`.*:
```yaml
## All Dashboards in helm/dashboards/specificDeployment, they will be only imported if Helm lookup is true. (because you want only import Dashboards of apps you have installed.)
# If namespace "minio" exists the following GrafanaDashboard will be imported:
{{- if (lookup "v1" "Namespace" "" "test") }}
---
apiVersion: integreatly.org/v1alpha1
kind: GrafanaDashboard 
metadata:
  name: minio-monitoring.json
  labels:
    app: grafana
spec:
  customFolderName: "Kubernetes"
  json: |-
{{ .Files.Get "dashboards/specificDeployment/minio-monitoring.json" | indent 4}}
{{- end }}
```



### Trigger Pod redeployment on ConfigMap change
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  labels:
    app: {{ .Release.Name }}
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  serviceName: {{ .Release.Name }}
  updateStrategy:
    type: RollingUpdate
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      annotations:
        # tigger a deployment on config changes
        checksum/configmap: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
...
```


### Render Helm Chart that uses `Capabilities` lookup
For example one of your Helm templates uses a `Capabilities.APIVersions` lookup like the example below:
```yaml
{{- if .Capabilities.APIVersions.Has "autoscaling.k8s.io/v1" }}
---
apiVersion: "autoscaling.k8s.io/v1"
kind: VerticalPodAutoscaler
metadata:
  name: vpa-{{ .Release.Name }}
  labels:
    deployedBy: vpa-{{ .Release.Name }}-helm-release
spec:
  targetRef:
    apiVersion: "apps/v1"
    kind: StatefulSet
    name: {{ .Release.Name }}
  updatePolicy:
    updateMode: "Auto"
  resourcePolicy:
    containerPolicies:
      - containerName: '*'
        minAllowed:
          cpu: 10m
          memory: 50Mi
        maxAllowed:
          cpu: 3
          memory: 2Gi
        controlledResources: 
          - cpu
          - memory
        controlledValues: "RequestsAndLimits"
{{- end }}
```

To render `helm template` a Helm chart with such lookups, you can set "emulate" the API capability by using `--api-versions="autoscaling.k8s.io/v1"` in your `helm template` command.


## Set argument
### Multiline String
Example of a multi line string in a Helm `values.yaml` file:
```yaml
users:
  - name: user
    password: user123
    policy: readonly
  - name: admin
    password: admin123
    policy: admin
```

To use the same values with the `--set` argument you can use it like following example:
```
--set users[0].name=user,users[0].password=user123,users[0].policy=readonly
--set users[1].name=admin,users[1].password=admin123,users[1].policy=admin
```



## Encrypted value files
***[Helm-secrets](https://github.com/jkroepke/helm-secrets)** is a Helm plugin for decrypt encrypted Helm **value files** on the fly. It uses SOPS to encrypt/decrypt files and is compatible with ArgoCD.*

**Install the Helm plugin:** `helm plugin install https://github.com/jkroepke/helm-secrets`
  -> If you are using Windows, run the following command after installation: `helm secrets patch windows` 

More information's about how to encrypt a values file with SOPS: [Encryption & Decryption](../../../Security/Encryption%20&%20Decryption.md)

After you encrypted a values file with SOPS you can use the plugin like this

`helm secrets template test . -f values_enc.yaml`

or like this

`helm template test . -f secrets://values_enc.yaml`

---

## Troubleshooting
### Error: UPGRADE FAILED: rendered manifests contain a resource that already exists
**Error**
```
UPGRADE FAILED: rendered manifests contain a resource that already exists. Unable to continue with update: ConfigMap "<CONFIGMAP_NAME>" in namespace "<NAMESPACE>" exists and cannot be imported into the current release: invalid ownership metadata; label validation error: missing key "app.kubernetes.io/managed-by": must be set to "Helm"; annotation validation error: missing key "meta.helm.sh/release-name": must be set to "..."; annotation validation error: missing key "meta.helm.sh/release-namespace": must be set to "..."
```

**Cause**

*This error occurs because you already have manually deployed a resource with the same name (in this example a "ConfigMap") and you are trying to redeploy this with Helm again. Helm cannot override the ConfigMap because it was not deployed with Helm.*

**Solution**

Remove the resource, in this example the ConfigMap, and redeploy with Helm.



### Error: Helm Release stuck in "Pending-Upgrade"
**Cause**

*Unfortunately unknown.*

**Workaround**

To work around without deleting the Helm release, perform a `helm rollback`:

- Get history of your Helm release: `helm history <HELM_RELEASE> -n <NAMESPACE>`
- Rollback: `helm rollback <HELM_RELEASE> <REVESION_NUMBER> -n <NAMESPACE>`


### Helm Upgrade fails with "http: request body too large"
**Error**
```text
Error: create: failed to create: an error on the server ("error trying to reach service: http: request body too large") has prevented the request from succeeding (post secrets)
```

**Cause**

*In my example I tried to install the `rancher-monitoring-crd` Helm chart.*

*This error occurs because the `rancher-monitoring-crd` Helm chart contains very large Custom Resource Definitions (CRDs), and Kubernetes API server has a default request body size limit that's being exceeded when Helm tries to store the release as a Secret.*

**Workaround**

Set the Helm storage driver to ConfigMap because a ConfigMap have a higher size limit than Secrets:

```bash
export HELM_DRIVER=configmap
```
