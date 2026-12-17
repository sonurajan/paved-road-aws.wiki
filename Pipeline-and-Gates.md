# Pipeline and gates

## One pipeline construct, fixed stage order

[`cdk/lib/platform/paved-road-pipeline.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/platform/paved-road-pipeline.ts) defines `PavedRoadPipeline` (CodePipeline **V2**, CDK Pipelines, cross-account KMS keys with rotation). The stage order is fixed:

1. **Source:** CodeConnections, branch `main` (protected, reviewed PRs).
2. **BuildAndAttest:** the *only* build. Secret scan, unit tests, dependency-source check, container or zip build, SBOM, Inspector scan against the vulnerability policy, publish by digest, signature check. Writes `artifact-manifest.json` and a provenance record. Script: [`build-and-attest.sh`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/buildspecs/build-and-attest.sh).
3. **Synth:** `cdk synth -c artifactManifest=…`, so the digest is baked into the templates. No tags, ever.
4. **Dev:** **IaCPolicyGate** (cfn-guard rules from the *platform* repo at a pinned tag, so a team PR can't weaken them), team build checks, deploy, team tests.
5. **Staging:** deploy the **same digest**, then team tests.
6. **Prod:** **ProdApproval** (manual), then **SeparationOfDutiesCheck** ([`check_sod.py`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/buildspecs/check_sod.py): approver ≠ commit author), then progressive deploy.

Shared gate wiring lives in [`gates.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/platform/gates.ts) and the evidence store in [`evidence-stack.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/platform/evidence-stack.ts).

## Blueprints

| Compute | Blueprint | Progressive delivery |
| --- | --- | --- |
| ECS on Fargate | [`ecs-canary-service.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/blueprints/ecs-canary-service.ts) | ECS built-in `CANARY`, blue/green target groups, lifecycle hook |
| Lambda | [`lambda-canary-function.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/blueprints/lambda-canary-function.ts) | CodeDeploy `Canary10Percent5Minutes`, pre-traffic hook, code signing **Enforce** |
| EKS | [`eks-rollout-service.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/lib/blueprints/eks-rollout-service.ts) + [`pipelines/eks/`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/eks) | Argo Rollouts canary with CloudWatch analysis |

Sample pipelines for three fictitious services (`orders-api`, `payments-fn`, `catalog-svc`) are wired in [`cdk/bin/app.ts`](https://github.com/sonurajan/paved-road-aws/blob/main/cdk/bin/app.ts).

## Team extension points

```ts
extensions: {
  extraBuildChecks: (src) => [new ShellStep('ContractTests', { input: src, commands: ['make contract-test'] })],
  postDeployTests: (env, src) => [new ShellStep(`Integration-${env}`, { input: src, commands: [`make integration-test ENV=${env}`] })],
  extraNonProdEnvs: [{ name: 'Perf', account: '400000000004' }],
}
```

| Teams **may** | Teams **may not** |
| --- | --- |
| Add checks and tests | Remove or reorder gates |
| Add non-prod environments | Deploy mutable tags |
| Tighten alarm thresholds | Disable rollback |
| Choose CPU, memory, scaling | Loosen thresholds without a time-boxed exception |
| Own everything inside their `appStage` | |

The "may not" column is also enforced server-side by the CloudFormation Guard Hook, so editing the pipeline locally doesn't get around it.

## Versioning

- Published to CodeArtifact with semver. Minor and patch versions arrive as automated upgrade PRs.
- A major version gets a **90-day deprecation window**. The Guard rule set carries the same version tag (`GATE_VERSION`).
- Every stack is tagged `acme:paved-road-version`, so version lag is a query, not a survey.
- Templates are released through the paved road themselves, canary to pilot teams first.

## Controls as code

| Gate | AWS-native mechanism | Blocks on | Artifact |
| --- | --- | --- | --- |
| Tests | CodeBuild + report group | any failing unit or contract test | `build-and-attest.sh` |
| IaC policy | cfn-guard in pipeline **and** CloudFormation Guard Hook | public or unencrypted S3, `Action:*`, writable root FS, ECS without progressive + rollback, unsigned Lambda, mutable ECR | [`acme-paved-road.guard`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/guard/acme-paved-road.guard) + 9 tests |
| Secrets | gitleaks; Secrets Manager at runtime; no static keys | any detected secret | `build-and-attest.sh` |
| Dependencies | CodeArtifact single upstream; lockfile host check | package from an unapproved host | [`check_lockfile_sources.py`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/security/check_lockfile_sources.py) |
| Vulnerabilities / SBOM | Inspector SBOM Generator (CycloneDX) + `scan-sbom`; continuous ECR scanning | Critical; High with fix; CISA KEV; expired exception | [`check_vulns.py`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/security/check_vulns.py) + 6 tests |
| Signing | ECR managed signing (Signer); Lambda code signing Enforce; Kyverno verify on EKS | unsigned image, zip or pod | [`verify-images.yaml`](https://github.com/sonurajan/paved-road-aws/blob/main/policies/kyverno/verify-images.yaml) |
| Prod approval | CodePipeline manual approval + SoD step | no approval, or approver = author | `check_sod.py` |
| Admission | Kyverno on EKS; SCP + deploy role on ECS/Lambda | non-ECR registry, tag instead of digest, root or privileged | `policies/kyverno/` + 6 tests |

### Honest gaps and how I cover them

- **ECS has no admission controller.** Signature and digest are enforced earlier: only `BuildAndAttest` can push (SCP 03), tags are immutable, prod writes come only from pipeline roles (SCP 02), and task definitions are synthesised only from the attested manifest. AWS Config checks running task definitions against attested digests.
- **CodePipeline can't stop self-approval.** The SoD step fails the run after approval if approver = author.
- **Platform deployment hooks** (smoke test and pre-traffic Lambdas) are exempt from code signing through explicit `acme:signing-exempt` metadata, because they ship inside the pinned library. Signing them is the next step.
