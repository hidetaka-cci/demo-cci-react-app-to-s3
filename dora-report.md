# DORA Metrics Report — Week of 2026-11-26 to 2026-12-03

Generated: 2026-12-03 (UTC) | Branch: main | Project: demo-cci-react-app-to-s3

---

## Deployment Frequency

| | Value | Tier |
|---|---|---|
| This week | **0 deploys** | 🔴 Low |
| Last week | 0 deploys | 🔴 Low |
| Week-over-week delta | — | no change |

**Finding:** No workflows with jobs named `deploy`, `release`, `publish`, or `ship` were detected in the past 7 days (or the past 30 days). The project deploys to S3 but no automated deploy step is wired into CI on the main branch.

---

## Change Failure Rate

**⚠️ Insufficient data** — fewer than 3 deploy pipelines ran this week (0 total). Cannot calculate.

---

## Mean Time to Recovery (MTTR)

| | Value | Tier |
|---|---|---|
| This week | **N/A — no recovery** | 🔴 Low (effectively >1 week) |
| Last week | N/A | — |

**Finding:** The `nightly-audit` workflow (`audit` job) has been failing on **every single run** for at least 30 days straight — 22 consecutive failures with 0 recoveries. No MTTR can be computed because the pipeline never transitioned from failed back to success in the observation window.

---

## CI Health Snapshot (past 7 days)

| Workflow | Runs | Success | Failed | Success Rate |
|---|---|---|---|---|
| `nightly-audit` | 5 | 0 | 5 | 0% |
| `setup-workflow` | 1 | 1 | 0 | 100% |
| `chunk-task` | 1 | 1 | 0 | 100% |

---

## Recommendations

### 1. Fix or disable the broken `nightly-audit` workflow (Critical)
The `audit` job has had a **0% success rate for 30+ days**. This is burning CI credits (~28 credits/week), masking real CI health signals, and leaving the project in a persistent red state. Either diagnose and fix the root cause or disable the workflow until it can be fixed.

### 2. Add a deploy job to main-branch merges (Deployment Frequency: Low)
Since the project is a React app targeting S3, wire up a deploy step triggered on every merge to `main`. A simple `aws s3 sync build/ s3://your-bucket/` after the existing build job would immediately move Deployment Frequency from Low toward the High/Elite tier and unlock Change Failure Rate and MTTR tracking.

---

## Notes

- Lead Time for Changes is not calculable from CircleCI data alone — omitted.
- Week-over-week delta is unavailable for Deployment Frequency and MTTR because no deploy activity was recorded in either week.
- Slack posting was attempted but no Slack MCP integration is configured in this environment; report saved here instead.
