# Owl Diagnostics Report Example

The following is a standard report example that can be used as a reference.

## Example

```md
**Generation Info**
- Generated at: `2026-04-17 12:08:30 CST`
- Hostname: `liurui`
- User: `liurui`
- Analysis started at: `2026-04-17 12:06:42 CST`
- Report completed at: `2026-04-17 12:08:30 CST`
- Total elapsed time: `108s`

**Time Range**
`2026-04-17 11:00:00 CST` to `2026-04-17 12:00:00 CST`

**Query Method**
- CLI: `owl`
- Primary tools: `owl.errors.list`, `owl.apm.list`
- Notes: `Queried error records with page_size=100; pagination limit was not reached; checked APM fields to confirm service/resource/error_type`

**Overall Conclusion**
- Two trace-related error classes were found in the last hour, mainly concentrated in `grpc` timeout errors and `mysqli` connection timeout errors.
- Based on the error distribution, this looks more like downstream dependency timeouts than a single ingress request issue.

**Classification Results**
- `grpc._channel._MultiThreadedRendezvous`: `2`, mainly in `grpc /flagd.evaluation.v1.Service/EventStream`
- `mysqli_sql_exception`: `2`, mainly in `php-demo GET /containers/json`, `mysqli mysqli.__construct`

**Representative Evidence**
- `service=grpc` `resource=/flagd.evaluation.v1.Service/EventStream` `trace_id=0e981c62edf5966b499511b360943208`: `StatusCode.DEADLINE_EXCEEDED / Deadline Exceeded`
- `service=php-demo` `resource=GET /containers/json` `trace_id=69e19b8000000000f53ded9ca6056ee8`: `Uncaught mysqli_sql_exception: Connection timed out`

**Assessment / Inference**
- Inference 1: The `grpc` errors are concentrated around `DEADLINE_EXCEEDED`, which indicates stable downstream response timeout behavior within the last hour.
- Inference 2: `php-demo` and `mysqli` share the same `trace_id`, which indicates that the application request and database connection failure are cascading errors on the same request path.

**Next Steps**
1. Prioritize checking latency and availability for the downstream service behind `flagd.evaluation.v1.Service/EventStream`.
2. Check the MySQL connection pool, network connectivity, and timeout configuration used by `php-demo`.
3. If similar issues continue, add a periodic report grouped by `service/resource/error_type` and archive it to disk.
```

## Usage Notes

- When the user asks for "a report", prefer this structure.
- When the result is empty, use the empty-result template in `report-format.md`.
- When the query target is not errors but events, metrics, or network data, keep the same structure and replace the contents of "Classification Results" and "Representative Evidence".

## Saving Recommendation

After generating the final Markdown report, save it to:

```bash
./owl-reports/
```

For example:

```bash
cat /tmp/owl-report.md | python3 scripts/save_report.py --output-dir ./owl-reports
```
