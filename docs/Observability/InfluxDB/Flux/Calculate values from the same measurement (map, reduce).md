# Calculate values from the same measurement (map, reduce)

I made a thinking mistake and used always *join()* to calculate values with Flux.

If you want to calculate a value from the same measurement, you can use the **map()** or **reduce()** function!

## Additional information's

- In both examples, I want to **group** the results by **VMName** and **vNICName**.
- **Reduce is a lot faster** -> The average query-time of **reduce was 1.21s** instead of **11.67s for the "join-query"**.

### Not recommended: Calculate values from the same measurement with "join()"

*You can use the following query for calculation of values in different measurements, but if the values are in the same measurement I recommended you to use the "reduce"-Query below.*

```flux
//define variables
bucket = "<YOUR_BUCKET>"
top = <YOUR_TOP_n_VALUES_YOU_WANT_TO_DISPLAY>

//datastream received bytes
bytes_received = from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == "hyperv_vmnet" and 
    r._field == "Bytes_Received_persec"
  )
  |> group(columns: ["VMName", "vNICName"])
  |> mean()

//datastream sent bytes
bytes_sent = from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == "hyperv_vmnet" and 
    r._field == "Bytes_Sent_persec"
  )
  |> group(columns: ["VMName", "vNICName"])
  |> mean()

//join of the two datastreams
join(
    tables: {Bytes_Received_persec:bytes_received, Bytes_Sent_persec:bytes_sent},
    //because of the mean calculation in the streams above, there is no "_time" instead you have to use "_start" & "_stop" for the join
    on: ["_start", "_stop", "VMName", "vNICName"]
  )
  //calculate the sum of the joined datastreams
  |> map(fn: (r) => ({ r with
    //create a new field
    calculated_Network_Load: 
      if not exists r._value_Bytes_Received_persec or r._value_Bytes_Received_persec == 0.0 then 0.0 //check if the value does not exists
      else if not exists r._value_Bytes_Sent_persec or r._value_Bytes_Sent_persec == 0.0 then 0.0 //check if the value does not exists
      else float(v: r._value_Bytes_Received_persec + r._value_Bytes_Sent_persec) //calculate the network load in percent
  }))
  //select top n VMs with the highest average
  |> highestAverage(n:top, column: "calculated_Network_Load", groupColumns: ["VMName", "vNICName"])
```

### Recommended: Calculate values from the same measurement with map()

```flux
//define variables
bucket = "<YOUR_BUCKET>"
fields = /Bytes_.+_persec/ //Regex that matches both fields
top = <YOUR_TOP_n_VALUES_YOU_WANT_TO_DISPLAY>

from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == "hyperv_vmnet" and 
    r._field =~ fields
  )
  |> mean()
  |> group(columns: ["VMName", "vNICName"])
  //combine the values of both fields with pivot() to make calculation with reduce possible
  |> pivot(rowKey:["_start"], columnKey: ["_field"], valueColumn: "_value")
  //calculate the sum of both fields  
  |> map(fn: (r) => ({ r with
      sum_of_avgs:
        if not exists r.Bytes_Received_persec or r.Bytes_Received_persec == 0.0 then 0.0
        else if not exists r.Bytes_Sent_persecor r.Bytes_Sent_persec== 0.0 then 0.0
        else r.Bytes_Received_persec + r.Bytes_Sent_persec
  }))
  //select top n VMs with the highest average
  |> highestAverage(n:top, column: "sum_of_avgs", groupColumns: ["VMName", "vNICName"])
```

### Calculate values from the same measurement with reduce()

```flux
//define variables
bucket = "<YOUR_BUCKET>"
fields = /Bytes_.+_persec/ //Regex that matches both fields
top = <YOUR_TOP_n_VALUES_YOU_WANT_TO_DISPLAY>

from(bucket: bucket)
  |> range(start: v.timeRangeStart, stop: v.timeRangeStop)
  |> filter(fn: (r) => 
    r._measurement == "hyperv_vmnet" and 
    r._field =~ fields
  )
  |> mean()
  |> group(columns: ["VMName", "vNICName"])
  //combine the values of both fields with pivot() to make calculation with reduce possible
  |> pivot(rowKey:["_start"], columnKey: ["_field"], valueColumn: "_value")
  //calculate the sum of both fields  
  |> reduce(
    fn: (r, accumulator) => ({
      sum_of_avgs: r.Bytes_Received_persec + r.Bytes_Sent_persec,
      received: r.Bytes_Received_persec,
      sent: r.Bytes_Sent_persec
      }),
      identity: {sum_of_avgs: 0.0, received:0.0, sent:0.0}
    )
  //select top n VMs with the highest average
  |> highestAverage(n:top, column: "sum_of_avgs", groupColumns: ["VMName", "vNICName"])
```

-> More information's about reduce(): [InfluxDB: Flux - Aggregation Function reduce()](Aggregation%20Function%20reduce%28%29.md)

*Reduce() documentation: <https://docs.influxdata.com/influxdb/v2.0/reference/flux/stdlib/built-in/transformations/aggregates/reduce/>*

*Join() documentation: <https://docs.influxdata.com/influxdb/v2.0/reference/flux/stdlib/built-in/transformations/join/>*
