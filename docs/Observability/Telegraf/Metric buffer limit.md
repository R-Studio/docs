# Metric buffer limit

*The **metric_buffer_limit** of Telegraf is the Maximum number of unwritten metrics per output. Increasing this value allows for longer periods of output downtime without dropping metrics at the cost of higher maximum memory usage.*

## Calculate how much time it takes to reach the metric buffer limit

<span style="color:red">**METRIC_BUFFER**</span> = Telegraf configuration "metric_buffer_limit". (Default = 10000)

<span style="color:green">**METRICS_PER_INTERVAL**</span> = Run Telegraf in "Test-Mode" (*.\telegraf.exe --config-directory .\telegraf.d\\ --test*), copy the content in a textfile and count the lines (lines = metrics).

<span style="color:blue">**INTERVAL**</span> = The average interval that Telegraf collects the metrics.

**Calculation**: (<span style="color:red">**METRIC_BUFFER**</span> / <span style="color:green">**METRICS_PER_INTERVAL**</span>) \* <span style="color:blue">**INTERVAL**</span> / 60 = *Number of minutes Telegraf buffers metric locally*

**Example:** (10000 / 700) \* 30 / 60 = ~7 minutes
