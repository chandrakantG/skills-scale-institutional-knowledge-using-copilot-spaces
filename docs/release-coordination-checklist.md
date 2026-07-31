# Release Coordination Checklist

Purpose: Standard checklist to ensure smooth, accountable releases across teams.

Pre-release (at least 4872 hours before release):
- [ ] Release owner named (Release Manager)
- [ ] Release scope confirmed and included in release notes
- [ ] All PRs merged and passes CI (tests & security scans)
- [ ] Deployment runbook and rollback plan available
- [ ] SRE / On-call review completed
- [ ] Security/Compliance sign-off (if needed)
- [ ] Support/Customer Success informed and prepared for possible issues
- [ ] Data and metrics instrumentation validated by Data team
- [ ] UX/Design sign-off for UI changes (if applicable)
- [ ] Legal/Compliance review completed (if applicable)

Release day:
- [ ] Deployment window and communication channels are active
- [ ] Release Manager monitors the pipeline and notes any deviations
- [ ] Smoke tests executed in staging and production (where applicable)
- [ ] Post-deploy verification checklist executed (owner & timestamped)

Post-release:
- [ ] Confirm health metrics (errors, latency, key KPIs) within expected range
- [ ] Post-release notes and known issues published
- [ ] Post-release retrospective/add action items if problems occurred

Escalation contacts:
- Release Manager:
- SRE on-call:
- PM / PdM:
- Support lead:
- Security contact:
