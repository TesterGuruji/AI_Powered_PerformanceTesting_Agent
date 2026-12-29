# AI-Powered Performance Testing Agent

A [Claude Code](https://claude.com/claude-code) agent that reads a performance test plan and turns it into a structured analysis: the workload model, business scenarios, SLAs, and the requirements gaps to resolve before scripting starts.

The agent reports what the plan says. Missing values are recorded as gaps, conflicts are flagged, and calculated values are labelled as derived.

## Getting started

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

## What you get

| File | Contents |
|---|---|
| `analysis-report.md` | Readable report with findings and a readiness rating |
| `workload-model.json` | Users, ramp-up, duration, think time, pacing and throughput |
| `business-scenarios.json` | Scenarios, steps, workload share and user allocation |
| `requirements-gaps.json` | Gaps with severity, impact and a question to ask |

The JSON files follow the schemas in [`schemas/`](schemas/).

The readiness rating is one of `READY FOR NEXT STAGE`, `READY WITH OPEN QUESTIONS` or `NOT READY`.

## Example

The [sample plan](examples/sample-performance-test-plan.md) describes ShopEase, a fictional e-commerce application with 500 concurrent users. The agent rated it `READY WITH OPEN QUESTIONS` and found 18 gaps. One is critical: the stress test has no ramp pattern, user ceiling or stop conditions.

See the [full sample report](output/sample-analysis-agent/analysis-report.md).

## Project structure

```text
.claude/
  agents/performance-test-plan-analyzer.md   Agent definition
  skills/performance-test-planning/          Performance engineering knowledge
examples/                                    Sample test plan
output/sample-analysis-agent/                Sample analysis
schemas/                                     JSON schemas for the outputs
```

New analyses under `output/` are ignored by Git, so your own results aren't committed by accident.

## Limitations

- The agent analyzes test plans only. It does not generate JMeter scripts or run tests.
- It does not use supporting documents such as BRDs or API specifications.
- It checks its JSON against the schemas by reading them, not with a schema validator. Validate the files separately if another tool depends on them.
- Review the results before using them for test design.
