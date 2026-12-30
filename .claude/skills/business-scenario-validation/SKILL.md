---
name: business-scenario-validation
description: Validates the actual business steps in business-scenarios.json by operating an authorized web application through Playwright MCP.
---

# Business Scenario Validation Skill

## Purpose
Execute the documented business scenarios from Agent 1 in the actual application using Playwright MCP. The only mandatory Agent 1 file input is `output/agent-1/business-scenarios.json`.

## Runtime prerequisites
Obtain the application URL, confirmation of authorized test/staging access, credentials or approved authenticated session if needed, required test data, and safe sandbox/mock procedure for checkout/payment or irreversible operations. Do not guess or store secrets in project files.

## Workflow
1. Read `output/agent-1/business-scenarios.json` completely.
2. Preserve scenario IDs, names, descriptions and original ordered steps.
3. Inspect the connected Playwright MCP tools; use only tools actually available.
4. Navigate to the supplied application URL.
5. Execute each scenario's documented steps in order.
6. Verify visible outcomes after consequential actions.
7. Capture screenshots at checkpoints and failures; record page URL and evidence.
8. Record discovered dependencies/prerequisites separately without changing original steps.
9. Produce scenario-wise results and issues.

## Status definitions
- PASS: expected visible outcome verified.
- FAIL: action attempted; expected outcome not observed.
- BLOCKED: cannot proceed due to missing prerequisite, access, ambiguity, or safety boundary.
- NOT_EXECUTED: not attempted.

## Validation discipline
- Do not invent, add, remove, reorder, or rewrite original steps.
- A newly discovered prerequisite is a separate observation, not a new source step.
- Do not claim a journey passed merely because a page loaded.
- Do not claim application behavior without browser evidence.
- Do not bypass authentication, MFA, CAPTCHA, or access controls.
- Stop before real payments, destructive or irreversible actions unless a safe sandbox/mock procedure is explicitly confirmed.
- Do not run load tests, generate Playwright scripts, capture HAR, or generate JMeter scripts. Agent 3 owns HAR capture.

## Outputs
Create `validated-business-scenarios.json`, `browser-execution-report.md`, `scenario-issues.json`, and screenshots under `output/agent-2/evidence/<scenario-id>/`.
