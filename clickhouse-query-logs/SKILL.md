---
name: clickhouse-query-logs
description: Reconstruct how a ClickHouse service or Cloud warehouse is used — what each compute service is for, who writes, who reads, which tables feed which, what runs on a schedule, how healthy parts and merges are, and what stops each service scaling down (CPU, memory, spikes, cache) — using only ClickHouse's own system logs and metrics (query_log, query_views_log, part_log, metric_log, asynchronous_metric_log, filesystem_cache), never table data. Presents it as a short page with service cards, a data-flow diagram and per-service deep dives. Use for "what is using this ClickHouse", "map our ClickHouse usage", "predict the architecture from query logs", "who reads/writes table X", "why can't this service scale down", or "what does this service look like from the outside".
allowed-tools: mcp__clickhouse__get_organizations, mcp__clickhouse__get_services_list, mcp__clickhouse__run_select_query, mcp__grafana__list_datasources, mcp__grafana__query_sql, Bash(clickhouse:*), Write
---

# ClickHouse architecture from system logs

Predict the architecture around a ClickHouse service from what ClickHouse records about
itself, the way an outsider would who can watch the traffic and the storage engine but
can't open the data.

## The one rule: system logs and metrics only

The skill has no access to the data itself. Its evidence is what ClickHouse records about
its own work:

| Source | What it gives |
|---|---|
| `system.query_log` (and rotated `query_log_<N>`) | Every query: who, from where, which tables, rows, bytes, CPU, memory, cache hits, errors |
| `system.query_views_log` | Which table each materialized view writes, and what each view run costs |
| `system.part_log` | Every new part, merge, removal and mutation, with timings, CPU, memory and errors |
| `system.metric_log` | Per-second server counters: memory in use, page cache size, cache reads and evictions |
| `system.asynchronous_metric_log` | Container CPU and memory, replica size, part counts, cache capacity |
| `system.filesystem_cache` | What the local disk cache holds and how often each piece was reread (no data) |

- **Never read table contents.** No `SELECT` from user tables, not even a `LIMIT 1` sample.
- **Don't read** `system.tables` / `system.columns` / `system.clusters`, the repo, DDL files,
  configs, manifests, dashboards, docs, Slack, or memory notes. The point is a prediction
  from observed behaviour. Anything else contaminates it.
- Table names, view names and engines must come from log columns or from the text of
  logged queries, including logged DDL.
- **One exception: service settings.** Service names, replica count, min/max replica memory
  and idle-scaling settings (from `get_services_list` or the console) say where to connect
  and what size is being explained. Quote them.
- **What a service is *for* often isn't in the logs.** Describe what the log does show, in
  mechanism form, and mark the purpose `?` for the user to confirm. Never fill it in from
  outside knowledge. Docs about a system are often wrong about which service reads what;
  the logs aren't.
- If the user later asks how the prediction compares to reality, that's a separate step they
  start. Don't offer ground truth you went and looked up.

## Step 0: Connect

The user names the service, or you ask which one. Then pick the first path that works:

| Path | How | Limits |
|---|---|---|
| ClickHouse Cloud MCP | `get_organizations` → `get_services_list` → `run_select_query(serviceId, ...)` | Only services the identity can see. A session can have two ClickHouse servers (`mcp__clickhouse__*` and the claude.ai ClickHouse connector) signed in as different accounts: try both. Still only a personal org → ask the user to sign in with the work account via `/mcp`. |
| Grafana | `list_datasources(type="clickhouse")` → `query_sql(datasourceUid, ...)` | Default 100 rows, max 1000. Often a ~14–60 s `max_execution_time`. The Grafana reader may lack `SELECT ON system.query_log` (code 497). |
| CLI | `clickhouse client --host ... --secure -q "..."` | Needs credentials from the user. Never ask them to paste a password into chat. |

**ClickHouse Cloud warehouses.** Services that share a `dataWarehouseId` share storage, but
each keeps its own logs. Inserts, views and merges happen on the writer service; each
read-only service sees only its own readers. Run the passes on every running service in the
warehouse and merge the results. Don't wake idle services just to read their logs: list
them as unread.

Probe with the coverage query (Q0 in [references/queries.md](references/queries.md)). If it fails:
- 497 / ACCESS_DENIED → this login can't see the logs. Try another path or ask for a user that can.
- DNS / host errors → the datasource is dead. Move on.
- `clusterAllReplicas` fails → use plain `system.query_log` and note that only one replica's
  queries were seen.

## Step 1: Pick the window and the base filter

- Default window: **last 24 h** for traffic, **last 7 days** for rare things (DDL, inserts,
  backfills, weekly jobs) and for any claim that a service *never* reads a table.
- Above ~100 queries/s, use 1 h windows for the per-table passes (Q0 says how to size this).
- Every query filters on `event_date` / `event_time` first.
- Base filter: `type != 'QueryStart'` (one row per query) and `is_initial_query = 1`.
- Wrap tables as `clusterAllReplicas('default', system.<log>)`. On ClickHouse Cloud the
  cluster is `default` and each replica keeps its own log. When replicas restart often, the
  logs rotate: read them with `merge('system', '^<log>(_\\d+)?$')`.
- Don't run heavy scans (rotated-log history, `system.filesystem_cache`) on a service that
  is already CPU-saturated.

**Platform noise.** On ClickHouse Cloud, users ending in `-internal` and the empty user `''`
are the vendor's control plane. Count them once in a "platform" bucket, then exclude them
with `user NOT LIKE '%-internal' AND user != ''`.

## Step 2: Run the passes

Run them from [references/queries.md](references/queries.md). Each pass answers one
question. Run independent ones in parallel.

| Pass | Question it answers |
|---|---|
| Q0 Coverage | How many replicas, which version, how far back the log goes, how often it rotates |
| Q1 Actors | Who connects: users × client libraries × interfaces × client IPs (private vs public) |
| Q2 Service tags | Which named services sit behind a shared user (`log_comment`, leading `/* ... */` comments) |
| Q3 Writes | Which tables are written, by whom, how often, in what batch size, sync or async. Plus the standard per-writer stats |
| Q4 Derived data | MVs fired by inserts, what each MV writes, scheduled (refreshable) views and what they re-read |
| Q5 Reads | Actor × table matrix: who reads what, how much, how fast |
| Q6 Cadence | Which query shapes run on a fixed period (crons, pollers, alert rules) vs on demand |
| Q7 Edges | Table functions (s3, url, postgresql, mysql, remote, iceberg ...) and dictionaries |
| Q8 Change | DDL, mutations, `OPTIMIZE`, `EXCHANGE`, `TRUNCATE`: migrations and backfills |
| Q9 Health | Errors per actor, and the heaviest query shapes |
| Q10 Writer | What stops the writer scaling down: real CPU and RAM per replica, view cost and spikes, merges by kind, parts per second and batching, storage health, chart series |
| Q11 Readers | What stops each reader scaling down: the size it ran at, the autoscaler's view, query shapes by total and per-run cost, what runs at each peak, cache hits and risk, example queries, whether it can idle |

After a pass, drill into anything surprising with the `normalized_query_hash` and one sample
`query` (truncated). Keep result sets small: aggregate, `LIMIT`, and never select whole
`query` texts in bulk.

## Step 3: Turn signals into components

Name each component from evidence. Use these readings:

**Who is it?**

| Signal | Reading |
|---|---|
| `http_user_agent` starts `grafana/` | Grafana dashboards and alert rules |
| `client_name` `clickhouse-go/...` with `lv:go/1.x` | A Go service |
| `clickhouse-js ... lv:nodejs/vN`, `clickhouse-connect`, `clickhouse-jdbc`, `clickhouse-rs` | A Node / Python / JVM / Rust service or BI tool. The `lv:` part gives the runtime version |
| `sql-console`, `sqlui`, `DBeaver`, `DataGrip`, `clickhouse-client`, `mcp-cloud-server` | A human. Report a count of humans, never their names or emails |
| User or comment containing `dbt` | dbt. Model names are the tables it writes |
| `log_comment` like `service.func` | The service's own name for itself. Group by its prefix. The function names say what it does |
| `log_comment` is 16 hex chars, new on almost every query | A per-request ID, not a name. Group these together and identify the caller by tables, protocol and IPs |
| 16-hex `log_comment` + HTTP + no client library in the UA + hundreds of **public** client IPs | An edge runtime (for example Cloudflare Workers passing `cf-ray`, using `fetch`) serving user requests. Each request builds a new connection |
| `user` starts `clickpipe:` | A ClickPipe. UA `clickpipes/v1 (type:<kind>` names the source (redpanda, kafka, s3). Inserts into `_peerdb_raw_mirror_*` loaded via `s3()` mean a Postgres CDC pipe |
| `client_name = 'refreshable materialized view'`, or `log_comment` `refresh of <view>` | A scheduled rebuild. `user` is its definer, often a person's login |
| `query_kind = 'AsyncInsertFlush'`, `initial_address` `0.0.0.0` | The server-side flush of async inserts. Not a separate client |
| Periodic `SELECT` by `dictionary_user` / `default` of a whole small table | A dictionary source refresh. Find the dictionary name in `used_dictionaries` of other queries |
| `_temporary_and_external_tables._tmp_*` in `tables` | The client ships data with the query (large IN lists as external tables) |
| One user, many unrelated `log_comment` prefixes | Shared credentials across services |

**Client IPs are not pods.** `initial_address` is the address ClickHouse saw:
- **Private** (10/8, 172.16/12, 192.168/16, usually through a private endpoint) → roughly
  one per pod or host. Usable as a rough count, labelled Inferred.
- **Public** → a NAT gateway or an edge network. Many pods can share one, and one app can
  span many. It says how many egress points there are, nothing about pods.
- Don't put pod or IP counts in the report. They mislead more than they help.

**What does it do?**

| Signal | Reading |
|---|---|
| Insert, steady rate, p50 `written_rows` ≥ 1k, `Native` format | A batching sink (buffers then flushes) |
| Insert, many tiny batches, `async_insert = 1` | Streaming writers leaning on server-side buffering |
| Insert with `views` non-empty | A **raw table**: every insert also runs its MVs. Draw an edge per view |
| Insert with empty `views` | A **side table**: rows are stored and read as they are |
| `INSERT INTO a SELECT ... FROM b` on a fixed period | An ETL / rollup job: draw b → a |
| `CREATE TABLE ... AS SELECT`, `EXCHANGE TABLES`, `RENAME` | Rebuild-and-swap jobs (dbt, backfills) |
| Read shape with 60 s gap and jitter ≈ 1 | A Grafana alert rule or a 1-minute poller |
| Many endpoints of one service at near-identical counts | A loop that re-queries every key on a timer. The fix is querying only what changed |
| Read bursts with 0 s gaps, then a pause | A dashboard refresh, one query per panel |
| Per-request IDs, point filters, low latency | An API serving user requests (user-facing) |
| A table that is read but never written in the window | Written somewhere this log can't see: another service in the warehouse, a ClickPipe, or a slower cadence than the window |
| A service with zero inserts | A read-only service, or a BI endpoint |
| `used_table_functions` has `s3` / `url` / `postgresql` / `mysql` / `remote` | An external system crosses here. Name its host or bucket from the query text, credentials redacted |
| Frequent `ALTER ... UPDATE/DELETE` | Mutation-driven upserts, a known pain point |
| Repeated `TIMEOUT_EXCEEDED` for one shape | A dashboard or job that outgrew its table |
| Repeated `MEMORY_LIMIT_EXCEEDED` for one shape | A query that needs more memory than a replica has. It sets a floor on the replica size |

**Storage (from Q10f)**

| Signal | Reading |
|---|---|
| Total parts and max parts per partition flat over 24 h | Merges keep up. Storage is healthy |
| Total parts climbing, or max parts per partition in the hundreds | Merges fall behind. Inserts will slow and then fail with `TOO_MANY_PARTS` |
| ~1 new part/s per table, one per MV target too | Each table flushes about once a second; a raw table with N views makes N+1 parts per flush |
| `INSERT_WAS_DEDUPLICATED` on `NewPart` | A writer re-sends identical blocks. Harmless, but wasted work: name the table and rate |
| One table with merges of minutes, or a large merged GiB/h | Its parts are big or its key churns. Name it |
| Failed merges or mutations | A real storage problem. Lead with it |

Tag every claim with a confidence:
- **Observed**: read directly off a log row or column.
- **Inferred**: follows from several signals agreeing.
- **Guess**: one weak signal. Say what would confirm it.

## Step 3b: What holds each service's size

**How sizing works on ClickHouse Cloud** (the facts every verdict rests on):
- A replica gets **1 vCPU per 4 GiB of RAM**. Neither can shrink without the other, so a
  service that barely uses its RAM can still be held up by CPU, and the other way round.
- Services **autoscale** between a minimum and maximum replica size. The size that matters
  is the one it actually ran at (Q11a), not the configured minimum.
- The **autoscaler** sizes for the **peak** of CPU smoothed as a 10-minute rolling median on
  the busiest replica, aims for about 53% CPU, scales up past 75% and down only when a
  3-hour peak stays under 37.5% of the vCPU, and takes whichever of CPU and memory asks for
  more (Q11e). Spikes longer than a few minutes therefore set the size; a quiet average
  doesn't help, and a one-minute blip doesn't count.
- **Measure from the container**, not the query log: CPU from the cgroup metrics, RAM with
  the page cache taken out (Q10a). Query-log CPU misses merges and work outside queries.
- **Two caches shrink with the replica**: the local disk cache (a fixed amount per vCPU) and
  the OS page cache in the RAM ClickHouse isn't using. The autoscaler ignores misses, so a
  smaller replica can get slower with no CPU or RAM signal (Q11f, Q11h).

**Then, per service:**
1. **Size it ran at** against its autoscaling range (Q11a). Sitting at the maximum or the
   minimum all day is the headline.
2. **What holds it**, from the autoscaler's view (Q11e): its configured minimum, its maximum,
   steady load, or a spiking job. Name the job; a 3-hour window without it that falls under
   the scale-down line proves it.
3. **What would bind next**: RAM's peak plus ~10% (the autoscaler's memory headroom isn't
   published), the biggest single query (Q11b), and the cache risk (Q11f, Q11h).
4. **Fill the checklist** for that service ([references/page.md](references/page.md)): each
   row names an actor and a number.

Verdicts are one of: **CPU binds** (steady load), **CPU spikes bind** (a named job),
**RAM binds**, **minimum binds** (it would shrink if allowed), with **at maximum** added
when it can't grow either.

Other signals worth reporting:
- **It never idles** (Q11i): the longest gap between queries is shorter than the idle
  timeout. Name who keeps waking it.
- **`MEMORY_LIMIT_EXCEEDED`** in Q9: something already hits the replica's limit. Name the
  shape and how often.
- **Scheduled views owned by a person's login**: they stop if that account goes away. Not a
  size issue; one line.

**Never visible:** the size of the RAM page cache (only its hit share is), dictionary sizes
and async-insert buffers. Name them when the visible load doesn't explain the size.

## Step 4: Write the page

Follow [references/page.md](references/page.md) for the layout: service cards, the
data-flow diagram, and one deep dive per compute layer with its CPU, RAM and cache block,
charts, checklist and example queries. In short:

1. **Title and one line**: what this ClickHouse is for, and that it was read from system logs.
2. **What each service is for**: one card per compute service.
3. **Where the data goes**: the data-flow diagram. Keep it light: the numbers live in the
   deep dives.
4. **Deep dive**: **Writer service**, then **Reader services**. Storage (parts, merges) sits
   in the writer's checklist, since the writer does the merging.
5. **Blind spots**, collapsed.

Keep it short and point form, with numbers on everything. If it will be shared, publish it
as an artifact; otherwise answer in the terminal with the same sections.

## Blind spots to always state

- **Retention.** Each log only covers Q0's `oldest` onwards, which can be hours after a
  restart or upgrade rotated it to `<log>_<N>`. Merge the rotated logs when they exist.
- **Per-service logs.** In a Cloud warehouse each compute service logs only its own work.
  Writes and merges appear on the writer; reads only on the service that ran them.
- **ClickPipes and Kafka engines** ingest without a client query; their tables just appear.
- **Replicas not reachable** through `clusterAllReplicas` are silent.
- **Static schema** (engines, sort keys, TTLs) is only visible if DDL ran inside the window.
- **The RAM page cache's size, dictionary sizes and insert buffers** aren't logged. Cache
  hit rates are.
- **Pods** can't be counted from client IPs behind NAT.
- **Comparing sizes over time** (cache misses at other sizes) is not a controlled test:
  traffic and query shapes differ between periods.
- **Intent.** The logs show what happens, not why. Name components by evidence, never by
  what you'd expect them to be called, and mark unknown purposes `?`.
