# Performance Test Plan Analysis: ShopEase E-commerce

**Source:** `examples/sample-performance-test-plan.md`, "Sample Performance Test Plan – ShopEase E-commerce"

**Readiness: READY WITH OPEN QUESTIONS.** The 500-user load test is defined well enough to start design. The stress test is not, and should not run until GAP-001 is closed.

The source states that it is a "Training example only" and that all figures are fictional.

## Application and scope

- **Application:** ShopEase, a fictional e-commerce web application for signing in, searching the catalogue and placing orders (Section 1).
- **Objective:** "Evaluate application behavior under expected and elevated user demand" (Section 2).
- **In scope:** login, product search and checkout.
- **Out of scope:** payment-provider internal performance.
- **Architecture, components and integrations:** not documented.

## Business scenarios

| ID | Scenario | Share of virtual users | Users | Steps | P95 limit |
|---|---|---:|---:|---:|---|
| SCN001 | Login | 20% | 100 | 4 | <= 2 seconds |
| SCN002 | Product Search | 50% | 250 | 4 | <= 3 seconds |
| SCN003 | Checkout | 30% | 150 | 5 | <= 4 seconds |

Sources: Sections 3 and 5. The full steps are in `business-scenarios.json`. Business priority and API endpoints are not given.

## Workload

| Parameter | Value (Section 4) |
|---|---|
| Total concurrent users | 500 |
| Ramp-up | 10 minutes |
| Test duration | 60 minutes |
| Ramp-down | Not specified |
| Think time | 3–5 seconds between user actions |
| Pacing | Not specified |
| Target TPS/RPS | Not specified |

**Derived checks**

- Percentages: 20 + 50 + 30 = 100%.
- Users: 100 + 250 + 150 = 500, which matches the stated total.
- Each allocation matches its percentage of 500.
- Time at 500 users is 50 minutes if the duration includes ramp-up (60 - 10), or 60 minutes if it does not. The plan does not say which.

TPS was not derived from the user count because pacing and transaction timing are missing.

## SLAs

- **Response time:** the P95 limits in the scenario table.
- **Error rate:** below 1%.
- **CPU and memory:** explicitly not specified.
- **Average, P90, P99, throughput and availability:** not addressed.

These are targets; the plan contains no measured results.

## Test types

| Type | In plan | Basis (Section 6) |
|---|---|---|
| Load | Yes | "execute the stated 500-user workload" |
| Stress | Yes, incomplete | "increase workload above 500 users to identify capacity limits" |
| Spike, endurance, scalability, volume | No | Explicitly "not included in this plan" |

## Test data, environment and criteria

- **Test data:** user accounts and product catalogue data. Account count, uniqueness, product volume and cleanup are not specified (Section 7).
- **Environment:** a non-production environment. Sizing, server and database configuration, network topology and monitoring are not specified (Section 8).
- **Entry:** the environment is available and test accounts are provisioned (Section 9).
- **Exit:** the workload is completed and results are reviewed. Meeting the SLAs is not required (Section 9).

## Gaps and conflicts

No conflicting values were found. There are 18 gaps: 1 Critical, 9 High, 5 Medium and 3 Low. Impacts and clarification questions are in `requirements-gaps.json`.

| ID | Severity | Gap |
|---|---|---|
| GAP-001 | Critical | Stress-test ramp pattern, ceiling and stop conditions missing |
| GAP-002 | High | Target TPS/RPS missing |
| GAP-003 | High | Pacing missing |
| GAP-004 | High | Environment specification missing |
| GAP-005 | High | Resource thresholds and monitoring missing |
| GAP-006 | High | Account count and uniqueness missing |
| GAP-007 | High | Product data volume and search terms missing |
| GAP-008 | High | Unclear which step each P95 limit measures |
| GAP-009 | High | Unclear whether Checkout includes login and search |
| GAP-010 | High | Unclear whether payment is called, stubbed or skipped |
| GAP-011 | Medium | Unclear whether duration includes ramp-up |
| GAP-012 | Medium | Unclear whether 500 users is average or peak demand |
| GAP-013 | Medium | Exit criteria do not require SLAs to be met |
| GAP-014 | Medium | Error-rate definition and scope unclear |
| GAP-015 | Medium | Data reset and cleanup missing |
| GAP-016 | Low | Other percentile, throughput and availability targets absent |
| GAP-017 | Low | Ramp-down missing |
| GAP-018 | Low | Architecture, scenario priority and endpoints missing |

GAP-008 to GAP-014 and GAP-016 are not acknowledged in the plan; they were identified in this analysis.

## Readiness basis

- **Supports proceeding:** users, distribution, ramp-up, duration, think time, scenario steps and P95 limits are all stated, and the user figures reconcile.
- **Resolve before running the load test:** the High gaps, because they affect whether results are accurate and can be interpreted.
- **Resolve before running the stress test:** GAP-001, in addition to the High gaps.

## Assumptions

No assumptions were used to fill missing values. In the JSON files, think time is `null` because the schema accepts one number and the plan gives a range of 3–5 seconds.
