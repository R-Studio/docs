# Search - Duration between events

*You can calculate the difference between the \_time of an event to the event after it (duration for each event) with command **streamstats** and the option **windows=2**.*

**Example with the difference between the field *\_time*:**

```text
<your search query>
| streamstats range(_time) as Duration window=2
| table _time, Duration
```
