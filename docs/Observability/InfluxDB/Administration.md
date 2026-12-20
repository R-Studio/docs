# Administration

## Get InfluxDB size

```bash
cd /var/lib/influxdb
sudo du -sch *
```

## [Monitor InfluxDB](https://docs.influxdata.com/influxdb/v1.8/administration/server_monitoring/)

### Number of points written to the InfluxDB-Instance v1.x

```sql
select derivative(pointReq, 1s) from "_internal"."monitor"."write"
```
