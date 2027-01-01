# Agent 3 output contract

## `har-manifest.json`
Use this structure; add fields only when useful and grounded in actual tool output:

```json
{
  "agent": "har-capture-agent",
  "input_file": "output/agent-2/validated-business-scenarios.json",
  "capture_tool": null,
  "scenarios": [
    {
      "scenario_id": "SCN001",
      "scenario_name": "Example scenario",
      "status": "CAPTURED",
      "har_file": "har/SCN001.har",
      "entry_count": 12,
      "file_size_bytes": 24576,
      "notes": []
    }
  ]
}
```

For a scenario without a HAR, set `har_file`, `entry_count`, and `file_size_bytes` to `null`. Do not invent counts or sizes.

## `capture-issues.json`

```json
{
  "issues": [
    {
      "scenario_id": "SCN002",
      "severity": "HIGH",
      "category": "HAR_EXPORT_UNAVAILABLE",
      "description": "No connected MCP tool exposed HAR export.",
      "recommended_action": "Connect a HAR-capable MCP integration and retry."
    }
  ]
}
```

Use only observed issues. Empty issues are represented as `{"issues": []}`.

## `har-capture-report.md`
Include:
- Input file and scenario count.
- Connected MCP tool used and its actual HAR capability.
- A table with scenario ID, name, status, HAR path, and entry count.
- Capture boundaries and any scenario execution deviations.
- Blocked/skipped/failed scenarios and reasons.
- Security warning that HARs may contain secrets and personal data.
- Explicit statement if no genuine HAR was produced.

## Status rules
- `CAPTURED`: executed journey + exported genuine HAR + basic structure validated.
- `FAILED`: attempted but scenario execution/export/validation failed.
- `BLOCKED`: could not start due to missing access, data, or safe environment.
- `SKIPPED`: not rerun because Agent 2 marked it BLOCKED/NOT_EXECUTED and no authorization was given.
