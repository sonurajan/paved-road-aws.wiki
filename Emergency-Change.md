# Emergency change

Full workflow: [`docs/runbooks/emergency-change.md`](https://github.com/sonurajan/paved-road-aws/blob/main/docs/runbooks/emergency-change.md). Policy as code: [`expedite-policy.yaml`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/emergency/expedite-policy.yaml). Alerting: [`break-glass-alert.eventbridge.json`](https://github.com/sonurajan/paved-road-aws/blob/main/pipelines/emergency/break-glass-alert.eventbridge.json).

**Principle:** ship an urgent fix fast without skipping the controls that matter, and leave a complete trail. Nothing is skipped silently.

## Flow

```
Incident declared (SEV1/2)
  └─ Incident commander approves expedited path, records INC id
       └─ PR (label: emergency, INC id in title) → 1 reviewer from owning team
            └─ Merge → pipeline with CHANGE_TYPE=emergency, INCIDENT_ID=INC-####
                 ├─ BuildAndAttest (minimum gates)
                 ├─ Synth + IaC policy gate
                 ├─ Dev deploy + smoke (staging soak deferred)
                 ├─ ProdApproval: IC + non-author engineer → SoD check
                 └─ Prod: canary 25% / 3 min, alarm rollback still on
  └─ Only if a manual action is unavoidable: EmergencyChange via TEAM (≤ 2 h)
  └─ Within 48 h: reconciliation
```

## Gates: standard vs emergency

| Gate | Standard | Emergency |
| --- | --- | --- |
| Secret scan | block | **block** |
| Unit tests | full suite | smoke suite (`@smoke`, < 5 min) |
| SBOM + Inspector | block Critical, High-with-fix, KEV | block Critical + KEV; High-with-fix → warn + ticket |
| Signing | required | **required** |
| IaC policy | block | **block** |
| Integration / e2e / perf | required | deferred to reconciliation |
| Staging soak | required | deferred |
| Prod approval | non-author teammate | IC + non-author engineer |
| Progressive delivery | ECS 10% / 10 min, Lambda 10% / 5 min | ECS 25% / 3 min, Lambda unchanged, **alarms still on** |

Every deferred gate creates a reconciliation task.

## Time-bound access

1. Request the `EmergencyChange` permission set in **AWS TEAM** with the incident ID.
2. A second approver approves. At most 2 hours, expires automatically.
3. EventBridge pages Security when the session starts. Scope: rollback, scale and AppConfig only.
4. **Break-glass** only if Identity Center or the IdP is down: MFA, incident session tag, 1 hour, pages Security every time.

## Reconciliation within 48 hours

1. Run the **full** pipeline on the same commit.
2. CloudFormation drift detection and AWS Config history: codify or revert every manual change.
3. Ticket any High-with-fix findings that were downgraded (30-day SLA).
4. Post-incident review: was the expedited path really needed?
5. Unreconciled after 48 h shows on the weekly control report ([`20_controls.sql`](https://github.com/sonurajan/paved-road-aws/blob/main/metrics/athena/20_controls.sql)) and escalates to the engineering manager.

## Abuse safeguards

- Requires a SEV1/SEV2 incident ID validated against the incident tool.
- Emergency share of prod deploys is reported per team. Over 10% in a month triggers a review.
