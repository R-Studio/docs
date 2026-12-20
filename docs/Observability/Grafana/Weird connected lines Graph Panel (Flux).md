# Weird connected lines Graph Panel (Flux)

## Issue

*In your Grafana Graph panel you have weird connected lines, like the following image even with the Grafana Display setting "Null value = null":*

![Grafana graph panel with weird connected lines](attachments/weird-connected-lines-graph-panel-flux-connected-lines.png)

## Cause

*This is because of the Flux-function **aggregateWindow()** and the option **createEmpty: false***

## Solution

- In the Flux-function **aggregateWindow()** remove **createEmpty: false** or change this to **createEmpty: true** (because this is the default value).

![Grafana graph panel without connected lines using createEmpty true](attachments/weird-connected-lines-graph-panel-flux-create-empty-true.png)
