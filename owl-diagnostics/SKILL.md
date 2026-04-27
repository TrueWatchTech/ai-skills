---
name: owl-diagnostics
description: Use the owl CLI for observability queries, diagnostics, root cause analysis, impact assessment, and structured Markdown reports. Inspect real tool parameters first, choose the closest data domain, prefer read-only operations, validate DQL before querying, and save query reports to disk by default.
---

# Owl Diagnostics

Use `owl` as the single entry point for observability queries, diagnostics, troubleshooting, impact assessment, and report generation. The goal is not to dump raw results, but to provide verifiable facts, clearly labeled inferences, and a saved report.

## Core Rules

- Run `owl -h` at the start of every task.
- When you need to confirm the environment or tool inventory, run `owl version` and `owl list -f json`.
- Before calling a specific tool, run `owl show <tool>`; if parameters are unclear, prefer `owl show <tool> -f json`.
- Choose the data domain closest to the question first. Do not automatically narrow "platform path" or "service path" issues to traces.
- Prefer read-only operations. Write-like operations such as `create`, `replace`, `update`, `add`, `upsert`, and `receive` require explicit user intent.
- For DQL, always run `check_dql` first and only run `query` after confirming `valid=true`.
- If results are paginated, sampled, or truncated, state that clearly and continue pagination when needed.
- Write facts before inferences. Without cross-domain evidence, label conclusions as "suspected".
- Whenever you deliver query results, also provide a structured conclusion. For query tasks, save a report to disk by default.

## Workflow

1. Initialize with `owl -h`.
2. Classify the task type: quick summary, diagnostic analysis, or operation receipt.
3. Pick the closest data-domain tool and run `owl show <tool>` first.
4. Fetch data; use the DQL validation path when DQL is needed.
5. If evidence is insufficient, add targeted cross-domain checks instead of scanning every domain upfront.
6. Prepare the final report first, save it to disk, then reply with a summary and the saved path.

## Task Types

### Quick Summary

Use this for questions such as "what happened in the last 15 minutes / 1 hour / 24 hours", "does this service have errors", or "what is the latest fatal event".

Requirements:

- Keep the result structured, with at least `Scope`, `Conclusion`, and `Evidence`.
- If the problem scope grows clearly wider, state that a deeper diagnostic pass is needed.
- Still save the report to disk.

### Diagnostic Analysis

Use this for classify, summarize, compare, troubleshoot, investigate, root cause analysis, impact assessment, and similar requests.

Requirements:

- Do not stop at raw counts; produce a conclusion.
- Include confirmed facts, unverified parts, and recommended next steps.
- Root-cause judgments need cross-domain evidence, such as errors/traces corroborated by at least one of logs, metrics, events, or infrastructure.
- Save the report to disk.

### Operation Receipt

Use this when the user explicitly requests a change, such as create/replace dashboard, update monitor, add error comment, or send external monitor event.

Requirements:

- Confirm that this is a write operation. Do not turn a query task into a change.
- Deliver an execution receipt, not a diagnostic report.
- State the target object, action performed, result, verification status, risks, and rollback point.
- If the user also asks for analysis, generate and save a separate report.

## Default Routing

- Error classification and error tracing: `owl.errors.list`
- Alert events, unrecovered events, and monitor events: `owl.event.list`; add `owl.event.get` when needed.
- `APM`, traces, downstream dependencies, and slow requests: `owl.apm.list`
- Metrics, `CPU`, memory, latency, restarts, and trends: `owl.metric.list`
- Network, `DNS`, packet loss, ports, and connections: `owl.network.list`
- Logs or complex log queries: `owl.data.query`, namespace `L`
- Frontend monitoring, page impact, page errors, and resource loading: `owl.rum.list`
- Profiling, flame graphs, and `CPU` hotspots: `owl.profile.list`
- Hosts, containers, and processes: `owl.infrastructure.list` / `owl.infrastructure.get`
- Pipeline parsing, missing fields, masking, and dropped data: `owl.pipeline.list`
- `LLM` application inventory or overview: `owl.llm.list`
- Complex aggregation or cross-domain query: `owl.data.show_dql_namespace` -> discovery -> `owl.data.search_dql_docs` -> `owl.data.check_dql` -> `owl.data.query`

Additional constraints:

- `owl.monitor.list` is not an event list. For alert events, prefer `owl.event.list`.
- If infrastructure tools return empty results or time out, you may fall back to checking `O` or `M`, but state the fallback explicitly.
- If the network domain has no data, say that directly. Do not silently substitute logs.

## DQL Rules

- Typical path: discovery -> `check_dql` -> `query`.
- For new syntax, complex filters, uncertain functions, or failed validation, add `owl.data.search_dql_docs`.
- When `owl.data.query` returns a file path, read that file and inspect its internal `success` / `error` fields.
- Shell exit code `0` does not mean the query succeeded.
- Log indexes must be strings: `L("index_name")`.
- If the log source is unknown, start from all `source`: `::*`.
- Quote `source` names that contain special characters, for example `T::"kodo-x"`.
- For complex log queries, pass `query_text` explicitly instead of relying on `--index` auto-construction.
- Use `BY` for aggregation, not SQL `GROUP BY`.

Common trace error aggregation:

```text
T::*:(count(*)) { status = "error" } [24h] BY service, resource, error_type
```

Common sample fields:

```text
time, trace_id, service, resource, status, error_type, error_message, duration
```

## Time Range

- Convert relative time ranges to absolute time before reporting.
- The final answer must include absolute time, not only phrases like "last 15 minutes".
- Prefer Python for 13-digit millisecond timestamps. Do not rely on `date -d` or `%s%3N`.
- For recent-window questions, query `15m`, `1h`, or the user-specified window first. If there is no data and the question allows expansion, then query `24h`.

```bash
python3 - <<'PY'
import time
now = int(time.time() * 1000)
print(now)
print(now - 15 * 60 * 1000)
print(now - 60 * 60 * 1000)
print(now - 24 * 60 * 60 * 1000)
PY
```

## Output Requirements

- Do not paste large JSON blobs, full query files, or long command output in the final answer.
- Reports and summaries must present facts before judgment.
- When inference is needed, label it clearly as "suspected" or "inference".
- If a tool fails, state the failure point and next step. Do not draw conclusions from failed data.
- Empty results are valid results. State the time range, query domain, and that the result was empty.

### Quick Summary Template

```md
**Scope**
- Time range: `<absolute start time>` to `<absolute end time>`
- Data domain / tool: `<data domain>` / `<tool>`

**Conclusion**
- `<direct conclusion>`

**Evidence**
- `<key evidence>`
```

### Diagnostic Analysis Template

```md
**Scope**
- Time range: `<absolute start time>` to `<absolute end time>`
- Data domains: `<logs / errors / events / APM / metrics / ...>`
- Tools used: `<tool1>`, `<tool2>`
- Notes: `<pagination / DQL / empty result / truncated result>`

**Findings**
- `<finding 1>`
- `<finding 2>`

**Evidence**
- `<dimension>`: `<count / trend / representative details>`

**Assessment**
- Facts: `<facts only>`
- Inference: `<suspected or confirmed cause>`
- Confidence: `<high / medium / low>`

**Next Steps**
1. `<next step>`
2. `<next step>`

**Gaps**
- `<missing evidence / tool failure / unverified assumption>`
```

### Operation Receipt Template

```md
**Target**
- `<object>`

**Action**
- `<change performed>`

**Result**
- `<success / failure / partial completion>`

**Verification**
- `<how it was verified>`

**Risk**
- `<rollback note or remaining risk>`
```

## Errors Classification

When the primary data comes from `owl.errors.list`, answer at least:

- How many error classes were found.
- How many records are in each class.
- Which services / resources they are concentrated in.
- The most recent occurrence time.
- Representative error messages.
- Whether records share a `trace_id`, which may indicate the same request path.

```bash
owl exec owl.errors.list --start_time <START_MS> --end_time <END_MS> --page_size 100 \
  | python3 scripts/classify_owl_errors.py
```

## Saving Reports

Reference formats:

- `references/report-format.md`
- `references/best-practices.md`
- `references/report-example.md`

Save query-task reports to this directory by default:

```bash
./owl-reports/
```

Recommended filename format:

```text
owl-report-YYYYMMDD-HHMMSS-<user>.md
```

Save script:

```bash
python3 scripts/save_report.py --output-dir ./owl-reports < /tmp/owl-report.md
```

When replying, always state:

- That the report was generated.
- The saved report path.
- Whether it is a Markdown file.

## Guardrails

- Use `owl help exec`, not `owl exec -h`.
- If a tool is missing, parameters do not match, output is abnormal, or the user explicitly mentions latest, sync, or update, run `owl sync` and then `owl list -f json`.

## Trigger Examples

- `Use owl-diagnostics to check what happened in the last 15 minutes.`
- `Use owl-diagnostics to query and classify errors from the last hour.`
- `Use owl-diagnostics to investigate why frontend-proxy 5xx increased.`
- `Use owl-diagnostics to run a root cause analysis.`
- `Use owl-diagnostics to compare service error impact between today and yesterday.`
- `Use owl-diagnostics to export an incident report for the last hour.`
