# Supply chain security (DevSecOps view)

A delivery platform is also the organisation's software supply chain, so I treated it as one.

## Threat model (STRIDE over the delivery path)

| Asset / step | Threat | Control | Residual risk |
| --- | --- | --- | --- |
| Source | Tampering: unreviewed commit | branch protection, required review, CODEOWNERS on pipeline files, signed commits | compromised reviewer → IdP MFA, anomaly alerts |
| Pipeline definition | Elevation: team edits pipeline to skip gates | gates in the library; policy from platform repo tag; Guard Hook server-side | template bug hits all teams → canary releases of the template |
| Dependencies | Typosquat, dependency confusion, compromised package | CodeArtifact single upstream with origin controls; lockfile host check; Inspector `is_malicious` + CVE gate | zero-day in a trusted package → compromise runbook |
| Build runner | Poisoned runner or cache | ephemeral CodeBuild, no shared caches for release builds, least-privilege role | CodeBuild image supply chain → pinned image |
| CI identity | Stolen long-lived keys | no static keys; roles and OIDC; SCP denies access-key creation | session token theft → short sessions, GuardDuty |
| Artifacts | Image replaced after scan | immutable tags, push only from BuildAndAttest, digest pinning, managed signing, admission verification | ECS lacks admission → Config digest reconciliation |
| Deployment identity | Deploy role creates an admin role | permission boundary on every created role; SCP protects platform roles | boundary misconfig → Access Analyzer |
| Production admission | Unsigned or unknown workload | Lambda code signing Enforce, Kyverno verify, SCP prod-write limits | console change → break-glass alerts + drift |
| Evidence | Logs deleted | Object Lock compliance mode, separate Security OU, restricted KMS admins | none material |

## Provenance

Every artifact gets an `acme.provenance/v1` record: source repo, commit, builder ARN, gate version, digest, SBOM URI. It's written to the evidence bucket and emitted as an `ArtifactAttested` event. That gives **prod digest → commit → build → SBOM** in one Athena query. See the sample manifests in [`cdk/sample/`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/sample). Emitting SLSA-format attestations is the next maturity step.

## Vulnerability policy and exceptions

[`vuln-policy.yaml`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/security/vuln-policy.yaml):

- **Block:** Critical; High with a fix; CISA KEV; exploit available with a fix.
- **Warn:** High without a fix; Medium.
- **Remediation SLAs:** 7 / 30 / 90 days.

[`exceptions.yaml`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/security/exceptions.yaml): **per service**, with a reason, a compensating control and a named approver (Critical needs the risk board), **30 days max**. An expired exception stops matching, so the build fails again by itself. Every decision is written to `vuln-decision.json`. Unit tests: [`test_check_vulns.py`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/security/tests/test_check_vulns.py).

**Legacy baseline:** at onboarding, existing findings become time-boxed exceptions with SLA dates. Teams can adopt without a big-bang fix, while new findings block immediately.

## Compromised dependency response

Full runbook: [`compromised-dependency.md`](https://github.com/sonurajan/paved-road-aws/blob/main/docs/runbooks/compromised-dependency.md).

1. **Investigate:** query SBOMs in Athena for the package and bad versions, then join to running digests. Blast radius is a query, not a guess.
2. **Contain:** set bad versions to `Unlisted`/`Archived` in CodeArtifact and block the origin; deny affected digests (Kyverno on EKS, a pipeline check on ECS/Lambda); isolate egress to IOC domains; scale down or roll back if exploited.
3. **Eradicate and rebuild:** pin a clean version and rebuild through the normal pipeline (new digest, signature, SBOM). Use the expedited path if prod is affected.
4. **Revoke:** rotate reachable secrets; revoke Signer signatures for affected images.
5. **Assure:** Athena shows zero running digests with the package; review GuardDuty and CloudTrail for IOCs.

## Policy code in the repo

- SCPs: [`policies/scp/`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/scp)
- IAM: [`policies/iam/`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/iam)
- cfn-guard rules + tests: [`policies/guard/`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/guard)
- Kyverno admission + tests: [`policies/kyverno/`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/kyverno)
