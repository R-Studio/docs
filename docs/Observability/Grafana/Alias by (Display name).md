# Alias by (Display name)

![Grafana panel with InfluxQL query and ALIAS BY option](attachments/alias-by-display-name-influxql-alias-by.png)

*Grafana Example with InfluxQL*

If you use a **InfluxDB datasource with Query Language = InfluxQL**, in a Grafana panel there was an option **ALIAS BY**.

This option is missing when you use a InfluxDB datasource with Query Language = Flux!

In this article I show you how you can change the naming like with *ALIAS BY*.

In the following examples we want following naming schema (like the image to the right): **&lt;Description> - &lt;Hostname>: &lt;VMName>**

- **Description** = Hardcoded description of the measurement "CPU Load Total"
- **Hostname** = InfluxDB Tag "host"
- **VMName** = InfluxDB Tag "VMName"

## Change naming with the "Standard options"

With the new panels from Grafana, there is new [standard option](https://grafana.com/docs/grafana/latest/panels/standard-options/) called **Display name**. Now this option can use variables.

To reach the example from the image you can use following variables in the field **Display name**:

**CPU Load Total - ${\_\_field.labels.host}: ${\_\_field.labels.VMName}**

![Grafana standard option Display name with label variables](attachments/alias-by-display-name-display-name-option.png)

## NOT RECOMMENDED - Change naming like *ALIAS BY* with map() & group()

**This example is not recommended because of performance reasons! (Tested with > 170'000 rows: 1.4s vs. 17.2s)**

```flux
..<YOUR_FLUX_QUERY>..
  |> map(fn: (r) => ({ r with 
    display_name: "CPU Load Total - " + r.host + ": " + r.VMName
  }))
  |> group(columns: ["display_name"])
  |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
```

### Similar Query from image but in Flux

```flux
from(bucket: "telegraf")
  |> range(start: v.timeRangeStart, stop:v.timeRangeStop)
  |> filter(fn: (r) =>
    r._measurement == "hyperv_virtual_processor" and
    r._field == "Percent_Total_Run_Time_mean" and
    r.VMName == "TestRHE01"
  ) 
  |> map(fn: (r) => ({ r with 
    display_name: "CPU Load Total - " + r.host + ": " + r.VMName
  }))
  |> group(columns: ["display_name"])
  |> aggregateWindow(every: v.windowPeriod, fn: mean, createEmpty: false)
```
