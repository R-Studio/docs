# Grafana

*Grafana is a multi-platform open source analytics and interactive visualization web application. It can produce charts, graphs, and alerts for the web when connected to supported data sources.*

## Admin

Change admin password by running the following command on your Grafana: `grafana cli admin reset-admin-password <YOUR_DESIRED_PASSWORD>`

-> Unfortunately this change the admin username to (capital letter) `Admin`

## Dashboards
### Data Links

*[Data links](https://grafana.com/docs/grafana/latest/panels-visualizations/configure-data-links/) allow you to link to other panels, dashboards, and external resources and actions let you trigger basic, unauthenticated, API calls.*

Don't hard-code the Grafana URL, dashboard UID, dashboard name and the time range. Here an example which opens the panel (ID=3) and add the content of a data field `Flow UUID` in the template variable `searchregex`:
```
/d/${__dashboard.uid}/${__dashboard}?${__url_time_range}&viewPanel=3&var-searchregex=${__data.fields["Flow UUID"]}
```

If you want to add all of the current dashboard’s variables to the URL, then use `${__all_variables}`.


## Grafana Operator

*The [Grafana Operator](https://github.com/grafana-operator/grafana-operator) can provision and manage Grafana Instances, Dashboards, Datasources and notification channels. Based on the [Operator-SDK](https://sdk.operatorframework.io/).*

The following Grafana resources are supported (CRDs):

- Grafana
- GrafanaDashboard
- GrafanaDatasource
- GrafanaNotificationChannel
- GrafanaFolders

> **NOTE:** Unfortunately there aren't CRDs for AlertRule, AlertGroup, ContactPoint and NotificationPolicy right now. More in the [GitHub Feature request](https://github.com/grafana-operator/grafana-operator/issues/840)



### GrafanaDashboard (import a Dashboard)

**Checklist**

- Export Dashboard (Export for sharing externally = enabled)
- Make sure name and labels are not hard coded to environments
- If you don't have a Grafana template variable for the data source, add data source overwrite in the `spec` section to your GrafanaDashboard resource:
    ```yaml
    ...  
      datasources:
        - inputName: "DS_PROMETHEUS"
          datasourceName: "Prometheus"
    ```
- If your dashboard has a template variable for the data source, overwrite your variable in the same way as a data source (*If you do not do this, then the Grafana Operator will unfortunately hard code the data source in all panels and your Grafana template variable is for nothing.*):
    ```yaml
    ...  
      datasources:
        - inputName: "DS_PROMETHEUS"
          datasourceName: "${your_variable}"
    ```



### Authentication
#### LDAP
In my case I use FreeIPA for LDAP authentication.

**Grafana-Operator values:**
```yaml
grafana:
  config:
    auth.ldap:
      enabled: true
      config_file: /etc/grafana-configmaps/ldap-config/ldap.toml
      allow_sign_up: true
  configMaps:
    - ldap-config
  envFrom:
    - secretRef:
        name: grafana-secrets
```

**Own Helm Chart that deploys a `ConfigMap` and `Serets`:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: ldap-config
data:
  ldap.toml: |
    [[servers]]
    host = "freeipa.<YOUR_DOMAIN>"
    port = 636
    use_ssl = true
    start_tls = false
    ssl_skip_verify = true
    bind_dn = "uid=${BINDUSER},cn=users,cn=accounts,dc=<YOUR_DOMAIN>,dc=<YOUR_TLD>"
    bind_password = "${BINDPW}"
    search_filter = "(uid=%s)"
    search_base_dns = ["cn=users,cn=accounts,dc=<YOUR_DOMAIN>,dc=<YOUR_TLD>"]
    group_search_base_dns = ["cn=groups,cn=accounts,dc=<YOUR_DOMAIN>,dc=<YOUR_TLD>"]
    [servers.attributes]
    name = "givenName"
    surname = "sn"
    username = "uid"
    member_of = "memberOf"
    email =  "mail"
    [[servers.group_mappings]]
    group_dn = "cn=<FREEIPA_GROUP>,cn=groups,cn=accounts,dc=<YOUR_DOMAIN>,dc=<YOUR_TLD>"
    org_role = "Admin"
    grafana_admin = true # Available in Grafana v5.3 and above
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: grafana-secrets
stringData:
  BINDUSER: {{ .Values.bind.user }}
  BINDPW: {{ .Values.bind.pw }}
```

To install your own Helm Chart, you have to add the following values: `--set bind.user=<LDAP_BIND_USER> --set bind.pw=<LDAP_BIND_PASSWORD>`  
*Because I don't want the LDAP credentials in my Git repo, I added these values with `--set` (coming from GitLab variables).*



#### OAuth with KeyCloak
**Configure KeyCloak**

- Add a new `client` in your realm:
    Client ID: grafana
    Name: grafana
    Root URL: https://<GRAFANA_URL>
    Valid redirect URIs: https://<GRAFANA_URL>/login/generic_oauth
    Client authentication: *checked*
- Copy the `client secret`

**Own Helm Chart that deploys `Serets`:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: grafana-secrets
stringData:
  #GF_AUTH_GENERIC_OAUTH_ALLOW_ASSIGN_GRAFANA_ADMIN: "true"
  GF_AUTH_GENERIC_OAUTH_ALLOW_SIGN_UP: "true"
  GF_AUTH_GENERIC_OAUTH_ENABLED: "true"
  GF_AUTH_GENERIC_OAUTH_NAME: KeyCloak
  GF_AUTH_GENERIC_OAUTH_SCOPES: openid profile email
  GF_AUTH_GENERIC_OAUTH_TOKEN_URL: https://<KEYCLOAK_URL>/realms/<REALM>/protocol/openid-connect/token
  GF_AUTH_GENERIC_OAUTH_AUTH_URL: https://<KEYCLOAK_URL>/realms/<REALM>/protocol/openid-connect/auth
  GF_AUTH_GENERIC_OAUTH_API_URL: https://<KEYCLOAK_URL>/realms/<REALM>/protocol/openid-connect/userinfo
  GF_AUTH_GENERIC_OAUTH_CLIENT_ID: grafana
  GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET: {{ .Values.grafana.oauth.clientsecret }}
  #GF_AUTH_GENERIC_OAUTH_ROLE_ATTRIBUTE_PATH: contains(groups[*], '<KEYCLOAK_GROUP>') && 'GrafanaAdmin' || Viewer
```
To install your own Helm Chart, you have to add the following values: `--set grafana.oauth.clientsecret=<KEYCLOAK_CLIENT_SECRET>`  
*Because I don't want the client secret in my Git repo, I added these values with `--set` (coming from GitLab variables).*

---

## Troubleshooting
### Cannot delete provisioned GrafanaDataSource
**Cause:** Unknown

**Workaround:**

- To delete the datasource from the Grafana database, add the following content to the configmap "grafana-datasources":
```yaml
data:
  grafana_loki.yaml: |
    apiVersion: 1
    deleteDatasources:
    - name: "loki"
      orgId: 1
```
  