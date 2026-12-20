# ClickHouse

## Queries

### Create a new Table and set 1-Day TTL/Retention

```sql
-- Create a new table based on an existing one (copy schema)
CREATE TABLE your_database.new_table AS your_database.old_table;

-- Change the TTL/Retention to 1-Day
ALTER TABLE your_database.new_table 
MODIFY TTL your_date_column + INTERVAL 1 DAY;

-- (optional) Copy data from an existing table
INSERT INTO your_database.new_table 
SELECT * FROM your_database.old_table;
```

### Count Records for each Table

```sql
SELECT 
    if(name = '', '--- TOTAL ---', name) AS table_name, 
    sum(total_rows) AS total_entries,
    bar(
        sum(total_rows), 
        0, 
        (SELECT sum(total_rows) FROM system.tables WHERE database = '<DATABASE_NAME>'), 
        40
    ) AS row_graph
FROM system.tables
WHERE database = '<DATABASE_NAME>'
GROUP BY name WITH ROLLUP
ORDER BY total_entries DESC;
```

### Show which Queries are running

```sql
SELECT 
    query_id, 
    user, 
    read_rows, 
    read_bytes, 
    memory_usage, 
    elapsed, 
    query 
FROM system.processes 
ORDER BY elapsed DESC;
```

### Kill a long running Query

```sql
KILL QUERY WHERE query_id = '<QUERY_ID_FROM_EXAMPLE_ABOVE>'
```

### Table size on Disk

```sql
SELECT 
    table, 
    formatReadableSize(sum(bytes_on_disk)) AS size, 
    sum(bytes_on_disk) AS bytes, 
    any(engine) AS engine
FROM system.parts 
WHERE active = 1 AND database = '<DATABASE_NAME>'
GROUP BY table 
ORDER BY bytes DESC;
```

### Compression rate per Table

```sql
SELECT
    table,
    formatReadableSize(sum(data_uncompressed_bytes)) AS uncompressed_size,
    formatReadableSize(sum(data_compressed_bytes)) AS compressed_size,
    round(sum(data_uncompressed_bytes) / NULLIF(sum(data_compressed_bytes), 0), 2) AS compression_ratio_x,
    round((1 - (sum(data_compressed_bytes) / NULLIF(sum(data_uncompressed_bytes), 0))) * 100, 2) AS space_saved_percent
FROM system.parts
WHERE database = '<DATABASE_NAME>' AND active = 1
GROUP BY table
ORDER BY sum(data_compressed_bytes) DESC;
```

### Show failing or slow Queries (in the last 24h)

```sql
SELECT 
    user, 
    query, 
    query_duration_ms, 
    read_rows, 
    read_bytes, 
    exception 
FROM system.query_log 
WHERE type = 'QueryFinish' 
  AND event_date >= yesterday()
ORDER BY query_duration_ms DESC 
LIMIT 10;
```

### Get configured and actual Retention per Table

```sql
SELECT 
    t.database AS Database,
    t.name AS Table,
    -- Extract the TTL expression from the create table statement
    if(extract(t.create_table_query, 'TTL\\s+(.*?)(?:\\s+SETTINGS|$)') != '', 
       extract(t.create_table_query, 'TTL\\s+(.*?)(?:\\s+SETTINGS|$)'), 
       'No TTL configured') AS Configured_TTL,
    p.oldest_data AS Oldest_Data,
    p.newest_data AS Newest_Data,
    p.days_retained AS Actual_Days_Retained,
    p.disk_size AS Disk_Size,
    p.total_rows AS Total_Rows
FROM system.tables AS t
LEFT JOIN (
    -- Aggregate the actual data span and size per table
    SELECT 
        database,
        table,
        min(min_time) AS oldest_data,
        max(max_time) AS newest_data,
        dateDiff('day', toDate(min(min_time)), toDate(max(max_time))) AS days_retained,
        formatReadableSize(sum(bytes_on_disk)) AS disk_size,
        sum(rows) AS total_rows
    FROM system.parts
    WHERE active = 1
    GROUP BY database, table
) AS p ON t.database = p.database AND t.name = p.table
WHERE t.engine LIKE '%MergeTree%'
  AND t.database NOT IN ('system', 'INFORMATION_SCHEMA') -- exclude internal databases
ORDER BY p.days_retained DESC, Database, Table;
```

## Permissions

### Example: Set Permissions to a specific Column

*It establishes a dedicated role with read-only access to all tables and applies a transparent, mandatory filter (Row Policy). Whenever the assigned user queries the database, ClickHouse automatically intercepts the request and restricts the results exclusively to records where `ServiceName = 'api'`.*

*This guarantees secure, scoped access, keeping data from all other services completely invisible and inaccessible, without requiring the user to manually add filters to their queries.*

*This example implements **ClickHouse Row-Level Security (RLS)** to enforce strict data isolation for your telemetry logs.*

```sql
-- Create the role
CREATE ROLE api_reader;

-- Create the user (replace with a strong password)
CREATE USER api_user IDENTIFIED WITH bcrypt_password BY '<PASSWORD>';

-- Assign the role to the user
GRANT api_reader TO api_user;

-- Grant SELECT Permissions
GRANT SELECT ON otel.* TO api_reader;

-- Create the Row Policy
CREATE ROW POLICY filter_api_service ON otel.*
FOR SELECT
USING ServiceName = 'api'
TO api_reader;
```


---

## Troubleshooting

### Error: MEMORY_LIMIT_EXCEEDED

Error in Grafana:
```
execution: query processing would use too much memory in query execution (ClickHouse memory limit exceeded; per-query cap 1073741824 bytes)
```

Error in ClickHouse server logs:
```
Query memory limit exceeded: would use 1.05 GiB (attempt to allocate chunk of 91.73 MiB), maximum: 1.00 GiB: While executing AggregatingTransform. (MEMORY_LIMIT_EXCEEDED)
```

**Cause** 

The error is a bit confusing because it doesn’t actually come from the ClickHouse server but from Cerberus.

**Solution**

Increase the environment variable `CERBERUS_CH_QUERY_MAX_MEMORY` of [Cerberus](Cerberus.md). If you deploy it via Helm chart you can set it by set the following Helm values:
```yaml
query:
  chMaxMemory: "2Gi"
```

---
### Observability: ClickHouse vs. Grafana-Stack

The following picture is a deep research AI generated infographic! Maybe the comparison is not accurate.

![ClickHouse vs Grafana Stack Ob_2026-07-15_13-53-13](attachments/clickhouse-vs-grafana-stack.png)