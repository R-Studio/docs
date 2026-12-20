# Pie Chart

*Following are two examples to make great **Pie Chart with Grafana** and **InfluxDB Flux**.*

## One Query -> multiple Pie slices (recommended)

![Grafana pie chart with one slice per SLA](attachments/pie-chart-one-query.png)

**This works only with Grafana 8.x or higher!**

### InfluxDB Flux Query

*Create a Grafana Pie chart panel that shows the count of unique hosts per SLA. We named the SLA's (in Influx tag "sla") as precious metals for example "Gold".*

```flux
//define variables
bucket = "<YOUR_BUCKET>"
measurement = "<YOUR_MEASUREMENT>"
field = "<YOUR_FIELD>"
group = "<YOUR_GROUP/YOUR_SLICES>" //in this examples the SLA

from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == measurement and
    r._field == field
  )
  |> last()
  |> group()
  |> unique(column: "host")
  |> group(columns: ["sla"])
  |> count()
  |> rename(columns: {_value: ""}) //remove _value from Pie slice naming
```

**Tipp:** Instead of using the rename at the end of the query above, use Grafanas "Display Name". More information's: [Grafana: Alias by (Display name)](Alias%20by%20(Display%20name).md)

## Multiple Queries -> multiple Pie slices

![Grafana pie chart with Category-1 and Category-2](attachments/pie-chart-multiple-queries.png)

**This works also before Grafana 8.x. Add multiple Queries in the Grafana panel:**

![Grafana panel with multiple queries A and B](attachments/pie-chart-multiple-queries-panel.png)

### InfluxDB Flux A-Query (for Category-1)

```flux
//define variables
bucket = "<YOUR_BUCKET>"
measurement = "<YOUR_MEASUREMENT>"
field = "<YOUR_FIELD>"

from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == measurement and
    r._field == field
  )
  |> last()
  |> group()
  |> keep(columns: ["host"])
  |> distinct(column: "host")
  |> count()
  |> rename(columns: {_value: "Category-1"})
```

### InfluxDB Flux B-Query (for Category-2)

```flux
//define variables
bucket = "<YOUR_BUCKET>"
measurement = "<YOUR_MEASUREMENT>"
field = "<YOUR_FIELD>"

from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == measurement and
    r._field == field
  )
  |> last()
  |> group()
  |> keep(columns: ["host"])
  |> distinct(column: "host")
  |> count()
  |> rename(columns: {_value: "Category-2"})
```
