# Architecture

[![Architecture diagram](https://raw.githubusercontent.com/sonurajan/paved-road-aws/main/diagrams/architecture.png)](https://github.com/sonurajan/paved-road-aws/blob/main/diagrams/architecture.svg)

*Static PNG shown here. The [animated SVG](https://github.com/sonurajan/paved-road-aws/blob/main/diagrams/architecture.svg) shows the flows moving. Source: [`architecture.drawio`](https://github.com/sonurajan/paved-road-aws/blob/main/diagrams/architecture.drawio), official AWS icon set.*

## Trust boundaries

The box borders in the diagram are trust boundaries:

1. **External source host** (GitHub or GitLab) sits outside AWS. Its only way in is **CodeConnections** into the Delivery account.
2. **The AWS Organization.**
3. **Each OU** has its own SCPs.
4. **Each account** is a hard IAM boundary. Workload accounts trust only the Delivery account's CDK roles for deployment.
5. **Inside a workload account**, the VPC separates the internet-facing ALB from private tasks. The canary test listener is reachable only from inside the VPC.

## Traffic direction

- **Customer ingress:** Internet → ALB :443 (TLS 1.2+, WAF optional) → ECS tasks in private subnets → Aurora.
- **Egress:** tasks reach AWS APIs only through VPC endpoints (ECR, S3, Logs, STS). Internet egress goes through a NAT gateway per AZ and AWS Network Firewall with a domain allow-list.
- **Deployment:** one way only, from Delivery into workload accounts. Workload accounts never call back into Delivery.
- **Evidence:** every account forwards delivery events to a central EventBridge bus in Log Archive, then Firehose to an Object Lock S3 bucket, queried with Athena.

## Failure domains

| Domain | Blast radius | Mitigation |
| --- | --- | --- |
| AZ | 1/3 of tasks | 3 AZs, NAT gateway per AZ in prod, ALB cross-zone, ECS spreads tasks |
| Account | one team, one environment | per-team per-environment accounts; SCPs limit what a compromised role can do |
| Region (ap-southeast-1) | everything | out of scope for the brief. ECR replication and CDK stages are region-parameterised, so a second region (for example ap-southeast-5, Malaysia) is a stage addition |
| Delivery account / CodePipeline | no new deployments; running services unaffected | pipelines are code and redeployable; emergency path can run from a standby pipeline in a second region |
| Shared registry | no new deployments; running tasks keep cached images | ECR cross-region replication; pull-through only from inside the org |

## Ownership

Every cluster in the diagram is labelled with its owner:

- **Platform team:** Infrastructure OU, templates, guardrails.
- **Security:** Security OU, policies, risk acceptance.
- **Product teams:** the application stages in their own workload accounts.

See [[Accounts and Access]] for the account list and [[Cost and Ownership]] for the RACI.
