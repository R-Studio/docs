# Alertmanager

## Testing
## Render Alert against Alertmanager Template

```bash
# Extract an alert from Alertmanager
curl -sG http://localhost:9093/api/v2/alerts --data-urlencode 'filter=<ALERT_LABEL_TO_FILTER>="<ALERT_LABEL_VALUE>"' \
| jq '
  def common($xs):
    ($xs[0] // {})
    | with_entries(select(.key as $k | .value as $v | all($xs[]; .[$k] == $v)));

  map({
    status: "firing",
    labels, annotations, startsAt, endsAt, generatorURL, fingerprint
  }) as $alerts
  | {
      receiver: "test",
      status: (if any($alerts[]; .status == "firing") then "firing" else "resolved" end),
      alerts: $alerts,
      groupLabels: {},
      commonLabels: common($alerts | map(.labels)),
      commonAnnotations: common($alerts | map(.annotations)),
      externalURL: "http://localhost:9093"
    }' > alert.json

# Render the alert against an Alertmanager template (inline)
amtool template render --template.data="alert.json" --template.glob='/dev/null' --template.text='<YOUR ALERTMANGER TEMPLATE>'
```

## Receivers 

### Logger (for Debugging)

Alertmanager receiver:
```yaml
...
      - name: webhook_logger
        msteams_configs:
          - webhook_url: "http://alertmanager-webhook-logger.temp.svc.cluster.local:8000/alerts"
            send_resolved: true
```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: alertmanager-webhook-logger
spec:
  replicas: 1
  selector:
    matchLabels:
      app: alertmanager-webhook-logger
  template:
    metadata:
      labels:
        app: alertmanager-webhook-logger
    spec:
      containers:
      - name: alertmanager-webhook-logger
        image: ghcr.io/multani/alertmanager-webhook-logger
        ports:
        - containerPort: 8000

---
apiVersion: v1
kind: Service
metadata:
  name: alertmanager-webhook-logger
spec:
  selector:
    app: alertmanager-webhook-logger
  ports:
  - protocol: TCP
    port: 8000
    targetPort: 8000
  type: ClusterIP
```


### Google Chart / Space

Unfortunately Google's Chat webhooks are not compatible with Alertmanager's webhooks. But there is a community project called [calert](https://github.com/mr-karan/calert) that makes this possible. 

> **NOTE:** If you use *calert* the Alertmanager's receiver have to be named as the Google Chat name.