# Distinct() vs. Unique()

*Because I was confused several times about which function is the right one (distinct() or unique()) I write this site.*

Long Story Short - The only difference between distinct() and unique(): **Distinct() removes all other columns then the specified column, unique() does not do this.**

## Base Data

All the the examples from this site are based from the following data:

![Distinct vs unique base table](attachments/distinct-vs-unique-base-table.png)

### Flux query to generate this data

```flux
import "array"

var = [
  {_time: time(v: "2021-12-10T00:01:00Z"), host: "HOST01", _field: "cpu_usage", _value: 37},
  {_time: time(v: "2021-12-10T00:02:00Z"), host: "HOST02", _field: "cpu_usage", _value: 72},
  {_time: time(v: "2021-12-10T00:03:00Z"), host: "HOST03", _field: "cpu_usage", _value: 88},
  {_time: time(v: "2021-12-10T00:04:00Z"), host: "HOST03", _field: "cpu_usage", _value: 11},
  {_time: time(v: "2021-12-10T00:05:00Z"), host: "HOST01", _field: "cpu_usage", _value: 37},
  {_time: time(v: "2021-12-10T00:06:00Z"), host: "HOST02", _field: "cpu_usage", _value: 90},
  {_time: time(v: "2021-12-10T00:07:00Z"), host: "HOST04", _field: "cpu_usage", _value: 90},
  {_time: time(v: "2021-12-10T00:08:00Z"), host: "HOST03", _field: "cpu_usage", _value: 77},
  {_time: time(v: "2021-12-10T00:09:00Z"), host: "HOST05", _field: "cpu_usage", _value: 57},
  {_time: time(v: "2021-12-10T00:10:00Z"), host: "HOST01", _field: "cpu_usage", _value: 13}
]

array.from(rows: var)
```

## Distinct()

*The distinct() function **returns the unique values for a given column**. Null is considered its own distinct value if it is present.*

*The \_value of each output record is set to **only the specified column**. This means **all other columns will be removed**. Distinct() is a selector function.*

*The function distinct() by default uses the column `_value`.*

*For example I use distinct() mainly for **Grafana template variables**.*

Function documentation: <https://docs.influxdata.com/flux/v0.x/stdlib/universe/distinct/>

### Example 1 - without parameter

So if you use distinct() without parameter like following query:

```flux
..
array.from(rows: var)
  |> distinct()
```

**Output**

![Distinct vs unique distinct without parameter](attachments/distinct-vs-unique-distinct-without-parameter.png)

This means following rows will be removed:

![Distinct vs unique base table after distinct without parameter](attachments/distinct-vs-unique-base-table-after-distinct-without-parameter.png)

### Example 2 - with parameter "host"

So if you use distinct() with parameter like following query:

```flux
..
array.from(rows: var)
  |> distinct(column: "host)
```

**Output**

![Distinct vs unique distinct with parameter](attachments/distinct-vs-unique-distinct-with-parameter.png)

This means following rows will be removed:

![Distinct vs unique base table after distinct with parameter](attachments/distinct-vs-unique-base-table-after-distinct-with-parameter.png)

## Unique()

*The unique() function returns **all records containing unique values in a specified column. Group keys, record columns, and values are not modified**. Unique() is a selector function.*

*Important to know: If unique() finds multiple times the same value in the specified column, then **it selects the first/oldest data**.* *The function unique() by default uses the column `_value`.*

*For example I use unique() mainly for tables that I have to **deduplicate on a specified column**.*

Function documentation: <https://docs.influxdata.com/flux/v0.x/stdlib/universe/unique/>

### Example 1 - without parameter

So if you use unique() without parameter like following query:

```flux
..
array.from(rows: var)
  |> unique()
```

**Output**

![Distinct vs unique unique without parameter](attachments/distinct-vs-unique-unique-without-parameter.png)

This means following rows will be removed:

![Distinct vs unique base table after distinct without parameter](attachments/distinct-vs-unique-base-table-after-distinct-without-parameter.png)

### Example 2 - with parameter "host"

So if you use unique() with parameter like following query:

```flux
..
array.from(rows: var)
  |> unique(column: "host)
```

**Output**

![Distinct vs unique unique with parameter](attachments/distinct-vs-unique-unique-with-parameter.png)

This means following rows will be removed:

![Distinct vs unique base table after distinct with parameter](attachments/distinct-vs-unique-base-table-after-distinct-with-parameter.png)

## Unique() - select the last/newest values

Because of - *if unique() finds multiple times the same value in the specified column, then **it selects the first/oldest data**.* - here is an example how to use unique() but select the last/newest values.

You only have to add the **sort() function before unique()**:

```flux
..
array.from(rows: var)
  |> sort(columns: ["_time"], desc: true)
  |> unique(column: "host")
```

**Output**

![Distinct vs unique unique with sort](attachments/distinct-vs-unique-unique-with-sort.png)

This means instead of removing the yellow rows, the red rows will be removed:

![Distinct vs unique base table after unique with sort](attachments/distinct-vs-unique-base-table-after-unique-with-sort.png)
