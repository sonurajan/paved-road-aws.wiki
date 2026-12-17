# Cost and ownership

## CI/CD cost estimate

Reproduce with `python3 tools/cost_estimate.py` ([source](https://github.com/sonurajan/paved-road-aws/blob/main/tools/cost_estimate.py)). Every input is a named assumption at the top of the file. Full write-up: [`docs/calculations.md`](https://github.com/sonurajan/paved-road-aws/blob/main/docs/calculations.md).

| Input | Value |
| --- | --- |
| Services | 40 teams × 1.5 = 60 |
| Pipeline runs | 6 per service per working day × 22 = 7,920 / month |
| Promoted to prod | 35% = 2,772 / month |
| CodePipeline V2 | $0.002 per action-execution minute |
| CodeBuild | $0.005 / min small, $0.010 / min medium (assumed 2× small) |
| Build minutes per run | 31 (12 medium + 19 small) |
| Prod action minutes | 8 deploy + 30 canary/bake + 45 approval wait (assumes the wait is billed) |

```
CodeBuild:    7,920 runs x $0.215            = $1,703/month
CodePipeline: 602,316 action-min x $0.002   = $1,204/month
CI/CD total:  ~$2,907/month (excludes Inspector, ECR storage, NAT, evidence storage)
```

Prices are us-east-1 list; check ap-southeast-1 in the AWS Pricing Calculator before budgeting. The biggest levers are build minutes per run and how long runs sit at prod approval. The largest platform-driven cost outside CI/CD is a NAT gateway per AZ in prod, a deliberate resilience trade-off (non-prod uses one). Evidence moves to Glacier Instant Retrieval after 90 days.

## Rollback threshold maths

- **1% error rate:** a 99.9% SLO leaves a 0.1% error budget. 1% burns it 10× too fast. Sustained for 2 of 3 minutes → rollback.
- **Per target group:** a canary failing 5% of its 10% share is only 0.5% overall, but 5% on its own target group.
- **20 req/min floor:** below it the rate is treated as 0, so one error on idle traffic can't roll back. Trade-off: at exactly 20 req/min, one error is already 5%. Low-traffic services should raise the floor or use an absolute count.
- **Latency (p99 1.2 s ECS, 800 ms Lambda):** example SLO values. Teams set their own, below the platform ceiling.

## RACI

| Activity | Platform | Security | Product team | Risk board |
| --- | --- | --- | --- | --- |
| Template and gate changes | A/R | C | C | – |
| Policy rules (Guard, Kyverno, vuln policy) | R | A | C | I |
| Application code, stage, tests, alarms | C | I | A/R | – |
| Prod approval | I | I | A/R (non-author) | – |
| Exceptions: High / Critical | I | R | R | – / A |
| Emergency change | C | I (paged) | A/R | – |
| Evidence store and metrics | R | A | I | I |

## Day two

- Platform on-call covers pipelines and templates. Pipeline failures caused by the platform are platform incidents.
- Templates ship through the paved road themselves, canary to pilot teams first.
- Product teams own their service on-call and their alarm thresholds.
