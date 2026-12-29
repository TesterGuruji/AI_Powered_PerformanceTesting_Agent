# AI-Powered Performance Testing Agent

AI agents for performance testing, built with [Claude Code](https://claude.com/claude-code).

This repository currently contains the first agent: the **Performance Test Plan Analyzer Agent**.

## Agent 1: Performance Test Plan Analyzer

This agent reads a performance test plan and turns it into a structured analysis, so you can find missing or unclear requirements before scripting starts.

It extracts:

- Application details, scope and exclusions
- Business scenarios, with their steps and user allocation
- The workload model: users, ramp-up, duration, think time, pacing and throughput
- SLAs, such as response-time percentiles and error rate
- Test types, test data and environment details
- Requirements gaps, each with a severity and a question to ask

The agent reports what the plan says. Missing values are recorded as gaps, conflicts are flagged, and calculated values are labelled as derived.

### How it works

1. You give the agent a performance test plan.
2. It reads the full plan, using the `performance-test-planning` skill for workload, KPI and gap-analysis guidance.
3. It extracts the requirements and checks them for gaps and conflicts.
4. It writes a report and three JSON files, then rates how ready the plan is for the next stage.

### Getting started

You need Claude Code installed and signed in.

```bash
git clone https://github.com/TesterGuruji/AI_Powered_PerformanceTesting_Agent.git
cd AI_Powered_PerformanceTesting_Agent
claude
```

Claude Code picks up the agent and its skill from the `.claude/` folder. Try it on the sample plan:

```text
Use the performance-test-plan-analyzer agent to analyze examples/sample-performance-test-plan.md and save the outputs under output/my-analysis/
```

To analyze your own plan, replace the path. The agent is designed to accept PDF, DOCX, Markdown and TXT files; the included sample uses Markdown.

If you don't name an output folder, the agent uses `output/<document-name>-analysis/`.

### What you get

| File | Contents |
|---|---|
| `analysis-report.md` | Readable report with findings and a readiness rating |
| `workload-model.json` | Users, ramp-up, duration, think time, pacing and throughput |
| `business-scenarios.json` | Scenarios, steps, workload share and user allocation |
| `requirements-gaps.json` | Gaps with severity, impact and a question to ask |

The JSON files follow the schemas in [`schemas/`](schemas/).

The readiness rating is one of `READY FOR NEXT STAGE`, `READY WITH OPEN QUESTIONS` or `NOT READY`.

### Example

The [sample plan](examples/sample-performance-test-plan.md) describes ShopEase, a fictional e-commerce application with 500 concurrent users. The agent rated it `READY WITH OPEN QUESTIONS` and found 18 gaps. One is critical: the stress test has no ramp pattern, user ceiling or stop conditions.

See the [full sample report](output/sample-analysis-agent/analysis-report.md).

### Project structure

```text
.claude/
  agents/performance-test-plan-analyzer.md   Agent definition
  skills/performance-test-planning/          Performance engineering knowledge
examples/                                    Sample test plan
output/sample-analysis-agent/                Sample analysis
schemas/                                     JSON schemas for the outputs
```

New analyses under `output/` are ignored by Git, so your own results aren't committed by accident.

### Limitations

- The agent analyzes test plans only. It does not generate JMeter scripts or run tests.
- It does not use supporting documents such as BRDs or API specifications.
- It checks its JSON against the schemas by reading them, not with a schema validator. Validate the files separately if another tool depends on them.
- Review the results before using them for test design.
