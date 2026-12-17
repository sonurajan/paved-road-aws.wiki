# Design decisions

The choices I'd expect to be asked about, with the alternative I rejected and why.

| Decision | Alternative considered | Why I chose it | What it costs |
| --- | --- | --- | --- |
| **Controls in AWS, convenience in templates** | Put all controls in the CI templates | Controls hold even for teams on their old CI, so migration can be gradual without gaps | More moving parts across SCPs, Guard Hooks and admission |
| **CodePipeline V2 + CodeBuild** | GitHub Actions, Jenkins | IAM-native identity (no long-lived CI secrets), CloudTrail-recorded approvals, cross-account roles out of the box, events on EventBridge | Weaker developer UX, fewer marketplace integrations. If the company standardises on GitHub Actions, it assumes the *same* deploy roles through OIDC and the controls don't change |
| **CDK construct library** | Service Catalog; AWS Proton | Better developer ergonomics, typed extension points, unit-testable | Non-CDK teams need another entry point (Service Catalog would suit them). Proton is deprecated by AWS |
| **Account per team per environment** | Shared accounts with IAM separation | Clear blast radius; SCPs apply cleanly per OU | More accounts to vend and govern (Control Tower handles it) |
| **ECS built-in canary** | CodeDeploy blue/green for ECS | Native, fewer resources, lifecycle hooks, alarm rollback | Released October 2025, so check regional and CloudFormation coverage. Fallback: CodeDeploy blue/green |
| **ECR managed signing** | Notation + Signer step in the pipeline | No signing keys or tooling in the build | Released November 2025, same caveat. Fallback: Notation + Signer |
| **Argo Rollouts on EKS** | Plain Kubernetes rolling update | EKS has no native traffic shifting; Rollouts gives metric-based analysis | Not AWS-native; one more controller to run |
| **Alarms per target group** | One load-balancer-wide alarm | A small canary failure isn't diluted by healthy traffic | More alarms per service |
| **Detect-only first, then enforce** | Attach SCPs on day one | SCPs have no audit mode; a bad SCP can stop 40 teams | Enforcement arrives in wave 3, not week 1 |
| **Digest pinning everywhere** | Tags with immutability | The deployed thing is provably the scanned and signed thing | Slightly less readable manifests |
| **Exceptions expire by default (30 days)** | Open-ended waivers | Risk acceptance can't silently become permanent | Teams must renew or fix |
| **Single region** | Multi-region active/passive | Brief scope; stages and ECR replication are region-parameterised | Region loss = outage until a second region stage is added |

## AWS-specific risks I'd flag

- SCP size limit (5,120 characters) means splitting by concern, not merging.
- CodePipeline V2 bills per action-execution minute. Bake periods run inside ECS and CodeDeploy, not as CodeBuild waits, so they don't add build minutes.
- ECS built-in canary and ECR managed signing are recent features: confirm availability before rollout.

## Assumptions

- One primary region (ap-southeast-1).
- Source host is external (GitHub or GitLab) and connected through CodeConnections.
- The corporate IdP supports SCIM.
- Teams use CDK for their stage. Terraform teams can use the same deploy roles and gates; that's out of scope here.
- "Critical service" is a tag set by the service owner and reviewed by the platform team.
