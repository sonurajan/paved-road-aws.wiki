# Validation and local setup

Everything below runs **offline**. No AWS account is needed.

## Prerequisites

- Node.js 20+
- Python 3.11+ with `pyyaml`
- [cfn-guard v3](https://github.com/aws-cloudformation/cloudformation-guard)
- [Kyverno CLI](https://github.com/kyverno/kyverno) 1.16+

## Run every check

```bash
git clone https://github.com/sonurajan/paved-road-aws.git
cd paved-road-aws
./tools/validate.sh   # set CFN_GUARD=/path/to/cfn-guard KYVERNO=/path/to/kyverno if not on PATH
```

Script: [`tools/validate.sh`](https://github.com/sonurajan/paved-road-aws/blob/main/tools/validate.sh).

| Check | Command | Result at submission |
| --- | --- | --- |
| TypeScript compiles | `npx tsc --noEmit` | OK |
| CDK assertion tests (canary config, alarm rollback, digest pinning, code signing, stage order, Object Lock) | `npx jest` | 9/9 pass |
| CDK synth, offline (4 stacks + 9 application stages) | `npx cdk synth` | OK |
| cfn-guard rule unit tests | `cfn-guard test` | 9/9 pass |
| cfn-guard against every synthesised template | `cfn-guard validate --data cdk.out` | 10 pass, 3 skip, 0 fail |
| Kyverno policy tests | `kyverno test policies/kyverno/tests` | 6/6 pass |
| Vulnerability gate | `python3 -m unittest` | 6/6 pass |
| Shell, Python, JSON, YAML syntax | see script | OK |

## Try a single blueprint

```bash
cd cdk && npm ci
npx cdk synth Orders-OrdersApi-Pipeline/Prod/Service      # ECS canary service
npx cdk synth Payments-PaymentsFn-Pipeline/Prod/Function  # Lambda canary function
```

## Repository layout

```
cdk/                  @acme-platform/paved-road (CDK v2, TypeScript)
  lib/platform/       PavedRoadPipeline, mandatory gates, evidence stack
  lib/blueprints/     ECS canary service, Lambda canary function, EKS rollout service
  lambda/hooks/       deployment hooks (ECS smoke test, Lambda pre-traffic)
  test/               CDK assertion tests
  sample/             sample artifact manifests
policies/             SCPs, IAM, cfn-guard, Kyverno (each with tests)
pipelines/            build gates, vuln policy, EKS rollout, emergency path
metrics/              EventBridge forwarding, Athena tables, DORA and control queries
docs/                 submission (md + pdf), runbooks, calculations
diagrams/             draw.io source, animated SVG, static PNG
tools/                validate.sh, cost_estimate.py
```

## Deploying for real (not done here)

1. **Landing zone:** Control Tower with the OUs on [[Accounts and Access]]. Attach the SCPs in detect-only mode first.
2. **Bootstrap** each workload account: `cdk bootstrap aws://<acct>/ap-southeast-1 --trust 111111111111 --cloudformation-execution-policies <boundary-scoped policy>`.
3. Deploy `Platform-Evidence` to Log Archive, then each `*-Pipeline` stack to Delivery. Pipelines self-mutate from then on.
4. Register the Guard rules as a **CloudFormation Guard Hook** in all workload accounts through StackSets.

## Editing the diagram

Open [`diagrams/architecture.drawio`](https://github.com/sonurajan/paved-road-aws/blob/main/diagrams/architecture.drawio) in [diagrams.net](https://app.diagrams.net) or the VS Code Draw.io extension, then export:

```bash
cd diagrams
drawio -x -f svg --svg-theme light -o architecture.svg architecture.drawio   # animated
drawio -x -f png -s 2 -o architecture.png architecture.drawio                 # static, for the PDF
```

## Omitted on purpose

Application code, Dockerfiles, team `Makefile` targets and lockfiles belong to each team's repo. Tool installation (gitleaks, inspector-sbomgen, kubectl, Argo Rollouts plugin) belongs in a platform-owned CodeBuild image pinned by digest.

## Known limitations

- AWS API calls in `build-and-attest.sh` (Inspector, ECR signing status, Signer) were written against current docs but not executed.
- Kyverno signature verification needs a live registry and Signer certificate, so it isn't in the offline tests (the baseline rules are).
- Athena SQL targets engine v3 and hasn't been run.
- Single region.
