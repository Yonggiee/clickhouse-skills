# ClickHouse skills

A stack of [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills) for
working with ClickHouse. Each folder is one skill.

| Skill | What it does |
|---|---|
| [clickhouse-query-logs](clickhouse-query-logs/SKILL.md) | Predicts the architecture around a ClickHouse service or Cloud warehouse from its system logs and metrics alone (query, view, part and metric logs, never table data): what each compute service is for, who writes and reads, which views derive what, and what stops each service scaling down (steady CPU, spiking jobs, memory, cache), judged the way the Cloud autoscaler judges it. Produces service cards, a data-flow diagram and per-service deep dives with charts and example queries. |

## Install

Copy or symlink a skill folder into `~/.claude/skills/` (personal) or a project's
`.claude/skills/` folder:

```bash
ln -s "$PWD/clickhouse-query-logs" ~/.claude/skills/clickhouse-query-logs
```
