# Rancher Desktop

## Ingress

To use Ingress in Rancher Desktop without adding manual OS host entries, you can use nip.io for this.  
Example (you always get the IP in the URL back): `<something>.127.0.0.1.nip.io`

## Images
### Transfer Container Images
*You have container images available with `nerdctl images` but there are not accessible in Rancher Desktop (K8s), this is because they are in the `default` namespace instead in namespace `k8s.io`.*

**Transfer a single Image from Namespace `default` to `k8s.io`**
```powershell
## Export Images from Namespace default to file images.tar
nerdctl save -o images.tar <IMAGE1>:<TAG> <IMAGE2>:<TAG> 

## Import exported Images to Namespace k8s.io
nerdctl -n k8s.io load < all-images.tar
```

**Transfer all Images from Namespace `default` to `k8s.io`**
```powershell
## Export all Images from Namespace default to file all-images.tar
nerdctl -n default save -o all-images.tar $(nerdctl -n default image ls --format '{{json .}}' | jq -r 'select(.Repository!="<none>") | if (.Tag=="<none>") then .Repository else (.Repository+":"+.Tag) end')

## Import all exported Images to Namespace k8s.io
## On Windows you have to run the following command in Git Bash, because redirection on Windows works different
nerdctl -n k8s.io load < all-images.tar
```

-> [*More information's*](https://docs.rancherdesktop.io/how-to-guides/transfer-container-images/)

---

## Local Deployment Gists
*This is only for testing purposes.*

### PostgreSQL
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami

helm install postgresql bitnami/postgresql --set global.postgresql.auth.postgresPassword="SecureHallo1234" --set global.postgresql.auth.username="user" --set global.postgresql.auth.password="Hallo1234" --set global.postgresql.auth.database="db" --set global.postgresql.service.ports.postgresql=5432 --create-namespace -n postgres
```


### Confluence
```bash
helm repo add atlassian-data-center https://atlassian.github.io/data-center-helm-charts

# Create namespace & secret for PostgreSQL connection
kubectl create ns confluence
kubectl create secret generic postgres-db --from-literal=username=user --from-literal=password=Hallo1234 -n confluence

# Insall Helm Chart
helm install confluence atlassian-data-center/confluence --set database.type=postgresql --set database.url='jdbc:postgresql://postgresql.postgres:5432/db' --set database.credentials.secretName=postgres-db --version 1.8.1 --create-namespace -n confluence 
```


### Object Storage - MinIO
Helm Chart: https://artifacthub.io/packages/helm/bitnami/minio

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami

helm upgrade --install bitnami bitnami/minio --set auth.rootUser=admin --set auth.rootPassword=password --set mode=standalone --set defaultBuckets=loki --set ingress.enabled=true --set persistence.size=1Gi --set ingress.hostname=fancy.local --create-namespace -n minio
```


### Artifactory
```bash
helm repo add jfrog https://charts.jfrog.io

'
artifactory:  
  license:
    licenseKey: cHJvZHVjdHM6CiAgYXJ0aWZhY3Rvcnk6CiAgICBwcm9kdWN0OiBaWGh3YVhKbGN6b2dNakF5TlMwd09TMHlObFF4TVRvMU9Ub3hObG9LYVdRNklHRTRPRFl4WWpVeUxUQTBPR0V0TkdVeU55MDROamN5TFRjMk9XSXhZVEZrTURjNE5BcHZkMjVsY2pvZ1RYVnpkR1Z5SUVGSENuQnliM0JsY25ScFpYTTZDaUFnZEdWeWJXVmtUR2xqWlc1elpUb2dKMlpoYkhObEp3b2dJSEpsWjJsemRISmhkR2x2Ymt0bGVWUnZhMlZ1T2lCbGVVcG9Za2RqYVU5cFNsTlZla2t4VG1sSmMwbHVValZqUTBrMlNXdHdXRlpEU2prdVpYbEtjV1JIYTJsUGFVbDVUVVJKTVV4VVFUUk1WRWt5VmtSRmVFeFVWVFZNVkVVeVRGUmpkMDlETVdsWldGSjJZVEpXZFV4WVdqVmhiVFV3VG0xS2FrbHBkMmxoV0U1NlNXcHZhV016VW5aamJWVnBURU5LZW1SWFNXbFBhVWswVFVSak1FNHlWbTFOVXpBeFRrUmFiRXhVVVhsTmFtTjBXV3BOTTFsNU1EQmFiVnByVFZSa2JVNTZWVEJPTWxGcFRFTkthR1JYVVdsUGFVcHhXbTFLZGxGRGIybE1RMHA2V1ROQmFVOXBTbmxhVjJSd1l6TlNiR05wU1hOSmJXeG9aRU5KTmsxVVl6Rk9ha2wzVDFSVk1VNXBkMmxhV0doM1NXcHZNRTlVUVRWUFJFRTFUbFJWTWt4RFNteGxTRkZwVDJsS04xaERTbXRhV0VKellqTnNkRnBYTlRCV1NHeDNXbFozYVU5c2QybGpNbFp6V213NWIySXpUakJhVjFKalNXbDRZMGx1V214amJrNXdZakkxWTBscWIzbE1SbmRwWTIxV2JtRllUakJqYlVZd1lWYzVkVk15VmpWWVEwazJXRU5KTkUxRVl6Qk9NbFp0VFZNd01VNUVXbXhNVkZGNVRXcGpkRmxxVFROWmVUQXdXbTFhYTAxVVpHMU9lbFV3VGpKU1kwbHBlR05KYld4cldsYzFNR0ZZVWpWWVEwazJXRU5LYUdOdVVuQmFiVVpxWkVjNWVXVldkMmxNUm5kcFkyMVdibUZZVGpCamJVWXdZVmM1ZFZaSE9YSmFWelZWWlZoQ2JGaERTVFpZUTBwUlVsWktUbEZWTlVaVWJGSmpTVzR3YVdaUkxsWnNSakF6TTBkRFUxQnNTWFJ4VFRCak4xTnRhRlpJTjNGTFpXUnpPVVo2UVMxMmRrTkhWMlZ6UTA0elkyUmZXbGxIUkdSS1dURlBVa2hFVlhkdWIycHZiVFZ3WTNjeFNsTjJNVEo1TW5WNlVYWk5VVkIzT0dKRWNXMWxkRWh5VW1aT1JsTnFZMFkxVVVsaVowdENkVXhmTlVOcWNuTnROaTFFYm05UWVraEVjRVJaVEZCTE5FOXFabEowU1hWWk5scHNUV1YyZGtvd2NtZHVaRjlmYzFoME56bFhNSFJuWVhaWmNIRm5VMWt6UjNwdGJrdHpVamRSZEVoRmRXMTBPVzEwT0RVM0xWRm9WVkY2VGxodlgwZGtUMHBOVjJGcGRsZHpZbWd6ZEhKS1RERkhUR3QwYnpGSE1rRjBVVXN3Wm1SbmVtaFdaVXhLVGxSMWNVMXphWEoyZURkSVYyaG9lRmxUTmxwT2JWOXJUMnR6YUdGUllXUlhaR3BYY3pSblVWZzBTREUwWDJWYWIza3hOM0I0UjFkRFpIQmxMV0l4TjNCUU9WaFlWVUZRYjJ4M1JtbE5WVlpRU2xadlJrcDBaa2cyTFZodlFRcHphV2R1WVhSMWNtVTZJRzUxYkd3S2RISnBZV3c2SUhSeWRXVUtkSGx3WlRvZ1ZGSkpRVXdLZG1Gc2FXUkdjbTl0T2lBeU1ESTFMVEE0TFRJMlZERXhPalU1T2pFMkxqZ3dNbG9LCiAgICBzaWduYXR1cmU6IFJ6cklvNWg3WVZsNnEvcVlERGN0Y1NzSGVNQUNUMld0ZnhveEdiQlRQbmRSbVdUaHU4Z09YZEFMSkxzcFZOT0d3ZzhKVDBRVmhWWmpBZnNLRFl2THR1ZHRDNzI0STNiVXI3VXd3Mng3cit4bzR5MVU3OStnTVBwVTRJL2Zra2d0aXFMZGNhaFhKMTRHdXdNWHRrMFhXcTJxMGZCRGZrVmJkZ09yVXFKWjFta3JRckFUWElGUk1SZlZZZ0JzYjJOZks2N2JPV3A0N2RXaGRVRGZibVlyVXNYbnRGRktYdXBmemorSmN5eXE4Qm9sTXJYNXVMVnNPdkpHa1kyaGh0andvZ0dRK3JLWk9mcUNWSFczMDZNTjQydnJIMmRBTCtMdXRUbVFRZEFXc1YzZWRFeC9mbi8vVmQ5emJrSStSVHVSNDlNNWZrVHpzamg0ZTZUb2lZNjBCQT09CnZlcnNpb246IDEK
  javaOpts:  
    other: -Dartifactory.docker.remote.blob.streaming.enabled=true
  openMetrics:
    enabled: true
postgresql:  
  enabled: true
  postgresqlPassword: Hallo1234!
' | helm upgrade --install artifactory jfrog/artifactory -f - --version 107.55.2 --create-namespace -n <NAMESPACE>
```

### Monitoring
#### Prometheus
```bash
'
pushgateway:
  enabled: false
alertmanager:
  enabled: false
' | helm upgrade --install prometheus --repo https://prometheus-community.github.io/helm-charts prometheus -f - --create-namespace -n <NAMESPACE>
```


#### Silence Operator (GiantSwarm)
*The silence-operator manages [alertmanager](https://github.com/prometheus/alertmanager) [silences](https://prometheus.io/docs/alerting/latest/alertmanager/#silences) ([GitHub](https://github.com/giantswarm/silence-operator/tree/master)).*
```bash
helm repo add wiremind https://wiremind.github.io/wiremind-helm-charts
helm upgrade --install silence-operator-crds wiremind/silence-operator-crds --version 0.0.1

'
image:
  tag: 0.8.0-4994c7a19f02806315d92e481c61bddcc1c59c4c

sync:
  enabled: false
  targetTags:
    - name: "installation"
      value: "rancher-desktop"

operator:
  config:
    server:
      debug: true
    alertmanager:
      service:
        address: "http://prometheus-alertmanager.monitoring:9093"

rbac:
  create: true
' | helm upgrade --install silence-operator wiremind/silence-operator --version 0.0.6 -f - -n silence --create-namespace
```

**Example Silence**
```bash
'
apiVersion: monitoring.giantswarm.io/v1alpha1
kind: Silence
metadata:
  name: rhe-silence
spec:
  targetTags:
  - name: installation
    value: rancher-desktop
  matchers:
  - name: alertname
    value: RHEWatchdog
    isRegex: false
' | kubectl apply -f - -n silence
```


#### Netdata
[Netdata](https://learn.netdata.cloud/docs/installing/kubernetes-helm-chart-reference) is a distributed real-time, health monitoring platform for systems, hardware, containers & applications, collecting metrics.
```bash
helm repo add netdata https://netdata.github.io/helmchart/  
helm upgrade --install netdata netdata/netdata -n netdata --create-namespace
```



### Logging - Loki
Helm Chart: https://artifacthub.io/packages/helm/grafana/loki

```bash
helm repo add grafana https://grafana.github.io/helm-charts

'
loki:
  commonConfig:
    replication_factor: 1
  auth_enabled: false
  storage:
    type: filesystem
singleBinary:
  replicas: 1
' | helm upgrade --install loki grafana/loki -f - --create-namespace -n <NAMESPACE>
```

```bash
curl -G -s  "http://localhost:3100/loki/api/v1/query" --data-urlencode 'query={namespace=~".+"}' | jq
```

```bash
'
gateway:
  replicas: 2
  autoscaling:
    enabled: false
  ingress:
    enabled: true
  resources:
    limits:
      memory: 30Mi
    requests:
      cpu: 5m
      memory: 15Mi

loki:
  auth_enabled: false
  commonConfig:
    path_prefix: /var/loki
    replication_factor: 3
  compactor:
    compaction_interval: 10m
    retention_enabled: true
    retention_delete_delay: 2h
    retention_delete_worker_count: 150
  storage:
    filesystem: null
    type: s3
    bucketNames: 
      admin: loki
      chunks: loki
      ruler: loki
    s3:
      endpoint: minio.minio.svc.cluster.local:9000
      insecure: true
      s3ForcePathStyle: true
      accessKeyId: admin
      secretAccessKey: password
  limits_config:
    retention_period: 30d
    enforce_metric_name: false
    max_cache_freshness_per_query: 10m
    reject_old_samples: true
    reject_old_samples_max_age: 168h
  storage_config:
    boltdb_shipper:
      active_index_directory: /var/loki/index
      cache_location: /var/loki/cache
      cache_ttl: 24h        
      shared_store: s3
  query_scheduler:
    max_outstanding_requests_per_tenant: 1000

write:
  replicas: 3
  autoscaling:
    enabled: false
  persistence:
    storageClass: null
  resources:
    limits:
      memory: 1200Mi
    requests:
      cpu: 35m
      memory: 300Mi

read:
  replicas: 3
  autoscaling:
    enabled: false
  persistence:
    storageClass: null
  resources:
    limits:
      memory: 600Mi
    requests:
      cpu: 50m
      memory: 100Mi

monitoring:
  serviceMonitor:
    enabled: false
    metricsInstance:
      enabled: false
  lokiCanary:
    enabled: false
' | helm upgrade --install loki grafana/loki -f - --create-namespace -n <NAMESPACE>
```


### Grafana

```powershell
@"
adminUser: admin
adminPassword: Hallo1234

grafana.ini:
  server:
    root_url: http://grafana.127.0.0.1.nip.io
  auth:
    signout_redirect_url: "http://authentik.127.0.0.1.nip.io/application/o/grafana/end-session/"
    oauth_auto_login: false
  auth.generic_oauth:
    name: authentik
    enabled: true
    client_id: "<CLIENT_ID>"
    client_secret: "<CLIENT_SECRET>"
    scopes: "openid profile email"
    auth_url: "http://authentik.127.0.0.1.nip.io/application/o/authorize/"
    token_url: "http://authentik-server.authentik.svc/application/o/token/"
    api_url: "http://authentik-server.authentik.svc/application/o/userinfo/"
    role_attribute_path: contains(groups, 'Grafana Admins') && 'Admin' || contains(groups, 'Grafana Editors') && 'Editor' || 'Viewer'
assertNoLeakedSecrets: false

env:
  GF_DIAGNOSTICS_TRACING_ENABLED: "true"
  GF_DIAGNOSTICS_TRACING_FILE: /var/lib/grafana/temp/trace.out

extraVolumeMounts:
  - name: temp
    mountPath: /var/lib/grafana/temp
    readOnly: false

extraContainers: |
  - name: go
    image: golang:latest
    command:
      - /bin/bash
      - -c
      - sleep 300000
    volumeMounts:
      - mountPath: /var/lib/grafana/temp
        name: temp
extraVolumes:
  - name: temp
    emptyDir:
      size: 1Gi

ingress:
  enabled: true
  hosts:
    - grafana.127.0.0.1.nip.io
"@ | helm upgrade --install grafana grafana/grafana -f - --create-namespace -n <NAMESPACE>
```


### Authentik

```powershell
@"
authentik:
  secret_key: "PleaseGenerateASecureKey"
  bootstrap_token: Hallo1234
  bootstrap_password: Hallo1234
  error_reporting:
    enabled: false
  postgresql:
    password: "ThisIsNotASecurePassword"

server:
  ingress:
    ingressClassName: traefik
    enabled: true
    hosts:
      - authentik.127.0.0.1.nip.io

postgresql:
  enabled: true
  auth:
    password: "ThisIsNotASecurePassword"

redis:
  enabled: true

#blueprints:
#  secrets:
#    - authentik-blueprint-grafana-oauth2
"@ | 
```


### Authelia

```powershell
# Create two users
@'
apiVersion: v1
kind: Secret
metadata:
  name: users
type: Opaque
stringData:
  users.yaml: |
    users:
      user:
        displayname: User Muster
        password: $argon2id$v=19$m=65536,t=3,p=4$fQHnEbhrAYjGO1lQUl2JKg$oPeJIclqeaozBzHsji2G68mYeqomyDyRGMQT9l0g+io   # Hallo1234
        email: user@example.com
        groups: [ editor ]
      administrator:
        displayname: Administrator Fancy
        password: $argon2id$v=19$m=65536,t=3,p=4$fQHnEbhrAYjGO1lQUl2JKg$oPeJIclqeaozBzHsji2G68mYeqomyDyRGMQT9l0g+io   # Hallo1234
        email: administrator@example.com
        groups: [ admin, dev ] 
'@ | kubectl apply -f - -n <NAMESPACE>

# Deploy and configure Authelia
@'
configMap:
  theme: dark
  session:
    cookies: [ { domain: authelia.127.0.0.1.nip.io } ]
  storage:
    local: 
      enabled: false
    postgres:
      enabled: true
      deploy: true
      address: 'tcp://authelia-postgresql:5432'
      database: authelia
      username: authelia
      password:
        value: 'authelia'
  notifier:
    filesystem: { enabled: true }
  authentication_backend:
    file: { enabled: true, path: /config/users.yaml }
  identity_providers:
    oidc:
      enabled: true
      claims_policies:
        legacy:
          id_token: [ email, email_verified, alt_emails, name, preferred_username, groups ]
        grafana:
          id_token: ['email', 'name', 'groups', 'preferred_username']
      jwks:
        - key_id: default
          algorithm: RS256
          use: sig
          key:
            value: |
              -----BEGIN PRIVATE KEY-----  
              MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQCiU/jVBKA7BGyU  
              RnZH43mWNbdVvntsE8wzHUXe3MI5GtOP9EmcpQGj2/c7/aMgITPQ1f7tzmvafhYh  
              vjtBaU+7+5aHnb8DHBy/jRI942x/CKObSwYc9I7hrzkhn8uMtYnUuR2SiILxhixk  
              e6tl5g/WQ0nhsmeiNwYHnKegLmqSy1OoEdc5mCgRC6y7Nx1MvuIoF2NfGuxNdJDX  
              fi/LZRfCRPjI+DnSAKq3N6oU3hI0KKPntK8lZXl+DDdNyIgcD3Wa4FGX94b+nzBd  
              uOhQnOpPwx/5futRHCufuNZkoBTe9+bjc/Jbt7rSsZyUiollty1vbeKx7mFvLgVi  
              rJwimtejAgMBAAECggEAHbbKU0/79qGqMIAvcZxZqt3dV/Q8yn1bQTYIDrIRWXuo  
              I28/tE1eHf0LZi9ZF24MeptZhXVmN8Ih0f5tAV3CKzJ0DRIan3qbZpLvtmV1fFF8  
              BVa34UABEZ3OEvIZxAGNH+Pc3nBfq894O9KJfuccmgeKNCbAoqh40Zbi9kbY2lLU  
              CqBygoxgYt5a3q/6YJvl6N7UaO1Mi0Sk9t8Dds8BbBwFa07Q0wibl+rqzlFL1Vl0  
              x6aG4Fzpoy7OmT3a3Qw0wWKaMuQnjBmTiCwjaKeahnCGVkMVHI0Zol7Uy1oyPuTu  
              YYUsq5E7+10a9BctysV2FSFl+2J+RuH/diXqSHDNQQKBgQDZ8MGtYRSSjmjWrPK4  
              vnvTzCGxOs9XK2CrWA17AL3s1S7IefHxTwNeJKdiY0hD4F879+v1NCcs35+PKstL  
              vPL2hgUCWmFKTsLKA0SutFXPb+85HzyO0ouublARCmUC4etvYUtfeFd/5bJ9Z8he  
              7dIBH5qtG+AGQeitvcJ5fdBd4wKBgQC+rQGhh1yxrxeGxIgUmu6HmteiFApsPr5P  
              KQlv26PSt3NuaRM7yS08V95xLDtrRtEYnYC8nLYRSvd0NLD8wqirZCAguHEbh9CK  
              +jV+5MzLIKKJl7Pu4YLsfXbUhV5thcc0E5NihxAhj8XZrar7o8ZMQVNBQ3Y70i1W  
              s7+LBMDLQQKBgGf71BzKNgubAPB0gjadQ+2Q9v5dpfHcU3pNP9lRSE0IhhLHBCXz  
              YhL4ABkUb7VbB3VQW/eZU5u4cqPXcjoHxBDVbuxpfQP8QjoqhwmoJ00bBhPGEJnA  
              YT7viSooQHu4mSGCVXkOrQjr6lalPtf0Nn+suZsgsqmppr/Gy1Q2MEWrAoGBALyJ  
              kQ1JLUy8VsT5W50UPTt0zjcDHfM+bysS5rPmOCzJHKhV2aDKIaKDN/4rwG0ozuRK  
              CNt3EUg0Gk6bM04apHEkRehUt/KC7qAdG/xm/GD12gG3MUHJVo3E2VT2sxIUr448  
              tQU9i6PD59x/rou3uwH3rfzgWe54uj/66DDr+D6BAoGAG3uZaC2Mzz07uthH1tKt  
              U70XAClY3DTMMCGowBx5Nf4lM4PCydd6tkLzp8whkDMkRqKJ1IX6uQzuCX7OWS98  
              oK6YmYqE7C6DMpHoQV9VzgoLPmW/xHqKNrArSuyJumwyDKPG//i3cISsQD9fvOMg  
              NulNocIWpy4v8qvpIm2SDbI=  
              -----END PRIVATE KEY-----
      cors:
        endpoints: [ userinfo, authorization, token, revocation, introspection ]
        allowed_origins_from_client_redirect_uris: true 
      clients:
      - client_id: 'grafana'
        claims_policy: 'grafana'
        client_name: 'Grafana'
        # The following encrypted client secret has the value: insecure_secret
        client_secret: '$pbkdf2-sha512$310000$c8p78n7pUMln0jzvd4aK4Q$JNRBzwAo0ek5qKn50cFzzvE9RXV88h1wJn5KGiHrD0YKtZaR/nCb2CJPOsKaPK0hjf.9yHxzQGZziziccp6Yng'
        public: false
        consent_mode: 'implicit'
        authorization_policy: 'one_factor'
        require_pkce: true
        pkce_challenge_method: 'S256'
        redirect_uris:
          - 'https://grafana.127.0.0.1.nip.io/login/generic_oauth'
        scopes:
          - 'openid'
          - 'profile'
          - 'groups'
          - 'email'
        response_types:
          - 'code'
        grant_types:
          - 'authorization_code'
          - 'refresh_token'
        access_token_signed_response_alg: 'none'
        userinfo_signed_response_alg: 'none'
        token_endpoint_auth_method: 'client_secret_basic'

pod:
  replicas: 2
  kind: Deployment
  extraVolumeMounts:
    - name: users
      mountPath: /config/users.yaml
      subPath: users.yaml
  extraVolumes:
    - name: users
      secret: { secretName: users }

postgresql:
  primary:
    persistence:
      enabled: true
  image:
    registry: docker.io
    repository: bitnamilegacy/postgresql
    tag: 17.6.0-debian-12-r4
  auth:
    existingSecret: authelia
    username: authelia
    secretKeys:
      adminPasswordKey: storage.postgres.password.txt
      userPasswordKey: storage.postgres.password.txt
      replicationPasswordKey: storage.postgres.password.txt

ingress:
  enabled: true
  className: 'traefik'
'@ | helm upgrade --install authelia authelia/authelia --namespace authelia-new --create-namespace -f -
```

Example Grafana configuration (`grafana.ini`) for Authelia:

```toml
[analytics]
check_for_updates = false

[log]
mode = console
level = debug

[server]
domain = grafana.127.0.0.1.nip.io
root_url = https://grafana.127.0.0.1.nip.io

[auth]
oauth_auto_login = false

[auth.generic_oauth]
enabled = true
name = Authelia
icon = signin
client_id = grafana
client_secret = insecure_secret
scopes = openid profile email groups
empty_scopes = false
auth_url = https://authelia.127.0.0.1.nip.io/api/oidc/authorization
token_url = http://authelia.authelia.svc/api/oidc/token
api_url = http://authelia.authelia.svc/api/oidc/userinfo
login_attribute_path = preferred_username
groups_attribute_path = groups
name_attribute_path = name
use_pkce = true
use_refresh_token = true
role_attribute_path = contains(groups[*], 'admin') && 'Admin' || contains(groups[*], 'editor') && 'Editor' || 'Viewer'
```



`kubectl debug -it loki-0 -n loki --image=curlimages/curl --target single-binary -- sh`


