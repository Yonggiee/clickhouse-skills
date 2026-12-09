# The page

How to lay out the findings. The sizing rules behind every verdict are in SKILL.md, Step 3b;
the queries are in [queries.md](queries.md).

## Rules for the whole page

- **Short and point form.** Someone with no access should be able to tell what each service
  is for and how much it matters. Numbers on everything, no prose paragraphs.
- **Rates:** inserts per second; rows per second **and** per hour; queries per second; bytes
  read per hour. Use TiB/GiB, the units the logs count in.
- **Keep it consistent.** Every box, card or table row of one kind carries the same fields in
  the same order and the same units. One unit per measure for the whole page. The one
  exception is scheduled views, whose re-reads read naturally per day.
- **Sizes as a pair, per replica:** `3 × (32 GiB, 8 vCPU)`. Writing "24 vCPU" next to "32 GiB"
  with no link makes a service that barely uses its RAM look oversized.
- **A verdict says what holds the size**, never a setting. Settings such as idle scaling go
  in a note.
- **Plain words.** Say what a mechanism does instead of naming it ("clears expired rows by
  rewriting tens of millions of rows", not "TTL delete merge"; "views that run inside each
  insert", not "live-view targets").

Order: title and one line → service cards → data-flow diagram → deep dives (writer, then
readers) → blind spots, collapsed.

The blind spots end with the heavy passes skipped for lack of headroom (Q0b) and one line per
service on what the read cost (Q12): queries, CPU-seconds, the heaviest query and its memory.

## Service cards

One card per compute service, in this order: writer, user-facing readers, background
readers, then one card for all services that were asleep.

Each card:
- **Name** and an **importance** badge:
  - **Critical**: the only write path, or user-facing request traffic (per-request IDs,
    point lookups).
  - **High**: background services that other systems depend on.
  - **Unknown**: asleep or unread.
  - Say under the cards that importance is a judgement.
- **One line**: what the service is for, in plain words ("The only way data gets in.").
- **Three points**:
  1. **How it's used**, as a mechanism: who does what and where the result goes, in one
     sentence. "The X service recomputes per-item stats on a loop and publishes them to
     other services", not a list of tables. Build it from `log_comment` function names,
     tables and cadence. If the log can't say what the result is used for, end with `?`.
  2. **User-facing or background**, with the signal that shows it.
  3. **If down:** what stops or goes stale, in a few words.
- **Footer**: size it ran at · queries/s (inserts/s for the writer) · verdict.
- Asleep services: list them, say their use is unknown, and say why when the log of a
  running service shows who wakes them (for example a startup load that waits out a wake).

Before writing that a service reads or loads something, check it in Q5 over 7 days. If the
log doesn't show it, don't write it.

## The data-flow diagram

Every box and arrow comes from a query result. The diagram shows the mechanism: where rows
enter, where views get computed, what sits in storage, and which reader reads which group.

**Four columns, left to right:**

| Column | What goes in it | Taken from |
|---|---|---|
| Writers | One box per inserting actor, each with the same facts: **inserts/s**, **rows/s · rows/h**, **CPU cores · peak query memory**. No pod counts, no inserts per hour | Q3 writer stats |
| Writer service | Three stacked rows, **one line each**: **Inserts** (flush rate), **Live views** (count, "run inside each insert"), **Scheduled views** (count, period range, bytes re-read per day) | Q3, Q4 |
| Storage | Four groups, in this order, each **one line plus one example**, no table lists: **Side tables** ("stored once, looked up by apps"; dashed outline, tag "no views · read as is"), **Raw tables** ("events land here first"; tag "fire views on insert"), **Live views** (count, "updated on every insert"), **Scheduled views** (count, "rebuilt every <shortest> to <longest>") | Q3 `views`, Q4 |
| Reader services | One box per compute service in the standard reader box below | Q5, Q10a, Q11a, Q11e on each service |

**Raw vs side tables** is the distinction readers most often miss, so draw it: raw tables
sit directly above live views with an arrow labelled "every insert fires N views". Side
tables have no arrow out to views.

**Edges:**
- Writer → Inserts: one arrow per writer, thickness by insert rate.
- Inserts → Live views: a short arrow labelled "same block". Views run inside the insert,
  so they cost the writer's CPU, not the readers'.
- Writer rows → storage groups, labelled `writes only` (side), `writes + fires` (raw),
  `writes` (live views) and `replaces` (scheduled views).
- Storage → Scheduled views: one dashed arrow labelled `re-reads`, from the groups listed in
  the refreshable query's `sources`.
- Storage → reader service: one arrow per (group, reader service) pair in the Q5 matrix.
  Colour = the reader service. Thickness = its share of that service's reads. Drop pairs
  under ~1%.
- Anything not seen in the log is a dashed box marked `?`.

**Standard reader box**, the same for every reader service:

```
<service>                         <replicas> × (<GiB>, <vCPU>)    size it ran at
<app> · <q/s> · <cores>                     one line per app, biggest first
    <what it does, a few words>             optional, only when it helps
+ others · <q/s> · <cores>                  the tail, adding up to the total
──────────────────────────────────────────
CPU: <p50>–<peak> of <vCPU> vCPU per replica
RAM: <p50>–<peak> of <GiB> GiB per replica
<verdict> · <RAM can't drop without CPU | CPU can't drop without RAM | could size down>
```

- CPU and RAM come from the container (Q10a), per replica. The CPU peak is the autoscaler's
  (Q11e), not the single busiest minute.
- The verdict is the one from SKILL.md Step 3b (CPU binds, CPU spikes bind, RAM binds,
  minimum binds), plus why the other resource can't drop on its own.
- Every app line shows CPU, never bytes read for one app and cores for another.

The storage-layer numbers (parts, merges) live in the writer's checklist, not on the
diagram. On a single-service (non-warehouse) setup, the writer and reader columns are the
same server: draw one compute frame around both and keep the four groups.

**Rendering:**
- In an artifact, hand-draw inline SVG (load the `artifact-diagramming` skill first). Use a
  `viewBox` about 1200 wide, CSS-variable colours so it works in dark mode, and a scroll
  wrapper with `min-width` so phones scroll the figure instead of shrinking the text.
- In the terminal, use Mermaid `flowchart LR` with the same four subgraphs and edge labels,
  and the reader boxes' lines as node text.
- Estimate label widths (about 6 px per character at 11.5 px) and keep labels clear of
  arrows and neighbouring boxes.

## Deep dives

One block per compute layer, with a coloured edge matching the diagram: **Writer service**,
then **Reader services** with one sub-block per running reader (user-facing first). Every
block answers the same question, what stops this service getting smaller, in the same shape:

1. **Badge and verdict.** The badge is the verdict from Step 3b. The sentence says what sets
   the size and what is unused, in plain words ("CPU sets the size: replicas run at 10–15 of
   16 vCPU, following user traffic. RAM is mostly unused: 10–21 of 64 GiB."). Say when it
   sits at its minimum or maximum.
2. **CPU, RAM and cache block.**
3. **What the autoscaler sees, by 3-hour window**: the full-width bar chart.
4. **A day on the service**: two charts.
5. **What stops it getting smaller**: the checklist, with example queries.
6. Readers only: a **top queries** table.
7. One muted line for anything worth knowing that isn't about size (scheduled views owned
   by a person's login).

### CPU, RAM and cache block

- **CPU and RAM meters** (Q10a, Q11e), per replica, out of the replica's limit: a dark fill
  to the typical value (p50), a light fill to p95 (CPU) or p99 (RAM), and a line at the
  peak, with the numbers beside it: `9.5 typical · 11.8 p95 · 12.4 peak (one-minute high
  15.1) of 16 vCPU`. The CPU peak is the autoscaler's (10-minute median); the single busiest
  minute goes in brackets, or a one-minute blip reads as a full bar. RAM leaves out the page
  cache.
- **Cache meters** (Q11f), out of 100%: **disk hit** (bytes from the local disk cache rather
  than object storage, with how much still comes from storage and how long data stays
  before eviction) and **RAM hit** (local reads served from the OS page cache). Never show
  how full a cache is: a cache always fills up.
- **Label what sets the size** on its meter. When the service sits at its configured
  minimum or maximum, say so at the top of the block and label the resource that would bind
  next "next", so the block always has a label.
- **A swatch legend** in the block itself: typical, busy times, highest point (CPU as the
  autoscaler's 10-minute median), free RAM (free for ClickHouse, used meanwhile to cache
  files; never "unused"), cache hit rate.
- **Size outside the range** (Q11j), when there is any: when it runs above the maximum, the
  share of the paid vCPU-hours used, and the replicas that idled.
- **What the autoscaler sees** (Q11e): what the peak asks for (peak / 0.53 vCPU, at 4 GiB
  each) against the autoscaling range, what holds the size (minimum, maximum, steady load, or
  a named spiking job), and what RAM would need next. Not a "one size down" line: the
  checklist says what blocks it. The chart for it goes below the block (next section).
- **Cache risk if it scales down** (High, Low or None) and why. Back a High with evidence
  (Q11h), strongest first: the service's own miss rate at other sizes it has run at, shown
  as a size-versus-miss table with what differs between the periods; how much of what the
  cache holds is reread; turnover.
- One short note for anything the numbers need (CPU outside queries from Q11d, a peak that
  happened once).

### What the autoscaler sees, by 3-hour window

One bar chart per service, at the full width of the deep dive under its own heading, never
squeezed into the half-width CPU/RAM block. One line above it says what a bar is ("the
busiest replica's highest 10-minute CPU median in one 3-hour window, UTC") and which size the
lines are drawn for. Draw it so a reader needs no other text:

- **Bars**, one per window, with the peak in cores above each bar.
- **Window labels** under each bar as the UTC range it covers (`09–12`, `21–00`), never a
  bare start hour. Under those, a bracket per day naming the date (`8 Dec`, `9 Dec`), so a
  chart that crosses midnight reads as two days. A window the read only partly covers shows
  its real edge (`08:25–09`, `06–08:25`), says "partial window" and is drawn lighter with a
  dashed outline.
- **The autoscaler's lines**, for the size most windows ran at:
  - two dashed lines of the same weight and colour strength, never a faint or unlabelled
    rule: **"75% · 6 cores"** over "scales up above", and **"37.5% · 3 cores"** over "scales
    down only below" (on 8 vCPU);
  - a solid line at the replica's vCPU, **"8 vCPU · current size"**.

  Put these labels in a gutter to the right of the bars (about a fifth of the width), each
  just above its line, so they never cover a bar or its value.
- **Bands**, faintly shaded, named in the left gutter: "grows", "holds", "shrinks".
- **A bar measured at a different size** (a scheduled scale-up, a resize mid-window) gets
  its own short lines across it for that size, the label "ran at 16 vCPU" above it, and its
  value inside the top of the bar so the two labels don't collide. The global lines skip it.
- **Room**: make it tall enough that the labels of neighbouring lines don't touch (on a
  chart whose top is about twice the size, roughly 390 units tall at 960 wide), and let it
  scroll sideways inside its own box below ~640 px rather than shrink the text.

### A day on the service

Two charts stacked on one shared 24-hour time axis (never one chart with two y-axes): CPU of
the busiest replica, then RAM outside the page cache, each the busiest minute in each 5
minutes, with a dashed line at the replica's limit (Q10e). Mark the jobs behind the spikes:
a tick per run of a fixed-period job, a shaded band per burst, long merge or big run. Hover
shows the time, both values against their limits, and which jobs were running. Quote the
typical spike height, not the single highest minute.

### What stops it getting smaller

A table with one row per check, blockers first: check, what the logs show, status.

- **Status:** **Blocks** (it sets the size), **Spikes** (a regular peak that still fits),
  **Costly** (a large share of the load that doesn't set the size on its own) or **Fine**.
- **Each row conclusion first:** a short bold verdict in plain words ("One merge would set
  the floor.", "A CPU spike every 15 minutes, but it fits."), then one or two sentences that
  say what happens, how often and what it costs, ending with why that does or doesn't block.
  Don't stack unrelated numbers into one row.
- **Example query:** every Blocks, Spikes or Costly row gets a collapsed example under its
  text (Q11g): the real query text, formatted, with a one-line caption saying which run it
  is and how often it runs. For the heaviest single query, show the run that used the most
  memory. Cut long literals (vectors, huge ID lists) and say so. A merge has no query: show
  one run from `part_log` (start, duration, memory, rows, reason).

Writer checks:

| Check | Source | Blocks when |
|---|---|---|
| Scheduled-view spikes | Q10b | One run holds most of a replica's vCPU or a large share of its RAM |
| Merges | Q10c | A merge kind (rollups, TTL rewrites, system logs, other) needs a large share of a replica's RAM, or merge CPU is a large share of the size. Match the peak times from Q10a |
| Live-view CPU and memory | Q10b | Their CPU per minute spikes far above its average, or one view needs a large share of RAM |
| Parts per second | Q10d, Q10f | A table gets many new parts a second, most parts in one partition climbs towards 1,000, or the total trends up. Give the total, the busiest table's rate (average and peak minute), and the most parts in one partition |
| Batching | Q10d | A table gets several parts a second of only a few rows each |
| Cache | Q11f | Usually not a factor: the writer reads little through a cache |
| Errors | Q9, Q10f | Failed inserts or merges. Dedup drops are not failures |
| Scaling above the range | Q11j | It runs above its configured maximum (on a schedule or before a range change) and uses little of it: give the hours, the vCPU-hours paid and used, and the replicas that idled. A job bigger than the maximum that always gets a larger size is Fine, not Blocks; mark the scale-up Costly when it's mostly unused |

Reader checks:

| Check | Source | Blocks when |
|---|---|---|
| Load in total | Q11b by CPU in total | The CPU that binds is mostly a few query shapes run very often. Name them with runs/s and cost per run |
| Heaviest single query | Q11b by CPU and memory per run | One run needs a large share of a replica's RAM or CPU, or sets the RAM peak |
| Spikes | Q10a peaks, Q11c | A peak in the charts lines up with a job. Name it, its schedule and what it costs; say if it fits |
| Cache | Q11f, Q11h | Data leaves the disk cache soon after it arrives and a real share of reads miss. Misses with nothing evicted are cold starts, not size |
| Errors | Q9 | Memory-limit errors, timeouts or failures that point at the size. Bad parameters are not |
| Scaling above the range | Q11j | As for the writer |

### Readers: comparison table and top queries

**Reader services** opens with a verdict (which services bind on what) and a comparison
table, one row per running service: service, what it serves, size it ran at
(`3 × (64 GiB, 16 vCPU)`), autoscaling range per replica (`16–64 GiB`), queries/s, CPU per
replica (`9.5–15.1 of 16`, median to busiest minute), RAM per replica outside the page cache
(`10–21 of 64 GiB`), verdict. Under it, a short note: the figures are per replica, RAM leaves
out the page cache, what **binds** means, and the idle facts in one sentence.

Each reader sub-block ends with a **top queries** table: query (in plain words, plus its
main table), who sends it, runs (per second, or per day for rare jobs), CPU in total, CPU per
run (median), RAM per run (median and max). Include the heaviest single queries even when
they are rare. Roll the tail into one row whose numbers add up to the totals.
