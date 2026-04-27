# Owl Diagnostics Report Format

Keep reports short by default and use the structure below.

The final report must be produced and saved as a file.

## Template

```md
**Generation Info**
- Generated at: `<generation time>`
- Hostname: `<hostname>`
- User: `<user>`
- Analysis started at: `<analysis start time>`
- Report completed at: `<report completion time>`
- Total elapsed time: `<total elapsed time>`

**Time Range**
`<start time>` to `<end time>`

**Query Method**
- CLI: `owl`
- Primary tools: `<tool1>`, `<tool2>`
- Notes: `<pagination used / DQL used / additional field discovery performed>`

**Overall Conclusion**
- `<one-sentence summary of the most important finding>`
- `<second summary item, optional>`

**Classification Results**
- `<class 1>`: `<count>`, mainly in `<service/resource>`
- `<class 2>`: `<count>`, mainly in `<service/resource>`
- `<class 3>`: `<count>`, mainly in `<service/resource>`

**Representative Evidence**
- `service=<service>` `resource=<resource>` `trace_id=<trace_id>`: `<short error message>`
- `service=<service>` `resource=<resource>` `trace_id=<trace_id>`: `<short error message>`

**Assessment / Inference**
- `<reasonable inference based on error messages or trace_id>`
- `<omit if there is no inference>`

**Next Steps**
1. `<recommendation 1>`
2. `<recommendation 2>`
3. `<recommendation 3, optional>`
```

## Short-Form Rules

- If the user only asks for "classification results", keep:
  - `Generation Info`
  - `Time Range`
  - `Overall Conclusion`
  - `Classification Results`

- If the user asks for a "report", use the full template.

- If the result is empty, use:

```md
**Generation Info**
- Generated at: `<generation time>`
- Hostname: `<hostname>`
- User: `<user>`
- Analysis started at: `<analysis start time>`
- Report completed at: `<report completion time>`
- Total elapsed time: `<total elapsed time>`

**Time Range**
`<start time>` to `<end time>`

**Overall Conclusion**
- No matching data was found within this time range.

**Query Method**
- CLI: `owl`
- Primary tool: `<tool>`
```

## Writing Constraints

- Reports include generation time, hostname, current user, analysis start time, report completion time, and total elapsed time by default.
- Total elapsed time means the full duration from starting the analysis to completing the report, not just query execution time.
- Use seconds for total elapsed time by default; use `Xm Ys` when helpful.
- Use absolute times, not only phrases such as "last 1 hour".
- State conclusions first, then evidence.
- Clearly label inference as "inference"; do not write it as a confirmed fact.
- Do not paste large raw command output. Extract only key fields.
- After the full report is prepared, save it as a `.md` file.
- Include the final saved path when replying to the user.
