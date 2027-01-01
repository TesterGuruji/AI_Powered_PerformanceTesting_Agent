---
name: har-capture
description: Guide the har-capture-agent in capturing genuine HTTP Archive files for validated business scenarios.
----

# HAR Capture Skill

## Purpose
Guide the `har-capture-agent` in capturing genuine HTTP Archive files for validated business scenarios. This skill complements the agent definition; follow both.

## Input contract
The only mandatory file input is:
`output/agent-2/validated-business-scenarios.json`

Expected scenario information may include scenario ID/name, ordered steps, expected outcomes, and per-step statuses from Agent 2. Inspect the actual schema and data before acting; do not assume field names that are not present. If the file is absent or invalid, stop and report the exact issue.

## HAR fundamentals
- HAR means HTTP Archive and is commonly represented as JSON using the HAR 1.2 structure.
- A genuine HAR contains a top-level `log` object and an `entries` array. Each entry represents an observed network request/response exchange, subject to browser/tool capture behavior.
- HAR capture must start before the first business action and end after the last expected outcome is checked.
- Capture each business scenario separately so the resulting file has a clear scenario boundary.
- Do not fabricate requests, responses, timings, cookies, headers, or bodies.

## Tool selection
Read `references/mcp-har-capability.md` before capture. Inspect currently connected MCP tool descriptions and schemas. Use only a tool whose documented capability can record and export a HAR file. A browser automation tool that can click, navigate, or inspect network events is not automatically HAR-capable.
Use nodriver MCP tools that explicitly support HAR recording and export. If no such tool is available, stop and explain that HAR capture cannot proceed without a suitable tool.

## Scenario selection
- CAPTURE only scenarios whose Agent 2 validation status indicates they are eligible and whose required steps have been validated.
- BLOCKED and NOT_EXECUTED scenarios are SKIPPED by default. Rerun only after explicit user authorization and safe prerequisites.
- Preserve the original step order and expected outcomes.
- Record additional prerequisites separately; do not modify the source scenario.

## Capture procedure
1. Confirm authorized test/staging URL and safe test data.
2. Establish a fresh browser context/session for the scenario when supported, avoiding unrelated traffic.
3. Start HAR recording before the first scenario interaction.
4. Execute the documented scenario steps in sequence and verify expected outcomes.
5. Stop recording and export the HAR after the final outcome.
6. Validate JSON parseability and basic HAR structure (`log.entries`).
7. Record the file path, entry count, byte size, status, and any capture caveats in the manifest.
8. Keep screenshots separate from the HAR and only capture them when supported.

## Sensitive data handling
HARs may contain credentials, cookies, tokens, PII, and business data. Never paste raw sensitive values into reports. Do not modify the source capture silently. Warn the user to sanitize a copy before sharing. Do not commit HARs to source control unless the user has explicitly approved an appropriate sanitized artifact.

## Output contract
See `references/output-contract.md` for required fields and status rules. Do not create placeholder `.har` files for scenarios that could not be captured.
