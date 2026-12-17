# Accounts and access

## OUs and accounts

| OU / account | Purpose | Who can change it |
| --- | --- | --- |
| Security / Log Archive `333333333333` | Org CloudTrail, evidence bucket (Object Lock), delivery event bus, Athena | Security, via IaC only |
| Security / Audit `444444444444` | Security Hub, GuardDuty, Config aggregator, Inspector delegated admin | Security |
| Infrastructure / Delivery `111111111111` | All CodePipelines and CodeBuild projects | Platform |
| Infrastructure / Artifacts `222222222222` | ECR (immutable, managed signing), CodeArtifact, signed Lambda bucket, Signer profile | Platform; pushes only from `BuildAndAttest` roles (SCP 03) |
| Workloads NonProd / `<team>-dev`, `<team>-staging` | Team environments | Pipeline; developers have write in dev only |
| Workloads Prod / `<team>-prod` | Production | Pipeline only. Humans get read, except time-bound `EmergencyChange` |
| Sandbox | Experiments, no prod data, budget alarms | Teams |

Accounts are vended by **Control Tower Account Factory**. Each workload account is bootstrapped with `cdk bootstrap --trust 111111111111` and a scoped `--cloudformation-execution-policies` that requires the [deploy permission boundary](https://github.com/sonurajan/paved-road-aws/blob/main/policies/iam/deploy-permission-boundary.json). A team's CloudFormation can only create roles that carry that boundary, which closes privilege escalation through IaC.

## Human access to production

- **IAM Identity Center** federated with the corporate IdP (SAML + SCIM). No IAM users exist anywhere (SCP 01).
- Default in prod: **`ReadOnlyOps`**. Permission sets are listed in [`identity-center-permission-sets.md`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/iam/identity-center-permission-sets.md).
- Write access only through:
  - **`EmergencyChange`**: granted by the AWS TEAM broker for at most 2 hours, needs an incident ID and a second approver.
  - **Break-glass** ([trust policy](https://github.com/sonurajan/paved-road-aws/blob/main/policies/iam/break-glass-trust.json)): only if Identity Center is down. MFA, incident session tag, 1 hour, pages Security on every use.
- Approver identity uses `sts:SourceIdentity`, which survives role chaining, so every prod change traces to a person.

## Service control policies

Full notes in [`policies/scp/README.md`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/scp/README.md).

| SCP | Attached to | What it guarantees |
| --- | --- | --- |
| [`01-protect-security-baseline`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/scp/01-protect-security-baseline.json) | Root (all OUs except Security) | Audit and detection can't be switched off; no IAM users or access keys; approved regions only |
| [`02-prod-changes-via-pipeline-only`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/scp/02-prod-changes-via-pipeline-only.json) | Workloads/Prod | Only CDK pipeline roles, the EKS deployer, `EmergencyChange` and break-glass can change prod |
| [`03-registry-and-signing-integrity`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/scp/03-registry-and-signing-integrity.json) | Infrastructure (Artifacts) | Only `BuildAndAttest` roles push images; only the signing admin changes Signer profiles |

SCPs have no audit mode, so during migration the same intent runs first as AWS Config rules and CloudTrail Lake queries in detect-only mode (see [[Metrics and Adoption]]).

## Audit trail

Org CloudTrail plus EventBridge delivery events land in an **S3 Object Lock (compliance mode)** bucket in the Security OU, with a KMS key whose admins are restricted. That store is the single source for evidence and for metrics.
