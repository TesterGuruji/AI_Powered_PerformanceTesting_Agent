# Workload Modelling Reference

| Parameter | Meaning |
|---|---|
| Concurrent users | Users simultaneously active in the workload |
| TPS | Transactions processed per second |
| RPS | Requests processed per second |
| Ramp-up | Time to reach target workload |
| Ramp-down | Time to reduce workload |
| Think time | User wait between actions |
| Pacing | Controlled interval between iterations |
| Duration | Total test execution period |

Validation: check scenario percentages total 100%; check user allocations reconcile with total; do not infer TPS from concurrency without sufficient timing assumptions; preserve source values and units; report missing values rather than inventing them.