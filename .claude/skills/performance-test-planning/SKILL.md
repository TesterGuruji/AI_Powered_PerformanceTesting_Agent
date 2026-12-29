---
name: performance-test-planning
description: Reusable performance engineering knowledge for analyzing performance test plans, workload models, business scenarios, SLAs, KPIs, test data, environments, and requirements gaps.
---

# Performance Test Planning Skill

Use this skill when analyzing a performance test plan.

## Analysis principles
- Preserve the source document's terminology, values, units, and framing.
- Separate explicit facts, derived values, assumptions, missing information, and conflicts.
- Keep traceability to document page, section, heading, or source wording.
- Never invent missing requirements or silently resolve conflicts.

## Workload modelling
Understand concurrent users, active users, registered users, TPS, RPS, throughput, ramp-up, ramp-down, test duration, think time, and pacing. These are different concepts and must not be treated as interchangeable.

For each business scenario, capture its percentage, user allocation, transaction frequency if stated, think time, pacing, and target throughput if stated. Check whether scenario percentages total 100%. Check whether stated user allocations reconcile with total users. Report discrepancies; do not automatically correct them.

Do not derive TPS from concurrent users without adequate transaction timing and execution assumptions. Mark every calculation as derived and show its basis.

## Performance KPIs
Analyze average response time, median, P90, P95, P99, TPS, RPS, throughput, error percentage, CPU, memory, disk I/O, network utilization, and availability. Preserve the exact percentile and threshold specified. Distinguish target SLAs from observed measurements.

## Test types
- Load: behavior under expected workload.
- Stress: behavior beyond expected workload or capacity.
- Spike: behavior under sudden workload changes.
- Endurance: stability over an extended duration.
- Scalability: behavior as workload or resources increase.
- Volume: behavior with large data volumes.

Only identify a test type as part of the plan when the document supports it. Do not infer inclusion from generic explanatory text.

## Test data and environment
Look for data uniqueness, preparation, parameterization, cleanup, environment topology, application servers, database, infrastructure, network, and external dependencies. Report undocumented details as gaps.

## Gap severity
- Critical: blocks meaningful workload design or safe execution.
- High: can significantly affect test accuracy or interpretation.
- Medium: reduces coverage or confidence.
- Low: minor clarification or documentation issue.

Every gap should have an ID, category, description, severity, impact, clarification question, and source reference where available.

## Reference Materials

Use the following reference files while performing the analysis.
Load the relevant reference whenever the corresponding analysis
activity is performed.

### 1. Workload Modelling
Reference: `references/workload-modelling.md`

Consult this reference when analyzing:
- Concurrent users
- TPS and RPS
- Workload distribution
- Ramp-up and ramp-down
- Think time and pacing
- Scenario user allocation
- Workload inconsistencies

### 2. Performance KPIs
Reference: `references/performance-kpis.md`

Consult this reference when analyzing:
- Average response time
- P90, P95, and P99
- Throughput
- Error percentage
- CPU and memory utilization
- Performance SLA thresholds

### 3. Gap Analysis
Reference: `references/gap-analysis.md`

Consult this reference when identifying:
- Missing requirements
- Ambiguous requirements
- Conflicting workload values
- Missing SLAs
- Incomplete business scenarios
- Missing test data and environment details

## Reference Usage Rules

1. Do not ignore relevant reference files.
2. Consult the relevant reference before completing its analysis section.
3. Use reference files as supporting domain knowledge.
4. The supplied performance test plan remains the source of truth.
5. Never introduce a requirement simply because it appears in a reference file.
