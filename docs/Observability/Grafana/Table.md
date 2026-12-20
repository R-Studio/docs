# Table

## Visualize a Table with all Tags and Fields

Add following at the end of your Flux query:

```flux
from(bucket:..
  ...
  |> last()
  |> pivot(rowKey: ["_time"], columnKey: ["_field"], valueColumn: "_value")
```
