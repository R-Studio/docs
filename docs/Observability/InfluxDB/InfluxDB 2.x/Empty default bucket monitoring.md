# Empty default bucket monitoring

![Grafana InfluxDB 2.x OSS Metrics dashboard](attachments/empty-default-bucket-monitoring-oss-metrics.png)

- Maybe you noticed the default InfluxDB 2.x bucket "\_monitoring" is empty. *You can't find any information's about this because there is a lack in the InfluxDB documentation.*
- Or you noticed the Grafana Dashboard (<https://grafana.com/grafana/dashboards/13315>) is not working.

## Cause

This is because your InfluxDB missing a scraper to get this data.

## Solution

- Create a scraper like this:

![InfluxDB Create Scraper dialog with the monitoring bucket as target](attachments/empty-default-bucket-monitoring-scraper.png)
