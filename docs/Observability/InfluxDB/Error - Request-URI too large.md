# Error - Request-URI too large

## Error

**InfluxDB: Request-URI too large**

![Grafana panel showing "InfluxDB Error: Request-URI Too Large"](attachments/error-request-uri-too-large-grafana-error.png)

## Cause

*Your Uniform Resource Identifier (URI) is too large for a GET request.*

*This error occurs because you have configured your InfluxDB Datasource with the HTTP Method GET.*

## Solution

- Change the HTTP Method for your InfluxDB datasource to **POST**

![Grafana InfluxDB datasource settings with HTTP Method set to POST](attachments/error-request-uri-too-large-http-method-post.png)
