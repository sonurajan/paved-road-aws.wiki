# Acme paved-road delivery platform on AWS

This wiki is the guided tour of my submission for the **DevOps Engineer Senior (DO-SR)** technical assessment. The selected cloud is **AWS**, used throughout. All account IDs, names and ARNs are fictitious (organisation "Acme").

The brief: give **40 product teams** running on **ECS, EKS and Lambda** a "paved road" to production that is fast to use, hard to bypass, and auditable, without a big-bang rewrite of how teams work today.

[![Architecture: animated preview](https://raw.githubusercontent.com/sonurajan/paved-road-aws/main/diagrams/architecture-preview.gif)](https://github.com/sonurajan/paved-road-aws/blob/main/diagrams/architecture.svg)

*Click the diagram for the full animated SVG. Editable source: [`diagrams/architecture.drawio`](https://github.com/sonurajan/paved-road-aws/blob/main/diagrams/architecture.drawio).*

## The idea in one line

**Controls live in AWS, convenience lives in versioned templates.**

- **Controls in AWS** (SCPs, pipeline-only deploy roles, code signing, Guard Hooks, admission policies, an Object Lock evidence store) hold even for a team still on its old CI tool. That is what lets adoption be gradual without leaving gaps.
- **Convenience in templates**: a semver-versioned CDK construct library, `@acme-platform/paved-road`, gives each compute type a ready pipeline with every mandatory gate, progressive delivery and evidence capture. Teams can add steps. They cannot remove or reorder gates.
- **Teams keep ownership** of their code, their CDK stage, their tests, their alarm thresholds (tighten only) and their on-call.

## How the brief's requirements are met

| Requirement | Where | Wiki page |
| --- | --- | --- |
| Central standards, reusable and versioned | CDK construct library + pinned policy tag | [[Pipeline and Gates]] |
| Production access federated, least privilege, auditable | Identity Center, SCP 02, break-glass alerting, CloudTrail to Object Lock | [[Accounts and Access]] |
| Progressive delivery with automated rollback for critical services | ECS built-in canary, CodeDeploy Lambda canary, Argo Rollouts on EKS | [[Progressive Delivery]] |
| Teams retain application ownership | Typed extension points, RACI | [[Pipeline and Gates]], [[Cost and Ownership]] |
| Tests not bypassed for urgent changes | Expedited path keeps a minimum gate set | [[Emergency Change]] |
| Metrics and adoption without a big-bang rewrite | DORA + control metrics, four migration waves | [[Metrics and Adoption]] |
| DevSecOps view of the supply chain | STRIDE threat model, provenance, vuln policy, compromise runbook | [[Supply Chain Security]] |

## Pages

1. [[Architecture]]: trust boundaries, traffic, failure domains
2. [[Accounts and Access]]: OUs, accounts, Identity Center, SCPs, break-glass
3. [[Pipeline and Gates]]: stage order, blueprints, extension points, controls as code
4. [[Progressive Delivery]]: canary mechanics, rollback signals, expand/contract migrations
5. [[Emergency Change]]: the expedited path and 48-hour reconciliation
6. [[Supply Chain Security]]: threat model, provenance, risk policy, compromised dependency response
7. [[Metrics and Adoption]]: DORA, control metrics, anti-gaming, migration waves
8. [[Cost and Ownership]]: cost estimate, rollback threshold maths, RACI, day-two
9. [[Design Decisions]]: the trade-offs I made and why
10. [[Validation and Local Setup]]: run every check offline, repo layout, deploying for real

## Where to start

- **Short on time:** read [`docs/submission.pdf`](https://github.com/sonurajan/paved-road-aws/blob/main/docs/submission.pdf), then [[Design Decisions]].
- **Want to see code:** [`cdk/lib/platform/paved-road-pipeline.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/platform/paved-road-pipeline.ts) and [`policies/`](https://github.com/sonurajan/paved-road-aws/blob/main/policies).
- **Want to run it:** [[Validation and Local Setup]]. No AWS account needed.

## Authorship and AI use

Designed and written by **Sonu Rajan**. I made the architecture decisions and trade-offs. I used an AI assistant (Anthropic Claude) to move faster on drafting, code and policy scaffolding, and local validation runs. I reviewed and own all of it, and I'm happy to walk through any decision.
