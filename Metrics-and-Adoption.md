# Metrics and adoption

## What we measure

**DORA** (per team, 30-day trailing):

- Deployment frequency
- Lead time for changes (first commit → prod success)
- Change failure rate (failed or rolled-back deploys, plus hotfixes within 24 h, plus incident-linked deploys)
- Failed deployment recovery time

**Control metrics:**

- Paved-road coverage (share of prod writes made by pipeline roles)
- Human writes in prod
- Prod digests without attestation
- Emergency changes unreconciled after 48 h
- Exceptions past expiry
- Gate bypass attempts (denied by SCP or Guard Hook)
- Template version lag

## How it's collected

CodePipeline, CodeBuild, CodeDeploy, ECS and Inspector events → per-account EventBridge rule (deployed by StackSets, [`forward-delivery-events.json`](https://github.com/sonurajan/paved-road-aws/blob/main/metrics/eventbridge/forward-delivery-events.json)) → central bus in Log Archive → Firehose → Object Lock S3 → Athena with partition projection → dashboards. Commit timestamps come from source webhooks; incidents from the incident tool's API.

SQL: [`00_tables.sql`](https://github.com/sonurajan/paved-road-aws/blob/main/metrics/athena/00_tables.sql), [`10_dora.sql`](https://github.com/sonurajan/paved-road-aws/blob/main/metrics/athena/10_dora.sql), [`20_controls.sql`](https://github.com/sonurajan/paved-road-aws/blob/main/metrics/athena/20_controls.sql).

## Safeguards against gaming

- Metrics come only from system events, never self-reported spreadsheets.
- Speed is always shown next to stability. Deploy frequency never appears without change failure rate.
- Rollbacks and hotfixes count as failures, so splitting one change into many "successful" deploys plus fixes doesn't help.
- Reported per team and service, never per individual, and not tied to compensation.
- Definitions are fixed centrally and versioned. Changing one needs platform and engineering leadership sign-off.
- A quarterly sample audit compares the dashboard with CloudTrail.

## Migration without a big-bang rewrite

| Wave | Weeks | What happens | Exit criteria |
| --- | --- | --- | --- |
| 0. See the baseline | 1–3 | Org trail, evidence bus, Config rules, Security Hub in **detect-only** mode. Measure current DORA and controls for all 40 teams | Baseline dashboard published |
| 1. Pilot | 3–8 | 3 volunteer teams (one each ECS, Lambda, EKS) adopt the full template, with platform pairing | Pilot DORA no worse; ≥2 teams would recommend; template v1.0 cut |
| 2. Strangler steps | 6–20 | (a) Existing pipelines switch prod deploys to the pipeline deploy roles, removing broad human prod access early. (b) Add the evidence step to existing pipelines. (c) Adopt the template service by service, critical services first | ≥80% of prod deploys through pipeline roles |
| 3. Enforce | 16–26 | Detect-only rules become SCPs (per OU), Guard Hooks and Kyverno `Enforce`. Teams outside the template get expiring exceptions | ≥95% paved-road coverage; no human prod writes outside emergency |

**Support model:** the platform is run as a product, with office hours, a per-team migration scorecard, docs, and a template PR bot. Teams can keep their existing CI during wave 2, because the controls are enforced in AWS, not in the CI tool.
