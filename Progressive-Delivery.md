# Progressive delivery

Full runbook: [`docs/runbooks/progressive-delivery.md`](https://github.com/sonurajan/paved-road-aws/blob/main/docs/runbooks/progressive-delivery.md). Critical services (`acme:critical=true`) must use it, and Guard rule `ECS_PROGRESSIVE_WITH_ROLLBACK` enforces that.

## How each compute type rolls out

| | ECS on Fargate (orders-api) | Lambda (payments-fn) | EKS |
| --- | --- | --- | --- |
| Mechanism | ECS built-in `CANARY`, ALB weighted forward, blue/green target groups | CodeDeploy alias traffic shifting | Argo Rollouts |
| Steps | test traffic → smoke-test hook → 10% for 10 min → 100% → 15 min bake | pre-traffic hook → 10% for 5 min → 100% | 10% / 10 min → 50% / 10 min → 100% |
| Automatic action | `ROLLBACK_ON_ALARM`: traffic back to blue, green drained | auto-rollback: alias back to previous version | analysis fails twice → abort, traffic back to stable |

Hooks: [`ecs_smoke_test.py`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lambda/hooks/ecs_smoke_test.py) (5 probes of `/health/deep` over the VPC-only test listener) and [`lambda_pre_traffic.py`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lambda/hooks/lambda_pre_traffic.py). EKS: [`rollout.yaml`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/eks/rollout.yaml).

## Rollback signals

| Signal | ECS | Lambda | EKS |
| --- | --- | --- | --- |
| Error rate | 5xx > 1% **per target group**, 2 of 3 min, ≥20 req/min | errors > 0.5%, 2 of 2 min | 5xx > 1% on canary |
| Latency | p99 > 1.2 s | p99 duration > 800 ms | p99 > 1.2 s |
| Saturation | circuit breaker | any throttle | pod readiness |

**Why these numbers.** With a 99.9% SLO the error budget is 0.1%. A 1% error rate burns it 10× too fast, the usual fast-burn signal. The 20 req/min floor stops a single error on idle traffic from tripping a rollback. Worked numbers are on [[Cost and Ownership]].

**Why per target group.** A canary on 10% of traffic that fails 5% of its requests shows up as only 0.5% load-balancer-wide, which wouldn't trip. On its own target group it's 5%, which does. This is covered by a CDK assertion test.

Teams can **tighten** these values. **Loosening** needs a platform exception with an expiry date.

## Manual rollback

| Platform | Action | Time |
| --- | --- | --- |
| ECS | `aws ecs stop-service-deployment --stop-type ROLLBACK` during canary/bake; after bake, re-run the last good execution | ≤ 10 min |
| Lambda | `aws deploy stop-deployment --auto-rollback-enabled` | ≤ 1 min |
| EKS | `kubectl argo rollouts abort <service>` | ≤ 1 min |

## Database changes: expand / contract

1. **Expand** (release N): an additive, backward-compatible migration runs as its own pipeline step *before* the code deploys.
2. **Migrate** (release N): code writes both shapes and reads the new one behind an **AppConfig** flag, which rolls back on alarm.
3. **Backfill**: idempotent, resumable job.
4. **Contract** (release N+1 or later, after a full release with no rollback): drop the old column or table.

Rolling back code never needs a schema rollback. Aurora PITR or backtrack is the last resort.
