# Performance Test Plan – Bookstore E-commerce

> Training example. The application URL and test accounts below are supplied test inputs. Confirm that the environment is authorized for performance testing before execution.

## 1. Application overview

The Bookstore E-commerce application supports user authentication and book collection management. The performance scope covers two business scenarios: adding a book to a user's collection and deleting a book from the collection.

Application URL: https://demoqa.com/login

The DemoQA URL above is confirmed as the approved target for this performance-testing exercise. Detailed application architecture, infrastructure topology, and environment sizing are not specified.

## 2. Objectives and scope

Evaluate application behavior under the specified load, stress, endurance, and spike workloads.

**In scope:**
- Launch and login.
- Navigate to the Book Store.
- Select a book and add it to the user's collection.
- Validate the Profile after adding a book.
- Delete a book.
- Logout.
- Monitor response times, transaction throughput, errors, and Web/App/DB resource utilization.

**Out of scope / not specified:**
- Other application journeys or business operations.
- Detailed infrastructure topology and component sizing.

## 3. Business scenarios

| ID | Scenario | Description | Load users | Stress users | Endurance users | Spike users |
|---|---|---|---:|---:|---:|---:|
| SCN001 | Add Book | Login, navigate to Book Store, select a book, add it to the collection, validate Profile, and logout. | 10 | 25 | 5 | 100 |
| SCN002 | Delete Book | Login, delete a book, and logout. | 10 | 25 | 5 | Not applicable |

Scenario mix is defined separately for each test type. The spike test is Add Book only; no Delete Book spike workload is specified.

### SCN001 – Add Book
1. Launch the application.
2. Login with a test account.
3. Go to Book Store.
4. Select a book.
5. Add the book to the collection.
6. Validate the book in the Profile.
7. Logout.

### SCN002 – Delete Book
1. Launch the application.
2. Login with a test account.
3. Delete a book.
4. Logout.

## 4. Workload model

| Test type | Total active users | Add Book users | Delete Book users | Add Book target | Delete Book target |
|---|---:|---:|---:|---:|---:|
| Load | 20 | 10 | 10 | 600 TPH | 300 TPH |
| Stress | 50 initial; ramp to 500 maximum | 25 initially | 25 initially | 600 TPH | 300 TPH |
| Endurance | 10 | 5 | 5 | 600 TPH | 300 TPH |
| Spike | 100 | 100 | 0 | 600 TPH | Not applicable |

**Common workload settings:**
- Ramp-up: 5 minutes.
- Ramp-down: 5 minutes.
- Think time (TT): 2 seconds between user actions.
- Pacing: calculate after the smoke test using Little's Law and measured transaction response time. See the pacing calculation note below.
- Load test: 1 hour at steady state, in addition to ramp-up and ramp-down.
- Stress test: increase by 50 users every 10 minutes, up to the planned maximum of 500 users; stop when an applicable SLA/acceptance criterion is crossed. The scenario split should remain 50% Add Book and 50% Delete Book unless the test controller design requires otherwise. The 50-user workload split in the table is the initial/planned baseline; the stress ramp ceiling is 500 total users (250 per scenario at a 50/50 split).
- Endurance test: 4 hours at steady state, in addition to ramp-up and ramp-down.
- Spike test: 1 hour at the planned spike-test duration, in addition to ramp-up and ramp-down; every 20 minutes, spike to 100 Add Book users, hold for 2 minutes, then return to the average-user level. The average-user level is not separately specified and must be configured/confirmed in the workload script.
- Four test accounts are shared across all virtual users. Randomly select book data for the relevant operations.

**Pacing calculation (after smoke test):** Use Little's Law, `L = λ × W`. For each business scenario, calculate the required average cycle time as `W = L / λ`, where `L` is the scenario's concurrent-user count and `λ` is the target transaction rate in transactions per second (TPH ÷ 3,600). Derive the pacing delay by subtracting the measured average transaction response time and the 2-second think time from the calculated cycle time. Validate the resulting pacing in a controlled run; do not finalize pacing until smoke-test response-time measurements are available.

## 5. Performance metrics and acceptance criteria

| Metric | Target / Rule | Scope | Evidence |
|---|---|---|---|
| Add Book transaction response time | ≤ 2 seconds per transaction | Business NFR | Transaction-level percentiles and average |
| Delete Book transaction response time | ≤ 5 seconds per transaction | Business NFR | Transaction-level percentiles and average |
| Page response time | ≤ 3 seconds, except during stress test | Application | Page/transaction response time |
| Error rate | ≤ 1% | Transactions | HTTP/application errors ÷ total transactions |
| CPU | ≤ 60% | Web/App/DB | Monitoring time series; peak and steady-state |
| Memory utilization | ≤ 15% utilization; compare pre-test, post-test, and steady state | Web/App/DB | Datadog memory time series and before/after comparison |
| Disk | ≤ 15% utilization; compare pre-test, post-test, and steady state | Web/App/DB | Datadog disk utilization time series |
| Memory leakage | No memory leakage | Web/App/DB | Long-duration memory trend / post-run comparison |
| Throughput | Add Book: 600 TPH; Delete Book: 300 TPH (all applicable tests) | Business transactions | Achieved TPH |
| Active users | Load: 20 (10 Add + 10 Delete); Stress: 50 initial (25 + 25), ramping to 500 maximum; Endurance: 10 (5 + 5); Spike: 100 Add Book users | Application | Load-generator/controller evidence |

The page response-time target is not applicable during the stress test, as specified. The transaction response-time and other acceptance criteria remain as listed; stop the stress test when an applicable SLA/acceptance criterion is crossed.

## 6. Test types

- **Load test:** 20 active users (10 Add Book and 10 Delete Book), with 5-minute ramp-up, 1-hour steady state, and 5-minute ramp-down.
- **Stress test:** Start with 50 active users (25 Add Book and 25 Delete Book); add 50 users every 10 minutes up to 500 total users, and stop when an applicable SLA/acceptance criterion is crossed.
- **Endurance test:** 10 active users (5 Add Book and 5 Delete Book), with 4-hour steady state, plus 5-minute ramp-up and ramp-down.
- **Spike test:** 100 Add Book users only, for 1 hour; every 20 minutes, hold the spike for 2 minutes and then return to the average-user level. Apply the common 5-minute ramp-up and ramp-down. Delete Book is not part of the spike workload.

Scalability and volume tests are not specified in the supplied requirements.

## 7. Test data

The following username/password pairs were supplied for test execution:

| # | Username | Password |
|---:|---|---|
| 1 | vaibhavnayan@16 | Vaibhavnayan@16 |
| 2 | gouthami | Gouthami@01 |
| 3 | surendra | Surendra@01 |

**Test data considerations:**
- Use the four supplied accounts across all virtual users. Reuse accounts as required by the workload; validate concurrent-session behavior and account contention during smoke testing.
- Randomly select book data for Add Book and Delete Book operations. Ensure a selected Delete Book item exists in the relevant account collection before deletion.
- Define collection reset/cleanup and repeatability procedures before execution so repeated iterations remain valid.
- Store credentials securely in the load-testing tool; do not hard-code them in scripts or publish them in test reports.

## 8. Environment

- **Application URL:** https://demoqa.com/login
- **Application:** Bookstore E-commerce (source flow provided through the DemoQA login URL).
- Monitoring tool: Datadog. Configure dashboards/monitors for Web/App/DB CPU, memory, disk, and long-duration memory trends. Exact host/service identifiers, environment sizing, Web/App/DB configuration, and network topology are not specified.
- Confirm that the target is an authorized performance-test environment and that the planned load is permitted before running tests.

## 9. Entry and exit criteria

**Entry criteria:**
- Target environment is available and approved for performance testing.
- Test accounts are provisioned, validated, and sufficient for the workload strategy.
- Required book data is available for Add Book and Delete Book flows.
- Scripts and business validations are reviewed.
- Monitoring is available for Web, App, and DB CPU, memory, and disk.
- The smoke test is completed and pacing is calculated using Little's Law and measured transaction response time.
- Datadog monitoring is configured and validated for the target Web/App/DB services.

**Exit criteria:**
- Planned workload for the applicable test type has completed, or an agreed stop condition has been reached.
- Transaction response times, page response times where applicable, error rate, throughput, and resource utilization have been reviewed against the stated criteria.
- Memory trends have been reviewed for potential leakage.
- Deviations, bottlenecks, errors, and test limitations are documented.

## 10. Open questions and resolutions

| # | Item | Resolution / current status |
|---:|---|---|
| 1 | Ramp-up, ramp-down, think time, and pacing | Ramp-up: 5 minutes; ramp-down: 5 minutes; think time: 2 seconds. Calculate pacing after the smoke test using Little's Law and measured average transaction response time. |
| 2 | Test durations | Load: 1 hour steady state; Stress: continue until an applicable SLA/acceptance criterion is crossed; Endurance: 4 hours steady state; Spike: 1 hour total. Ramp-up/ramp-down are additional. |
| 3 | Stress-test ramp, ceiling, and stop condition | Add 50 users every 10 minutes; maximum 500 active users; stop when an applicable SLA/acceptance criterion is crossed. |
| 4 | Spike profile | Every 20 minutes, increase to 100 Add Book users, hold for 2 minutes, then return to the average-user level. The numeric average-user level remains to be configured/confirmed. |
| 5 | Account allocation | Use the four supplied accounts across all test users; validate concurrent-session behavior during smoke testing. |
| 6 | Book data | Randomly select book data. Ensure Delete Book selects an item present in the account collection; define reset/cleanup between iterations. |
| 7 | Business throughput | Update targets for all applicable tests to Add Book: 600 TPH and Delete Book: 300 TPH. Delete Book is not applicable to the Add Book-only spike. |
| 8 | Memory threshold | Memory utilization threshold is 15%. Disk utilization threshold remains 15%. |
| 9 | Monitoring | Use Datadog for Web/App/DB CPU, memory, disk, and memory-trend evidence. Exact monitored service/host identifiers remain to be configured. |
| 10 | Application URL authorization | Yes. https://demoqa.com/login is confirmed as the approved target for this exercise. |

**Remaining execution dependencies:** pacing must be calculated from smoke-test measurements; the spike test's average-user level and Datadog service/host identifiers must be confirmed in the test environment. The 500-user stress ceiling is distinct from the 50-user initial/planned baseline shown in the workload table.
