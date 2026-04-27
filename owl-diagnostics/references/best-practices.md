# Owl Diagnostics Best Practices

This document describes best practices for using `owl-diagnostics` to query observability data, generate reports, and save reports.

## Goals

When querying observability data with `owl`, prioritize:

1. Choose the right data-domain tool instead of writing DQL immediately.
2. Deliver a final report instead of only intermediate query results.
3. Make the report traceable, with generation info, time range, evidence, and saved path.
4. Save the report as a Markdown file.

## General Principles

### 1. Confirm CLI and Tool Usage First

Do not call `owl` from memory.

Always start with these two steps:

```bash
owl -h
owl show <tool>
```

This helps avoid:

- Wrong parameter names.
- Missing pagination parameters.
- Querying trace / metric / event data for a problem that belongs in the errors domain.

### 2. Choose the Closest Data Domain First

Default priority:

- Error classification and exception grouping: `owl.errors.list`
- APM fields, source, and trace context: `owl.apm.list`
- Events: `owl.event.list`
- Metrics: `owl.metric.list`
- Network: `owl.network.list`
- Use `owl.data.query` only when existing domain tools are insufficient.

Do not mechanically interpret "platform path anomaly" as "trace-only".

### 3. Prefer Absolute Time

Do not write only "last 1 hour" or "last 15 minutes" in reports.

Recommended flow:

```bash
python3 - <<'PY'
import time
now = int(time.time() * 1000)
print("now:", now)
print("1h_ago:", now - 60 * 60 * 1000)
PY
```

Also state clearly in the report:

- Query start time.
- Query end time.
- Report generation time.

### 4. Handle Paginated Results Completely

When query results are paginated:

- Do not inspect only the first page.
- If the current page is close to or reaches `page_size`, continue to the next page.
- Base the summary on results from all pages.

Otherwise, you may produce:

- Incomplete error-type counts.
- Biased service-distribution assessment.
- Conclusions that do not match reality.

## Recommended Workflows

### Scenario 1: Classify Errors from the Last Hour

1. Check help and the tool:

```bash
owl -h
owl show owl.errors.list
```

2. Calculate the time window:

```bash
python3 - <<'PY'
import time
now = int(time.time() * 1000)
print("END_MS=", now)
print("START_MS=", now - 60 * 60 * 1000)
PY
```

3. Query errors:

```bash
owl exec owl.errors.list --start_time <START_MS> --end_time <END_MS> --page_size 100
```

4. Use the classifier helper when needed:

```bash
owl exec owl.errors.list --start_time <START_MS> --end_time <END_MS> --page_size 100 \
  | python3 scripts/classify_owl_errors.py
```

5. Generate the full Markdown report.

6. Save it to disk:

```bash
cat /tmp/owl-report.md | python3 scripts/save_report.py --output-dir ./owl-reports
```

### Scenario 2: Trace-Path Anomaly in the Last 15 Minutes

1. First confirm what APM can provide:

```bash
owl -h
owl show owl.apm.list
owl exec owl.apm.list
owl exec owl.apm.list --mode field
```

2. If APM discovery is insufficient, enter the DQL path:

```bash
owl show owl.data.show_dql_namespace
owl show owl.data.query
owl show owl.data.check_dql
owl show owl.data.search_dql_docs
```

3. Run discovery, search docs, validate, then execute:

```bash
owl exec owl.data.show_dql_namespace
owl exec owl.data.search_dql_docs --query '<keyword>'
owl exec owl.data.check_dql --query_text '<DQL>'
owl exec owl.data.query ...
```

Best practice:

- Do not skip `owl show`.
- Do not skip `check_dql`.
- Do not guess fields without source / field discovery.

## Report Best Practices

### 1. The Report Is the Final Deliverable

Do not only provide:

- Raw JSON.
- Command-output snippets.
- Scattered conclusions.

Produce a structured report.

### 2. Default Report Metadata

- Generation time.
- Hostname.
- User.
- Analysis start time.
- Report completion time.
- Total elapsed time.

Details:

- `Total elapsed time` means the full duration from starting the analysis to completing the report.
- It is not just query execution time.

### 3. Required Main Report Sections

- Time range.
- Query method.
- Overall conclusion.
- Classification results.
- Representative evidence.
- Assessment / inference.
- Next steps.

### 4. Save Reports to Disk

Do not only output the report in the conversation.

Default save directory:

```bash
./owl-reports/
```

Recommended filename format:

```text
owl-report-YYYYMMDD-HHMMSS-<hostname>-<user>.md
```

### 5. Reply Requirements

- State that the report was generated.
- Provide the saved report path.
- State that the file format is Markdown.

## Common Mistakes

### 1. Not Running `owl show <tool>` First

Problem:

- Guessing parameters incorrectly.
- Using the wrong tool.

Fix:

```bash
owl show <tool>
```

### 2. Narrowing the Problem to Traces by Default

Problem:

- The user may be asking about a platform anomaly that is not trace-only.

Fix:

- Classify the task type first.
- Choose the closest data domain first.

### 3. Conclusion Without Evidence

Problem:

- The report is not traceable.
- The user cannot verify it.

Fix:

- Include at least one representative `service/resource/trace_id/error_message` evidence item.

### 4. Report Not Saved to Disk

Problem:

- The report cannot be reused after the conversation.

Fix:

```bash
python3 scripts/save_report.py --output-dir ./owl-reports < /tmp/owl-report.md
```

### 5. Counting Only the First Page

Problem:

- Classification results are distorted.

Fix:

- Continue pagination until all relevant pages have been fetched.

## Minimum Execution Checklist

Before each execution, confirm:

- `owl -h` has been run.
- `owl show <tool>` has been run.
- The absolute time range has been determined.
- The closest data-domain tool has been selected.
- Pagination has been handled.
- A full report has been generated.
- The Markdown report has been saved to disk.
- The saved path has been included in the reply.

## Recommended Short Prompts

- `Use owl-diagnostics to query and classify errors from the last hour.`
- `Use owl-diagnostics to check platform path anomalies from the last 15 minutes.`
- `Use owl-diagnostics to generate an error report for the last hour.`
- `Use owl-diagnostics to query events from the last 24 hours and output a report.`
