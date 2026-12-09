# System-log passes

Written for ClickHouse Cloud (26.x) and run through the ClickHouse Cloud MCP or Grafana.
On self-managed ClickHouse they work wherever the same system tables exist. None of them
read table data.

Conventions:
- `QLOG` = `clusterAllReplicas('default', system.query_log)`. Fall back to `system.query_log`
  if the cluster function is refused.
- `BASE` = `type != 'QueryStart' AND is_initial_query AND user NOT LIKE '%-internal' AND user != ''`
- `PLOG` = `clusterAllReplicas('default', system.part_log)` lives on the service that inserts
  and merges (the writer in a Cloud warehouse). `AMLOG` =
  `clusterAllReplicas('default', system.asynchronous_metric_log)` and `MLOG` =
  `clusterAllReplicas('default', system.metric_log)` live on every service.
- A service whose replicas restart often rotates its logs to `<log>_<N>`. Read them
  together with `clusterAllReplicas('default', merge('system', '^<log>(_\\d+)?$'))`.
- `BUDGET` = `SETTINGS max_threads = 2, max_memory_usage = 2147483648, max_execution_time = 120, priority = 10`.
  Append it to every pass (`max_threads = 4` on replicas of 16 vCPU or more); the queries below
  leave it out to stay short. See SKILL.md, "Stay light on the services you read".
- **Per replica means the `hostname` column**, never `hostName()`. Every resize replaces the
  replicas, and their log rows stay readable under their own name. `hostName()` is the
  replica answering the query now, so grouping by it merges old and new replicas: on a writer
  replaced three times in one night it showed 30 vCPU all night when the work had run on
  16 vCPU, and half the paid vCPU-hours were missing. Keep `hostName()` only for what is live
  now (`system.filesystem_cache`) or as the number of replicas serving at once (a divisor).
- Swap the time filter as needed. Keep it first in `WHERE`.
- Don't name an alias `sample`, `final` or other keywords. The parser rejects them.
- Grafana caps results at 1000 rows and may cap execution at ~14 s. If a pass times out,
  shrink the window before anything else.

## Q0 Coverage

```sql
SELECT hostname,
       min(event_time) AS oldest,
       max(event_time) AS newest,
       count() AS queries_1d,
       any(version()) AS version
FROM QLOG
WHERE event_date >= today() - 1 AND type != 'QueryStart'
GROUP BY hostname
```

Hostnames like `c-<name>-<id>-server-<n>` mean ClickHouse Cloud.

**Check retention before trusting any "never happens" conclusion.** `oldest` can be hours,
not days: a version upgrade renames the live log to `system.query_log_<N>` and starts a fresh
one. Look for rotated logs and, if they're readable, use them as `QLOG` instead:

```sql
SELECT _table, uniqExact(hostname) AS hosts, min(event_date) AS oldest, max(event_date) AS newest
FROM clusterAllReplicas('default', merge('system', '^query_log(_\\d+)?$'))
WHERE event_date >= today() - 7
GROUP BY _table
ORDER BY oldest
```

Look back 7 days, not 30. A service that restarts or resizes often can have over a hundred
rotated logs a month, and a 30-day scan of them can take minutes. Many rotated logs is itself a
signal: the service restarts several times a day. Group by `_table` only. Grouping by
`hostname` as well returns one row per host ever seen and times out on a busy service. If only `query_log` comes back with a short span,
say so at the top of the report: the 7-day passes then cover only that span.

**Size the window from the rate.** Divide `count()` for the last hour by 3,600. Above ~100
queries/s, run Q1–Q5 over 1 hour, not 24: a quiet service handles 24 h passes in under a
second, a busy one needs 1 h windows.

## Q0b Headroom before the heavy passes

Run first on every service, and again before each heavy pass. ClickHouse Cloud stops queries
at about 90% of the replica's memory, so `headroom_gib` is what is left before something gets
stopped.

```sql
SELECT hostname AS h,
       maxIf(value, metric = 'CGroupMaxCPU') AS vcpu,
       round(avgIf(value, metric = 'CGroupUserTime') + avgIf(value, metric = 'CGroupSystemTime'), 1) AS cores_now,
       round(maxIf(value, metric = 'CGroupMemoryTotal') / 1073741824) AS replica_gib,
       round(maxIf(value, metric = 'TrackedMemory') / 1073741824, 1) AS used_gib,
       round(0.9 * replica_gib - used_gib, 1) AS headroom_gib
FROM AMLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 10 MINUTE
  AND metric IN ('CGroupMaxCPU', 'CGroupUserTime', 'CGroupSystemTime', 'CGroupMemoryTotal', 'TrackedMemory')
GROUP BY h ORDER BY h
```

Any replica with `headroom_gib` under ~4, or `cores_now` above `0.75 × vcpu`: run only the
24 h passes on that service and list the heavy ones you skipped. Queries land on any replica,
so the tightest replica decides. Headroom moves: a writer at 4 GiB one minute can be at 0.5
the next.

## Q1 Actors

Platform users are kept here on purpose so you can count and then drop them.

`private_ips` roughly counts pods or hosts behind a private endpoint. Public IPs are NAT
gateways or edge networks, so `client_ips` minus `private_ips` says nothing about pods.
Don't report pod counts either way (SKILL.md, Step 3).

```sql
SELECT user,
       client_name,
       multiIf(interface = 1, 'tcp', interface = 2, 'http', toString(interface)) AS iface,
       substring(http_user_agent, 1, 50) AS ua,
       uniqExact(initial_address) AS client_ips,
       uniqExactIf(initial_address,
           isIPAddressInRange(replaceOne(IPv6NumToString(initial_address), '::ffff:', ''), '10.0.0.0/8')
           OR isIPAddressInRange(replaceOne(IPv6NumToString(initial_address), '::ffff:', ''), '172.16.0.0/12')
           OR isIPAddressInRange(replaceOne(IPv6NumToString(initial_address), '::ffff:', ''), '192.168.0.0/16')) AS private_ips,
       count() AS q,
       countIf(query_kind = 'Insert') AS ins,
       countIf(query_kind = 'Select') AS sel,
       countIf(query_kind NOT IN ('Insert', 'Select')) AS other,
       countIf(log_comment != '') AS tagged,
       round(sum(query_duration_ms) / 1000) AS busy_s,
       formatReadableSize(sum(read_bytes)) AS read,
       sum(written_rows) AS written_rows
FROM QLOG
WHERE event_time > now() - INTERVAL 1 DAY
  AND type != 'QueryStart' AND is_initial_query
GROUP BY ALL
ORDER BY q DESC
LIMIT 50
```

## Q2 Service tags

Splits a shared user into the services behind it.

```sql
SELECT user,
       if(log_comment != '', log_comment, extract(query, '^\\s*/\\*\\s*([^*]{1,80})')) AS tag,
       splitByChar('.', tag)[1] AS service,
       count() AS n,
       uniqExact(normalized_query_hash) AS shapes,
       uniqExact(initial_address) AS ips
FROM QLOG
WHERE event_time > now() - INTERVAL 1 DAY AND BASE
GROUP BY user, tag
ORDER BY n DESC
LIMIT 100
```

## Q3 Writes

```sql
SELECT arrayJoin(tables) AS t,
       user,
       client_name,
       Settings['async_insert'] AS async,
       extract(query, '(?i)\\bFORMAT\\s+(\\w+)') AS fmt,
       positionCaseInsensitive(query, 'SELECT') > 0 AS insert_select,
       count() AS inserts,
       round(count() / dateDiff('minute', min(event_time), max(event_time) + 60), 2) AS per_min,
       quantileExact(0.5)(written_rows) AS p50_rows,
       sum(written_rows) AS total_rows,
       uniqExact(initial_address) AS ips,
       arrayStringConcat(groupUniqArrayArray(20)(views), ',') AS mvs
FROM QLOG
WHERE event_date >= today() - 7 AND BASE AND query_kind = 'Insert'
GROUP BY ALL
ORDER BY total_rows DESC
LIMIT 100
```

Never put `arrayJoin(...)` inside an aggregate's argument here: it expands the rows before
grouping, so `count()` and `sum(written_rows)` get multiplied by the number of views. An
earlier version of this query reported 16× the real insert count for a table with 16 MVs.
Use `groupUniqArrayArray` to collect array columns.

Async inserts log twice: once as `Insert` (from the client) and once as
`AsyncInsertFlush` (the server's batched write, no client, `written_rows` includes MV
rows). Count `Insert` rows for client behaviour and leave `AsyncInsertFlush` out of
per-client tallies, or every async writer shows up as a second, client-less actor.

`tables` on an insert lists the target **and** every MV target it fed, sorted by name, so
`tables[1]` is often *not* the insert target. An insert into `events` showed
`tables[1] = daily_stats`, one of its MV targets. Take the target from the query text
instead: `replaceAll(extract(query, '(?i)INSERT\\s+INTO\\s+(?:TABLE\\s+)?([\\w.`]+)'), '`', '')`.

Zero rows here on a service with heavy reads means writes land elsewhere (Step 3 table).

### Writer stats

The standard facts for each writer box in the diagram: inserts/s, rows/s, rows/h, CPU and
peak query memory. The writer is the first word of its service tag, a ClickPipe by its
source type, or user plus client library. CPU and memory include the async flushes, so they
cover the view work each insert triggers.

```sql
SELECT multiIf(user LIKE 'clickpipe:%',
               concat('clickpipe:', if(http_user_agent LIKE '%type:%',
                   extract(http_user_agent, 'type:(\\w+)'), splitByChar('/', client_name)[1])),
               log_comment != '', splitByChar(' ', splitByChar('.', log_comment)[1])[1],
               concat(user, '/', splitByChar(' ', client_name)[1])) AS writer,
       round(countIf(query_kind = 'Insert') / 86400, 2) AS inserts_per_s,
       round(sumIf(written_rows, query_kind = 'Insert') / 86400) AS rows_per_s,
       round(sumIf(written_rows, query_kind = 'Insert') / 24) AS rows_per_h,
       round(sum(ProfileEvents['OSCPUVirtualTimeMicroseconds']) / 1e6 / 86400, 3) AS cores,
       round(max(memory_usage) / pow(1024, 3), 2) AS peak_query_gib
FROM QLOG
WHERE event_time > now() - INTERVAL 1 DAY AND type = 'QueryFinish' AND is_initial_query
  AND user NOT LIKE '%-internal' AND user != ''
  AND client_name != 'refreshable materialized view'
  AND query_kind IN ('Insert', 'AsyncInsertFlush')
GROUP BY writer
HAVING inserts_per_s > 0
ORDER BY inserts_per_s DESC
LIMIT 30
```

Group the many tiny writers (a few inserts a minute each) into one "Cron jobs" or "Small
jobs" box. `rows / inserts` is the batch size: a writer with fewer, bigger inserts is
cheaper for the writer service to merge.

## Q4 Derived data

MV fan-out per inserted table (the diagram's "raw table → live views" step). Leave
`is_initial_query` out here: async inserts carry `views` on the `AsyncInsertFlush` row.

```sql
SELECT replaceAll(extract(query, '(?i)INSERT\\s+INTO\\s+(?:TABLE\\s+)?([\\w.`]+)'), '`', '') AS target,
       any(user) AS u,
       count() AS inserts,
       sum(written_rows) AS rows_incl_mvs,
       length(groupUniqArrayArray(50)(views)) AS n_views,
       arrayStringConcat(arraySort(groupUniqArrayArray(50)(views)), ',') AS mvs
FROM QLOG
WHERE event_time > now() - INTERVAL 1 HOUR AND type = 'QueryFinish' AND query_kind = 'Insert'
  AND user NOT LIKE '%-internal' AND user != ''
  AND client_name != 'refreshable materialized view' AND notEmpty(views)
GROUP BY target
ORDER BY rows_incl_mvs DESC
LIMIT 50
```

`views` holds MV **names**, not the tables they write. `system.query_views_log` (the query
log's per-view companion, also a query log) maps each MV to its target table:

```sql
SELECT view_name, view_target, count() AS runs, sum(written_rows) AS rows_written
FROM clusterAllReplicas('default', system.query_views_log)
WHERE event_time > now() - INTERVAL 10 MINUTE AND view_type = 'Materialized'
GROUP BY view_name, view_target
ORDER BY rows_written DESC
LIMIT 100
```

Join the two by MV name to get `insert target → view → view target`. A `view_target` of
`.inner_id.<uuid>` means the MV has no `TO` table; name the node after the MV. If
`query_views_log` is off or denied, guess the target by stripping `_mv` from the view name
and tag those edges Inferred.

Jobs that read one table to write another (ETL, rollups, dbt `table` / `incremental`):

```sql
SELECT normalized_query_hash AS h,
       any(user) AS u,
       extract(any(query), '(?i)(?:INSERT\\s+INTO|CREATE\\s+(?:OR\\s+REPLACE\\s+)?TABLE(?:\\s+IF\\s+NOT\\s+EXISTS)?)\\s+([\\w.`]+)') AS target,
       any(tables) AS touched,
       count() AS runs,
       max(event_time) AS last_run,
       round(avg(query_duration_ms) / 1000, 1) AS avg_s
FROM QLOG
WHERE event_date >= today() - 7 AND BASE
  AND (query_kind = 'Insert' OR query_kind = 'Create')
  AND match(query, '(?i)\\bSELECT\\b')
GROUP BY h
ORDER BY runs DESC
LIMIT 100
```

`touched` minus `target` = the sources. Draw source → target.

Refreshable materialized views (scheduled rebuilds) log with
`client_name = 'refreshable materialized view'` and `log_comment = 'refresh of <db>.<mv>'`.
Each refresh is a `Create` of a `.tmp.inner_id…` table, an `Insert`, an `EXCHANGE`/`Rename`,
and a `Drop`. The `user` is whoever defined the view, often a person. Keep
`is_initial_query` on, or each refresh counts several times over:

```sql
SELECT replaceOne(log_comment, 'refresh of ', '') AS mv,
       count() AS refreshes,
       round(86400 / count()) AS every_s,
       round(avg(query_duration_ms) / 1000, 1) AS avg_s,
       round(sum(read_bytes) / pow(1024, 4), 2) AS tib_read_1d,
       sum(written_rows) AS written_1d,
       arrayStringConcat(arraySort(arrayFilter(x -> x NOT LIKE '%.tmp%' AND x NOT LIKE '%inner_id%'
           AND x NOT LIKE '\\_tables\\_to\\_remove%', groupUniqArrayArray(20)(tables))), ',') AS sources
FROM QLOG
WHERE event_time > now() - INTERVAL 1 DAY AND type = 'QueryFinish' AND is_initial_query
  AND client_name = 'refreshable materialized view' AND query_kind = 'Insert'
GROUP BY mv
ORDER BY tib_read_1d DESC
```

`sources` minus the MV's own name are the tables it re-reads each run: draw those as
dashed "re-reads" edges into the scheduled-view node. `every_s` is the period over a full
day; the MV's target is the MV name without `_mv`.

## Q5 Reads

Table popularity and who reads:

```sql
SELECT t,
       count() AS reads,
       uniqExact(user) AS readers,
       groupUniqArray(5)(user) AS reader_users,
       formatReadableSize(sum(read_bytes)) AS read,
       quantile(0.5)(query_duration_ms) AS p50_ms,
       quantile(0.99)(query_duration_ms) AS p99_ms
FROM QLOG
ARRAY JOIN tables AS t
WHERE event_time > now() - INTERVAL 1 DAY AND BASE AND query_kind = 'Select'
  AND t NOT LIKE 'system.%' AND t NOT LIKE '_table_function.%'
GROUP BY t
ORDER BY reads DESC
LIMIT 200
```

Actor × table matrix (feeds the diagram's reader edges). Run it on every reader service.
The actor is the service tag when there is one, a single "trace-id tagged" bucket for
16-hex trace IDs, and otherwise user plus client library:

```sql
SELECT multiIf(match(log_comment, '^[0-9a-f]{16}$'), 'trace-id tagged',
               log_comment != '', splitByChar('.', log_comment)[1],
               concat(user, '/', substring(client_name || http_user_agent, 1, 20))) AS actor,
       t,
       count() AS reads,
       uniqExact(initial_address) AS ips,
       quantile(0.5)(result_rows) AS p50_result_rows,
       quantile(0.5)(query_duration_ms) AS p50_ms
FROM QLOG
ARRAY JOIN tables AS t
WHERE event_time > now() - INTERVAL 1 HOUR AND BASE AND query_kind = 'Select'
  AND t NOT LIKE 'system.%' AND t NOT LIKE '\\_temporary%'
GROUP BY actor, t
ORDER BY reads DESC
LIMIT 300
```

Small `p50_result_rows` with low latency and many IPs = API lookups. Large scans with few
IPs = dashboards or jobs.

**`ARRAY JOIN tables` repeats each query once per table**, so `sum(read_bytes)` above
counts a query's bytes against every table it touched. A query that joins five tables,
or ships `_temporary_and_external_tables` (client-side IN lists), looks five times as heavy.
Use the matrices only for *who reads what*. Take bytes and busy time from a pass without
`ARRAY JOIN` (Q1, Q2, Q9).

## Q6 Cadence

Finds periodic shapes. `jitter` near 1 means a strict schedule. Don't return the gaps array.

```sql
SELECT h, u, n,
       g[toUInt32(ceil(length(g) * 0.5))] AS p50_gap_s,
       g[toUInt32(ceil(length(g) * 0.9))] AS p90_gap_s,
       round(p90_gap_s / greatest(p50_gap_s, 1), 1) AS jitter,
       tbl, q_text
FROM
(
    SELECT normalized_query_hash AS h,
           any(user) AS u,
           count() AS n,
           arraySort(arrayPopFront(arrayDifference(arraySort(groupArray(10000)(toUInt32(query_start_time)))))) AS g,
           any(tables) AS tbl,
           substring(any(query), 1, 80) AS q_text
    FROM QLOG
    WHERE event_time > now() - INTERVAL 1 DAY AND BASE
    GROUP BY h
    HAVING n >= 6
)
ORDER BY n DESC
LIMIT 50
```

Readings: p50 = p90 = 60 → alert rule or 1-minute cron. p50 ≈ 0 with p90 ≈ 60 → a
dashboard whose panels fire together every minute. For daily or hourly jobs widen to
7 days and add `toHour(query_start_time)` / `toMinute(...)` histograms per hash.

## Q7 Edges

```sql
SELECT arrayJoin(arrayConcat(
           arrayMap(x -> concat('fn:', x), used_table_functions),
           arrayMap(x -> concat('dict:', x), used_dictionaries))) AS edge,
       user,
       count() AS n,
       substring(any(query), 1, 160) AS q_text
FROM QLOG
WHERE event_date >= today() - 7 AND BASE
  AND (notEmpty(used_table_functions) OR notEmpty(used_dictionaries))
GROUP BY edge, user
ORDER BY n DESC
LIMIT 100
```

Read the bucket, host, or DSN from `q_text`. Redact credentials before reporting.

## Q8 Change

```sql
SELECT query_kind,
       user,
       normalized_query_hash AS h,
       count() AS n,
       max(event_time) AS last_seen,
       substring(any(query), 1, 160) AS q_text
FROM QLOG
WHERE event_date >= today() - 7 AND BASE
  AND query_kind NOT IN ('Select', 'Insert', 'Describe', 'Show', 'Explain')
GROUP BY query_kind, user, h
ORDER BY n DESC
LIMIT 100
```

Logged `CREATE TABLE` text is the only legitimate source of engine and sort key here.
`ALTER ... UPDATE/DELETE` in volume → mutation-based upserts. `CREATE ... AS SELECT` +
`EXCHANGE` / `RENAME` → rebuild-and-swap jobs.

## Q9 Health

Errors:

```sql
SELECT user,
       exception_code,
       errorCodeToName(exception_code) AS err,
       count() AS n,
       any(tables) AS tbl,
       substring(any(exception), 1, 120) AS msg
FROM QLOG
WHERE event_time > now() - INTERVAL 1 DAY
  AND type IN ('ExceptionBeforeStart', 'ExceptionWhileProcessing')
  AND user NOT LIKE '%-internal'
GROUP BY user, exception_code
ORDER BY n DESC
LIMIT 50
```

`MEMORY_LIMIT_EXCEEDED` is a scale-down finding, not just an error: the message gives the
replica's limit ("would use N GiB"), and the query shape that hit it sets the
smallest size the service can run at. Find the shape with Q11b (ordered by `max_gib`). On a service whose log
rotates often, read errors from the merged rotated logs or you'll miss most of them.

Heaviest shapes:

```sql
SELECT normalized_query_hash AS h,
       any(user) AS u,
       count() AS n,
       formatReadableSize(sum(read_bytes)) AS read,
       round(sum(ProfileEvents['OSCPUVirtualTimeMicroseconds']) / 1e6) AS cpu_s,
       formatReadableSize(max(memory_usage)) AS peak_mem,
       any(tables) AS tbl,
       substring(any(query), 1, 100) AS q_text
FROM QLOG
WHERE event_time > now() - INTERVAL 1 DAY AND BASE
GROUP BY h
ORDER BY sum(read_bytes) DESC
LIMIT 20
```

## Q10 Writer: what stops it scaling down

Run these on the writer service. Each one answers a row of the writer checklist
([page.md](page.md)).

### Q10a Real CPU and RAM per replica

Query CPU from `query_log` misses merges and background work. The cgroup metrics don't.

```sql
WITH m AS (
  SELECT hostname AS h, toStartOfMinute(event_time) AS t,
         avgIf(value, metric = 'CGroupUserTime') + avgIf(value, metric = 'CGroupSystemTime') AS cores
  FROM AMLOG
  WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
    AND metric IN ('CGroupUserTime', 'CGroupSystemTime')
  GROUP BY h, t)
SELECT round(quantile(0.5)(cores), 2) AS p50, round(quantile(0.95)(cores), 2) AS p95,
       round(max(cores), 2) AS peak, groupArray(5)(toString(t)) AS busiest_minutes
FROM (SELECT * FROM m ORDER BY cores DESC)
```

Compare with `CGroupMaxCPU` (vCPU per replica). Busiest minutes on a fixed beat (:00, :15,
:30, :45) point at a scheduled view or a timed merge.

```sql
SELECT round(quantile(0.5)(CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) / 1073741824, 1) AS p50_gib,
       round(quantile(0.99)(CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) / 1073741824, 1) AS p99_gib,
       round(max(CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) / 1073741824, 1) AS peak_gib,
       argMax(event_time, CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) AS peak_at,
       round(quantile(0.5)(CurrentMetric_PageCacheBytes) / 1073741824, 1) AS page_cache_gib,
       round(max(CurrentMetric_MergesMutationsMemoryTracking) / 1073741824, 2) AS merge_peak_gib
FROM MLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
```

**Take the page cache out.** `MemoryResident` and `CGroupMemoryUsed` include the userspace
page cache, which fills spare RAM and gives way when work needs it. A replica that looks 75%
full can be 15% full of real work. Match `peak_at` with Q10c and Q10b to name the cause.

### Q10b Live and scheduled views

Live views (run inside inserts):

```sql
SELECT view_name, count() AS runs,
       round(sum(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6 / 86400, 3) AS avg_cores,
       round(max(peak_memory_usage) / 1048576) AS peak_mib,
       quantile(0.99)(view_duration_ms) AS p99_ms,
       countIf(status != 'QueryFinish') AS failed
FROM clusterAllReplicas('default', system.query_views_log)
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
GROUP BY view_name ORDER BY avg_cores DESC LIMIT 20
```

For spikes, sum the same CPU per minute and compare the busiest minute with the average.

Scheduled (refreshable) views run as `INSERT INTO <db>.\`.tmp.inner_id...\`` or carry a
`log_comment` of `refresh of <view>`:

```sql
SELECT if(log_comment LIKE 'refresh of %', log_comment,
          arrayStringConcat(arrayFilter(t -> t NOT LIKE '%.tmp.%', tables), ', ')) AS what,
       count() AS runs,
       round(sum(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6 / 86400, 2) AS avg_cores,
       round(max(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6) AS max_cpu_s_per_run,
       round(max(query_duration_ms) / 1000) AS max_s,
       round(max(memory_usage) / 1073741824, 2) AS max_gib
FROM QLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
  AND type = 'QueryFinish' AND query_kind = 'Insert'
  AND (query LIKE 'INSERT INTO %.tmp.inner%' OR log_comment LIKE 'refresh of %')
GROUP BY what ORDER BY avg_cores DESC LIMIT 15
```

`max_cpu_s_per_run / max_s` is how many cores one run holds. A run lands on one replica, so
compare it with one replica's vCPU, not the service's.

### Q10c Merges: rollups, TTL and system logs

```sql
WITH targets AS (
  SELECT DISTINCT view_target FROM clusterAllReplicas('default', system.query_views_log)
  WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR)
SELECT multiIf(database = 'system', 'system logs',
               (database || '.' || table) IN (SELECT view_target FROM targets), 'live-view targets',
               'other tables') AS grp,
       round(sum(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6 / 86400, 2) AS cores,
       round(max(peak_memory_usage) / 1073741824, 2) AS peak_gib,
       argMax(table, peak_memory_usage) AS biggest
FROM PLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR AND event_type = 'MergeParts'
GROUP BY grp
```

Live-view targets are the rollups. For the biggest merges, see why they run:

```sql
SELECT table, merge_reason, merge_algorithm, count() AS merges,
       round(max(peak_memory_usage) / 1073741824, 2) AS peak_gib,
       round(max(duration_ms) / 60000) AS max_min, round(avg(rows)) AS rows_per_merge
FROM PLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
  AND event_type = 'MergeParts' AND peak_memory_usage > 1073741824
GROUP BY table, merge_reason, merge_algorithm ORDER BY peak_gib DESC LIMIT 10
```

`TTLDeleteMerge` means a TTL rewrites the table on a timer. `Horizontal` on a wide table uses
more memory than `Vertical`.

### Q10d Parts per second and batching

```sql
SELECT database || '.' || table AS tbl,
       round(countIf(event_type = 'NewPart') / 86400, 2) AS new_parts_s,
       round(quantileIf(0.5)(rows, event_type = 'NewPart')) AS p50_rows_per_part,
       round(countIf(event_type = 'MergeParts') / 86400, 2) AS merges_s,
       countIf(error != 0) AS part_errors
FROM PLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR AND database != 'system'
GROUP BY tbl ORDER BY new_parts_s DESC LIMIT 15
```

Busiest table by its peak minute, to catch bursts the daily average hides:

```sql
SELECT tbl, round(avg(per_s), 2) AS avg_s, round(max(per_s), 2) AS peak_minute_s
FROM (
  SELECT database || '.' || table AS tbl, toStartOfMinute(event_time) AS m, count() / 60 AS per_s
  FROM PLOG
  WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
    AND event_type = 'NewPart' AND database != 'system'
  GROUP BY tbl, m)
GROUP BY tbl ORDER BY peak_minute_s DESC LIMIT 5
```

Read both with `MaxPartCountForPartition` from Q10f. ClickHouse starts delaying inserts at 1,000
parts in one partition (`parts_to_delay_insert`) and refuses them at 3,000. Flag a table when
it gets several parts a second of a few rows each, or when the partition count climbs. About
one part a second per table is normal for a buffering writer. A live-view target that gets
one part per source insert gets as many parts a second as it has source tables.

Use `part_log` rather than `query_log` to count inserts: with async inserts, both the client
`Insert` and the server's `AsyncInsertFlush` are logged for the same data.

Errors: Q9 filtered to `query_kind IN ('Insert', 'AsyncInsertFlush')`, plus `part_errors`
above. Error 389 on a `NewPart` is a deduplicated block, not a failure.

### Q10e Chart series: a day of CPU and RAM

Works on any service. One value per 5 minutes for 24 hours (288), as comma-separated strings
ready to paste into a chart. CPU is the busiest single minute in each 5 minutes on the
busiest replica, so short spikes keep their height; RAM is the 5-minute max outside the page
cache. Empty slots are missing samples. Set `t0` to the start of the window.

Services whose replicas restart often rotate their metric logs too. The `merge()` below
reads the live and rotated tables together; check with Q0 that the window is covered.

```sql
WITH toDateTime('2026-01-01 00:00:00') AS t0,
m AS (
  SELECT hostname AS h, toStartOfMinute(event_time) AS t,
         avgIf(value, metric = 'CGroupUserTime') + avgIf(value, metric = 'CGroupSystemTime') AS cores
  FROM clusterAllReplicas('default', merge('system', '^asynchronous_metric_log(_\\d+)?$'))
  WHERE event_date >= toDate(t0) AND event_time >= t0 AND event_time < t0 + INTERVAL 24 HOUR
    AND metric IN ('CGroupUserTime', 'CGroupSystemTime')
  GROUP BY h, t),
cpu AS (SELECT toStartOfInterval(t, INTERVAL 5 MINUTE) AS t5, max(cores) AS v FROM m GROUP BY t5),
ram AS (
  SELECT toStartOfInterval(event_time, INTERVAL 5 MINUTE) AS t5,
         max(CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) / 1073741824 AS v
  FROM clusterAllReplicas('default', merge('system', '^metric_log(_\\d+)?$'))
  WHERE event_date >= toDate(t0) AND event_time >= t0 AND event_time < t0 + INTERVAL 24 HOUR
  GROUP BY t5)
SELECT
  (SELECT arrayStringConcat(arrayMap(i -> if(mapContains(mp, t0 + i * 300), toString(round(mp[t0 + i * 300], 1)), ''), range(288)), ',')
   FROM (SELECT mapFromArrays(groupArray(t5), groupArray(v)) AS mp FROM cpu)) AS cpu_5m,
  (SELECT arrayStringConcat(arrayMap(i -> if(mapContains(mp, t0 + i * 300), toString(round(mp[t0 + i * 300], 1)), ''), range(288)), ',')
   FROM (SELECT mapFromArrays(groupArray(t5), groupArray(v)) AS mp FROM ram)) AS ram_5m
```

Don't average CPU over the 5 minutes: a 3-minute spike averaged over 5 loses a third of its
height.

Job markers for the same window: each run of the spiking scheduled view (`query_start_time`,
`query_duration_ms` from Q10b's filter) and each big merge (`event_time - duration_ms`,
`duration_ms` from Q10c's filter). A merge's `event_time` is when it ended.

### Q10f Storage health: parts and merges

From `system.part_log` and `system.asynchronous_metric_log`, on the service that inserts.
Answers "is the storage layer keeping up, and what does it cost?". Nothing here reads data.

Totals over a day:

```sql
SELECT round(countIf(event_type = 'NewPart') / 86400, 1) AS new_parts_per_s,
       round(countIf(event_type = 'MergeParts') / 86400, 1) AS merges_per_s,
       round(avgIf(length(merged_from), event_type = 'MergeParts'), 1) AS parts_per_merge,
       quantileIf(0.5)(duration_ms, event_type = 'MergeParts') AS p50_ms,
       quantileIf(0.99)(duration_ms, event_type = 'MergeParts') AS p99_ms,
       countIf(error != 0) AS errors,
       countIf(event_type = 'MutatePart') AS mutations,
       round(sumIf(ProfileEvents['OSCPUVirtualTimeMicroseconds'], event_type = 'MergeParts') / 1e6 / 86400, 2) AS merge_cores_avg,
       round(maxIf(peak_memory_usage, event_type = 'MergeParts') / pow(1024, 3), 2) AS merge_peak_gib,
       round(sumIf(size_in_bytes, event_type = 'NewPart') / pow(1024, 3) / 24, 1) AS new_gib_per_h
FROM PLOG
WHERE event_time > now() - INTERVAL 1 DAY
```

Busiest hour for merge CPU (`merge_cores_avg` hides spikes):

```sql
SELECT toStartOfHour(event_time) AS h,
       round(countIf(event_type = 'NewPart') / 3600, 1) AS new_per_s,
       round(sumIf(ProfileEvents['OSCPUVirtualTimeMicroseconds'], event_type = 'MergeParts') / 1e6 / 3600, 2) AS merge_cores
FROM PLOG
WHERE event_time > now() - INTERVAL 1 DAY
GROUP BY h
ORDER BY merge_cores DESC
LIMIT 5
```

Per table, last hour:

```sql
SELECT table,
       round(countIf(event_type = 'NewPart') / 3600, 2) AS new_per_s,
       round(countIf(event_type = 'MergeParts') / 3600, 2) AS merges_per_s,
       round(avgIf(length(merged_from), event_type = 'MergeParts'), 1) AS parts_per_merge,
       quantileIf(0.95)(duration_ms, event_type = 'MergeParts') AS p95_merge_ms,
       maxIf(duration_ms, event_type = 'MergeParts') AS max_merge_ms,
       round(sumIf(ProfileEvents['OSCPUVirtualTimeMicroseconds'], event_type = 'MergeParts') / 1e6 / 3600, 2) AS merge_cores,
       round(sumIf(size_in_bytes, event_type = 'MergeParts') / pow(1024, 3), 1) AS merged_gib,
       countIf(error != 0) AS errors
FROM PLOG
WHERE event_time > now() - INTERVAL 1 HOUR AND database NOT IN ('system', 'INFORMATION_SCHEMA')
GROUP BY table
ORDER BY merge_cores DESC
LIMIT 40
```

Part-count trend, for the sparkline. Flat means merges keep up:

```sql
SELECT toStartOfHour(event_time) AS h,
       metric,
       round(max(value)) AS max_v,
       round(avg(value)) AS avg_v
FROM AMLOG
WHERE event_time > now() - INTERVAL 1 DAY
  AND metric IN ('MaxPartCountForPartition', 'TotalPartsOfMergeTreeTables')
GROUP BY h, metric
ORDER BY metric, h
```

What the errors are:

```sql
SELECT database, table, event_type, errorCodeToName(error) AS err, count() AS n,
       substring(any(exception), 1, 140) AS msg
FROM PLOG
WHERE event_time > now() - INTERVAL 1 DAY AND error != 0
GROUP BY database, table, event_type, err
ORDER BY n DESC
LIMIT 10
```

`INSERT_WAS_DEDUPLICATED` on `NewPart` isn't a failure: a writer sent a block identical to a
recent one and ClickHouse dropped it. Report it as wasted work. Failed `MergeParts` or
`MutatePart` rows are real problems. The slowest merges are often on `system` log tables:
leave those out of the report.

**Fallback without `part_log`: new-part rate from the query log.**

A fallback for when `system.part_log` can't be read: every insert flush writes one part per
target, plus one per MV it fires. Prefer the queries above, which measure parts and merges directly. A
high part rate alone doesn't mean merges are expensive: dozens of new parts a second can
cost only about a core of merging.

```sql
SELECT extract(query, '(?i)INSERT\\s+INTO\\s+([\\w.`]+)') AS target,
       round(count() / 3600, 2) AS writes_per_s,
       round(avg(length(views)), 1) AS mvs,
       round(count() * (1 + avg(length(views))) / 3600, 1) AS new_parts_per_s,
       round(quantile(0.5)(written_rows)) AS p50_rows
FROM QLOG
WHERE event_time > now() - INTERVAL 1 HOUR AND type = 'QueryFinish'
  AND (query_kind = 'AsyncInsertFlush'
       OR (query_kind = 'Insert' AND Settings['async_insert'] != '1'))
GROUP BY target
ORDER BY new_parts_per_s DESC
LIMIT 30
```

Count the server-side flush, not the client's async `Insert`, which writes nothing itself.
`partitions` is empty on async flushes, so this assumes one partition per flush.

## Q11 Readers: what stops each one scaling down

Run on each reader service. On a service whose replicas restart often, swap `QLOG` for
`clusterAllReplicas('default', merge('system', '^query_log(_\\d+)?$'))` and the metric logs
likewise; the merge can take a minute.

### Q11a Size it actually ran at

```sql
SELECT toStartOfHour(event_time) AS hr,
       uniqExact(hostname) AS replicas,
       maxIf(value, metric = 'CGroupMaxCPU') AS vcpu,
       round(maxIf(value, metric = 'CGroupMemoryTotal') / 1073741824) AS gib
FROM AMLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
  AND metric IN ('CGroupMaxCPU', 'CGroupMemoryTotal')
GROUP BY hr ORDER BY hr
```

`replicas` counts every replica that logged in the hour, so an hour with a resize shows the
old and new sets together (up to double). More replicas than the service has means it was
resized: list that hour by `hostname` to see each set's size and time span.

Compare with the service's autoscaling range (`minReplicaMemoryGb`, `maxReplicaMemoryGb` from the
services list). A service at its maximum all day is the headline: it can't shrink, and if
it binds on CPU it can't grow either.

### Q11b Query shapes: in total and per run

```sql
SELECT if(log_comment != '', splitByChar(' ', log_comment)[1],
          concat(user, '/', splitByChar(' ', client_name)[1])) AS who,
       normalized_query_hash AS shape,
       count() AS runs,
       round(sum(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6 / 86400, 2) AS cores_total,
       round(quantile(0.5)(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6, 2) AS cpu_s_per_run,
       round(max(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6, 1) AS max_cpu_s,
       round(quantile(0.5)(memory_usage) / 1048576) AS mib_per_run,
       round(max(memory_usage) / 1073741824, 2) AS max_gib,
       countIf(exception_code = 241) AS memory_limit_errors,
       any(arrayStringConcat(arraySlice(tables, 1, 3), ',')) AS tables_read
FROM QLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
  AND type IN ('QueryFinish', 'ExceptionWhileProcessing') AND is_initial_query AND query_kind = 'Select'
GROUP BY who, shape ORDER BY cores_total DESC LIMIT 12
```

Run it twice: ordered by `cores_total` (what the count adds up to) and with
`HAVING max_gib > 3 ORDER BY max_gib DESC` (the heaviest single runs). Name shapes by the
caller and the main table, not by the hash.

### Q11c What runs at a peak

Find the peaks first, then look at the queries running on that replica at that moment:

```sql
SELECT hostname AS h, toStartOfHour(event_time) AS hr,
       argMax(event_time, CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) AS peak_at,
       round(max(CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) / 1073741824, 1) AS gib
FROM MLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
GROUP BY h, hr ORDER BY gib DESC LIMIT 10
```

```sql
SELECT log_comment, query_start_time, query_duration_ms, round(memory_usage / 1073741824, 1) AS gib
FROM QLOG
WHERE event_date >= today() - 1 AND type IN ('QueryFinish', 'ExceptionWhileProcessing')
  AND hostname = '<h>'
  AND query_start_time <= toDateTime('<peak_at>') AND event_time >= toDateTime('<peak_at>')
ORDER BY memory_usage DESC LIMIT 5
```

Correlated subqueries aren't enabled by default, so run the second query once per peak.
When peaks repeat on a beat, list every run of the suspect job (`log_comment LIKE '<job>%'`)
and check the times line up. For CPU bursts, sum CPU per 5 or 10 minutes per caller and keep
the windows where one caller jumps far above its average.

### Q11d CPU outside queries

```sql
SELECT round(sum(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6 / 86400, 1) AS query_cores
FROM QLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
  AND type IN ('QueryFinish', 'ExceptionWhileProcessing')
```

Compare with the cgroup CPU from Q10a summed over replicas. A gap of more than about a
fifth is work outside queries (connections, background tasks, caches). The logs don't say
which, so report the size of the gap only.

### Q11e What the autoscaler sees

ClickHouse Cloud's vertical autoscaler (per its "smarter auto-scaling" write-up) smooths CPU
per replica as a 10-minute rolling median, takes the peak across replicas in each window,
aims for about 53% utilisation (`new vCPU = peak / 0.53`), scales up past 75% of the current
vCPU and down only when the 3-hour peak is under 37.5%. Reproduce its CPU signal:

```sql
WITH m AS (
  SELECT hostname AS h, toStartOfMinute(event_time) AS t,
         avgIf(value, metric = 'CGroupUserTime') + avgIf(value, metric = 'CGroupSystemTime') AS cores
  FROM clusterAllReplicas('default', merge('system', '^asynchronous_metric_log(_\\d+)?$'))
  WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
    AND metric IN ('CGroupUserTime', 'CGroupSystemTime')
  GROUP BY h, t),
r AS (SELECT h, t, median(cores) OVER (PARTITION BY h ORDER BY t ROWS BETWEEN 9 PRECEDING AND CURRENT ROW) AS med10 FROM m),
w AS (SELECT toStartOfInterval(t, INTERVAL 3 HOUR) AS win, max(med10) AS peak FROM r GROUP BY win)
SELECT round(max(peak), 1) AS peak_24h, round(min(peak), 1) AS lowest_3h_peak,
       groupArray(round(peak, 1)) AS peak_by_3h
FROM (SELECT * FROM w ORDER BY win)
```

Read it against the replica's vCPU (Q11a):
- every 3-hour peak above `0.375 × vCPU`: it can't scale down. Find what makes each peak
  (Q11c); if one window without a given job falls under the line, that job holds the size.
- `peak / 0.53` above the maximum: it would grow if allowed; it is capped.
- some windows under the line but it stays: the configured minimum holds it.

The memory side uses query memory, resident memory and OOM events with unpublished
multipliers, so estimate RAM as its peak (Q10a) plus about 10% and say it is an estimate.

### Q11f Cache: size, fill and hits

The local disk cache in front of object storage is sized with the replica: a fixed amount
per vCPU, the same on every service checked (`FilesystemCacheCapacity / CGroupMaxCPU` shows
it for yours), so shrinking a replica shrinks its cache.
The autoscaler doesn't look at cache misses.

```sql
SELECT metric, round(max(value) / 1073741824) AS gib
FROM AMLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 1 HOUR
  AND metric IN ('FilesystemCacheCapacity', 'FilesystemCacheBytes', 'CGroupMaxCPU')
GROUP BY metric
```

```sql
SELECT round(sum(ProfileEvents['CachedReadBufferReadFromCacheBytes']) / 1099511627776 / 24, 2) AS from_cache_tib_h,
       round(sum(ProfileEvents['CachedReadBufferReadFromSourceBytes']) / 1099511627776 / 24, 2) AS from_storage_tib_h,
       round(sum(ProfileEvents['PageCacheHits']) / greatest(1, sum(ProfileEvents['PageCacheHits']) + sum(ProfileEvents['PageCacheMisses'])), 3) AS ram_page_cache_hit,
       round(sum(ProfileEvents['OSReadChars']) / 1099511627776 / 24, 2) AS os_read_tib_h,
       round(sum(ProfileEvents['OSReadBytes']) / 1099511627776 / 24, 2) AS os_disk_tib_h
FROM QLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR AND type = 'QueryFinish'
```

**Turnover: will a smaller cache hurt?** How long data stays in the disk cache before it is
evicted is the best single sign. Per replica, divide the cache capacity by the bytes written
into it per hour:

```sql
SELECT round(sum(ProfileEvent_CachedReadBufferCacheWriteBytes) / 1073741824 / 24 / uniqExact(hostName())) AS written_gib_h_per_replica,
       round(sum(ProfileEvent_FilesystemCacheEvictedBytes) / 1073741824 / 24 / uniqExact(hostName())) AS evicted_gib_h_per_replica,
       round(sum(ProfileEvent_CachedReadBufferReadFromSourceBytes) / greatest(1, sum(ProfileEvent_CachedReadBufferReadFromSourceBytes) + sum(ProfileEvent_CachedReadBufferReadFromCacheBytes)), 3) AS disk_miss,
       round(sum(ProfileEvent_OSReadBytes) / greatest(1, sum(ProfileEvent_OSReadChars)), 3) AS ram_miss
FROM MLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 24 HOUR
```

`capacity / written_gib_h_per_replica` is how many hours data stays. Hours, with real misses:
high risk, since a smaller cache keeps data for proportionally less time. A day or more with
almost no misses: low risk. Nothing evicted but misses anyway: the cache never fills,
usually because replicas restart; misses are cold starts. Group by hour to see whether
misses rise with traffic.

- A cache always fills up over time, so "full" alone means nothing; read it with misses.
  Full with no misses: the hot data fits, and if RAM also serves most local reads, the hot
  part fits in RAM and most of the disk cache is cold.
- Cache full and a real share of bytes still from storage: the working set is bigger than
  the cache, and a smaller replica will miss more. Group the second query by caller to find
  which queries are cache-bound.
- Cache not full: the working set fits with room, but a cache filled since the last
  restart says little on a service whose replicas are replaced often.
- `PageCacheBytes` (Q10a) is the in-memory page cache some services use instead; it gives
  way under memory pressure.
- `OSReadChars` far above `OSReadBytes` means the OS page cache serves most local reads:
  `1 - OSReadBytes / OSReadChars` is its hit share. That cache lives in the RAM ClickHouse
  isn't using, so "unused" RAM isn't idle, and a smaller replica shrinks it along with the
  disk cache. Its size isn't reported (the container memory metric leaves it out), so give
  the hit share and don't estimate the size. Label the free part of a RAM bar as "free for
  ClickHouse, used meanwhile to cache files", never "unused".

### Q11g Example query for a row

By shape hash from Q11b. `formatQueryOrNull` lays it out; the regex cuts long number arrays
such as embedding vectors.

```sql
SELECT normalized_query_hash AS shape,
       substring(replaceRegexpAll(coalesce(formatQueryOrNull(any(query)), any(query)),
                 '\\[(-?[0-9.e]+, ){5}[^\\]]*\\]', '[ …long array… ]'), 1, 4000) AS example,
       max(length(query)) AS full_length
FROM QLOG
WHERE event_date >= today() - 1 AND event_time >= now() - INTERVAL 6 HOUR AND type = 'QueryFinish'
  AND normalized_query_hash IN (<hash>, <hash>)
GROUP BY shape
```

For the run behind a peak, take `argMax(query, memory_usage)` (and `argMax(query_start_time,
memory_usage)` for its time) instead of `any(query)`: the same shape can run with different
parameters, and the heavy run is the one that matters. Scheduled views log their refresh as
an insert with `log_comment = 'refresh of <view>'`.

Query text is log data, but it carries the literals the app sent (IDs, addresses). Show it
as it is only on a private page; shorten or mask literals before sharing more widely.

### Q11h Would a smaller cache bottleneck?

**1. Miss rate at the sizes it has actually run at.** Autoscaled services move between
sizes, and the rotated logs often go back weeks. This is the strongest evidence:

```sql
WITH sz AS (
  SELECT hostname AS h, toStartOfHour(event_time) AS hr, max(value) AS vcpu
  FROM clusterAllReplicas('default', merge('system', '^asynchronous_metric_log(_\\d+)?$'))
  WHERE event_date >= today() - 40 AND metric = 'CGroupMaxCPU'
  GROUP BY h, hr),
mx AS (
  SELECT hostname AS h, toStartOfHour(event_time) AS hr,
         sum(ProfileEvent_CachedReadBufferReadFromSourceBytes) AS miss,
         sum(ProfileEvent_CachedReadBufferReadFromCacheBytes) AS hit,
         sum(ProfileEvent_OSReadBytes) AS osb, sum(ProfileEvent_OSReadChars) AS osc
  FROM clusterAllReplicas('default', merge('system', '^metric_log(_\\d+)?$'))
  WHERE event_date >= today() - 40
  GROUP BY h, hr)
SELECT sz.vcpu AS vcpu, uniqExact(mx.hr) AS hours, min(mx.hr) AS first_hr, max(mx.hr) AS last_hr,
       round(sum(miss) / greatest(1, sum(miss) + sum(hit)), 3) AS disk_miss,
       round(sum(osb) / greatest(1, sum(osc)), 3) AS ram_miss
FROM mx INNER JOIN sz USING (h, hr)
GROUP BY vcpu ORDER BY vcpu
```

Report hours and dates per size: a size seen for a few hours right after a resize is a
cold-start reading, not a steady state. Periods differ in traffic and query mix; say so.
Per-query latency by size works only while the query shapes stayed the same: check that
the `normalized_query_hash` exists in both periods before comparing.

**2. How much of the cache is reread.** `system.filesystem_cache` lists every cached
segment with its hit count. One physical cache can appear under several `cache_name`s with
identical numbers; read one.

```sql
SELECT cache_name, round(sum(size) / 1073741824 / uniqExact(hostName())) AS gib_per_replica,
       round(sumIf(size, cache_hits = 0) / sum(size), 2) AS never_reread,
       round(sumIf(size, cache_hits >= 50) / sum(size), 2) AS reread_50plus
FROM clusterAllReplicas('default', system.filesystem_cache)
WHERE kind = 'Regular'
GROUP BY cache_name
```

Mostly never reread: the extra cache holds cold data and a smaller one loses little. Mostly
reread many times within the turnover time: the cache holds hot data and a smaller one
throws it out. This scans every cached segment and can take a minute; skip it on a service
that is CPU-saturated.

**3. Turnover** (above): supporting evidence only.

### Q11i Can it idle?

Idle scaling needs a gap with no queries longer than the idle timeout. This lists the
longest gaps between your own queries and who ended each one.

```sql
SELECT gap_start, gap_end, dateDiff('second', gap_start, gap_end) AS gap_s, woke_by
FROM
(
    SELECT event_time AS gap_end,
           lagInFrame(event_time) OVER (ORDER BY event_time
               ROWS BETWEEN 1 PRECEDING AND CURRENT ROW) AS gap_start,
           if(log_comment != '', log_comment, user) AS woke_by
    FROM QLOG
    WHERE event_time > now() - INTERVAL 1 DAY AND type = 'QueryStart'
      AND user NOT LIKE '%-internal' AND user != ''
)
WHERE gap_start > toDateTime(0)
ORDER BY gap_s DESC
LIMIT 10
```

The first query after a restart is often `dictionary_user` loading dictionaries. If Q0
shows the current log starting today, the service restarted or woke from idle: run this on
`merge('system', '^query_log(_\\d+)?$')` to see a full day.

Only for quiet services. On a busy one the longest gap is seconds: it never idles.

### Q11j Sizes outside the configured range

Works on any service, the writer included. The services list gives only today's range, so
compare each replica-minute's size with today's maximum (`maxReplicaMemoryGb / 4` vCPU). Set
`max_vcpu` and the start date. Minutes above the maximum are paid for whether used or not.
Buckets run noon to noon so a night's scale-up stays in one row; the bucket's date is the
evening it started.

```sql
WITH 8 AS max_vcpu,
c AS (
  SELECT hostname AS h, toStartOfMinute(event_time) AS t,
         avgIf(value, metric = 'CGroupUserTime') + avgIf(value, metric = 'CGroupSystemTime') AS cores,
         maxIf(value, metric = 'CGroupMaxCPU') AS vcpu
  FROM clusterAllReplicas('default', merge('system', '^asynchronous_metric_log(_\\d+)?$'))
  WHERE event_date >= today() - 3
    AND metric IN ('CGroupUserTime', 'CGroupSystemTime', 'CGroupMaxCPU')
  GROUP BY h, t),
m AS (
  SELECT hostname AS h, toStartOfMinute(event_time) AS t,
         max(CurrentMetric_MemoryTracking - CurrentMetric_PageCacheBytes) / 1073741824 AS ram
  FROM clusterAllReplicas('default', merge('system', '^metric_log(_\\d+)?$'))
  WHERE event_date >= today() - 3
  GROUP BY h, t),
j AS (
  SELECT c.h AS h, c.t AS t, c.cores AS cores, c.vcpu AS vcpu, m.ram AS ram,
         median(c.cores) OVER (PARTITION BY c.h ORDER BY c.t ROWS BETWEEN 9 PRECEDING AND CURRENT ROW) AS med10
  FROM c INNER JOIN m ON c.h = m.h AND c.t = m.t)
SELECT toDate(t - INTERVAL 12 HOUR) AS evening, h,
       round(countIf(vcpu > max_vcpu) / 60, 1) AS hours_above_max,
       min(if(vcpu > max_vcpu, t, NULL)) AS from_t,
       max(if(vcpu > max_vcpu, t, NULL)) AS to_t,
       max(vcpu) AS top_vcpu,
       round(sumIf(vcpu, vcpu > max_vcpu) / 60) AS vcpu_hours_paid,
       round(sumIf(cores, vcpu > max_vcpu) / 60, 1) AS core_hours_used,
       round(maxIf(med10, vcpu > max_vcpu), 1) AS peak_med10,
       round(maxIf(ram, vcpu > max_vcpu), 1) AS peak_ram_gib
FROM j
GROUP BY evening, h
HAVING hours_above_max > 0
ORDER BY evening, h
```

Reading it:
- `from_t` at the same minute on several days (say 22:01 every evening) is a **schedule**. A
  single step, above the maximum before some hour and never after, is a **range that was
  changed** in the window. Rotated logs reach back further than the services list: say which
  it is, and that the logs don't say who set it.
- Each set of replicas is its own row, since every resize brings new `hostname`s. Read the
  rows in `from_t` order to see the sequence (8 Dec: 3 × 30 vCPU at 22:01, 3 × 16 at 22:19,
  3 × 30 at 22:59). Rows that overlap by a few minutes are a handover; both sets are running.
- `core_hours_used / vcpu_hours_paid` is the share used. Sum the paid and used hours over the
  rows for the total.
- One replica with a high `peak_med10` and the others low means the work lands on one
  replica: a query runs on one replica, but every replica gets scaled.
- `peak_med10 / 0.53` is the size the autoscaler would choose for the busiest replica. A
  `peak_med10` under `0.375 × top_vcpu` would let even that replica scale down.
- `peak_ram_gib` against `top_vcpu × 4` GiB says whether memory needed the size.
- Scales over 3 days in about a minute on a busy writer. Keep the window short.

**The size each run of a job got.** Before writing that a job can't fit, join its runs to the
size of the replica they ran on, by `hostname` on both logs (see Conventions).

```sql
WITH runs AS (
  SELECT hostname AS h, query_start_time AS started, errorCodeToName(exception_code) AS err,
         round(memory_usage / 1073741824, 1) AS query_gib
  FROM clusterAllReplicas('default', merge('system', '^query_log(_\\d+)?$'))
  WHERE event_date >= today() - 7 AND type IN ('QueryFinish', 'ExceptionWhileProcessing')
    AND is_initial_query AND query_kind = 'Insert' AND query LIKE '%<model or table>%'),
sz AS (
  SELECT hostname AS h, toStartOfMinute(event_time) AS t,
         maxIf(value, metric = 'CGroupMaxCPU') AS vcpu,
         round(maxIf(value, metric = 'CGroupMemoryTotal') / 1073741824) AS replica_gib
  FROM clusterAllReplicas('default', merge('system', '^asynchronous_metric_log(_\\d+)?$'))
  WHERE event_date >= today() - 7 AND metric IN ('CGroupMaxCPU', 'CGroupMemoryTotal')
    AND (hostname, toStartOfMinute(event_time)) IN (SELECT h, toStartOfMinute(started) FROM runs)
  GROUP BY h, t)
SELECT runs.started, runs.err, runs.query_gib, sz.vcpu, sz.replica_gib
FROM runs LEFT JOIN sz ON runs.h = sz.h AND toStartOfMinute(runs.started) = sz.t
ORDER BY runs.started
```

Every run on a size above the maximum and finishing means the job is covered: report it as
Fine and judge the scale-up instead. Runs that are missing on a day mean the job never started:
look for a failed upstream step in the same job, not for a memory error on this one. Empty
`vcpu` means that replica's metric log is gone. This takes about 2 minutes over 7 days on a
busy writer.

## Q12 What this read cost

Run last on each service, with the time you started. It counts your own queries: the login
the tool connects as, from the start of the run.

```sql
SELECT count() AS queries,
       round(sum(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6) AS cpu_s,
       round(max(ProfileEvents['UserTimeMicroseconds'] + ProfileEvents['SystemTimeMicroseconds']) / 1e6) AS max_cpu_s,
       round(max(query_duration_ms) / 1000) AS max_s,
       round(max(memory_usage) / 1073741824, 2) AS max_gib,
       round(sum(read_bytes) / pow(1024, 3)) AS gib_read,
       countIf(exception_code != 0) AS failed
FROM clusterAllReplicas('default', merge('system', '^query_log(_\\d+)?$'))
WHERE event_date >= toDate('<start>') AND event_time >= toDateTime('<start>')
  AND type != 'QueryStart' AND is_initial_query AND user = currentUser()
```

Put one line per service under the blind spots: "This read: N queries, N CPU-seconds, heaviest
N CPU-seconds and N GiB". If the same login is shared with people or other tools, the count
includes them; say so.
