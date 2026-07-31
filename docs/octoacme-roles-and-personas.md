# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

---

## New / Expanded Personas (added)

For each new persona below we provide:
- Role summary
- Responsibilities (bulleted)
- Goals / success measures
- Typical communication cadence and handoffs
- Key interactions with existing roles

---

### Technical Program Manager (TPM)

Role summary:
Coordinates complex, cross-team technical initiatives and tracks dependencies across engineering teams.

Responsibilities:
- Drive cross-team plans for multi-team initiatives
- Maintain and update the dependency map and milestone tracking
- Run cross-team syncs and unblock cross-team blockers
- Escalate schedule risks and coordinate mitigations

Goals / success measures:
- Cross-team milestones met on time
- Reduced unresolved cross-team dependencies
- Clear visibility into technical workstreams and owners

Typical communication:
- Weekly cross-team dependency syncs
- As-needed deep dives with Engineering Managers and PMs

Key interactions:
- Works with PM and PdM for scope and priorities
- Coordinates with Engineering Managers, SREs, and Architects for execution and reliability

---

### Engineering Manager (EM)

Role summary:
Manages engineering team(s), supports career growth and technical delivery.

Responsibilities:
- People management, coaching, and performance reviews
- Capacity planning and resourcing decisions
- Technical direction and design oversight
- Ensure code quality and healthy engineering practices

Goals / success measures:
- Team delivery meets committed scope
- Team health and retention metrics
- Codebase maintainability and build/CI health

Typical communication:
- Sprint planning and capacity discussions with PM
- 1:1s and technical alignment with Developers

Key interactions:
- Partners with PM for sprint commitments and resourcing
- Works with TPM for cross-team coordination

---

### UX / Product Designer

Role summary:
Owns user experience, designs interfaces, and validates usability.

Responsibilities:
- Produce design mockups, prototypes, and specs
- Run usability tests and incorporate feedback
- Translate user needs into acceptance criteria
- Ensure accessibility and usability standards are met

Goals / success measures:
- Design acceptance in usability tests
- Reduced rework from UX issues in implementation
- High accessibility and user satisfaction metrics

Typical communication:
- Design reviews with PdM and Developers
- User research sessions shared with team

Key interactions:
- Works closely with PdM on requirements and prioritization
- Collaborates with Developers during implementation and QA

---

### Data Analyst / Data Engineer

Role summary:
Defines success metrics, builds dashboards, and validates data-driven decisions.

Responsibilities:
- Define and document metric specifications and instrumentation requirements
- Build dashboards and reports to track success metrics
- Analyze experiments and feature impact
- Ensure data quality and lineage for key metrics

Goals / success measures:
- Clear, accurate dashboards for success metrics
- Timely experiment analyses and insights
- Low incidence of instrumentation gaps

Typical communication:
- Metric scoping sessions with PdM and PM
- Regular dashboard reviews with stakeholders

Key interactions:
- Partners with PdM and PM to define measurable outcomes
- Works with Developers/Platform to implement telemetry

---

### Site Reliability Engineer (SRE) / On-call Engineer

Role summary:
Ensures production reliability, runbooks, and operational readiness.

Responsibilities:
- Create and maintain runbooks and SLO/alerting guidance
- Define alert thresholds and response playbooks
- Participate in incident response and post-incident reviews
- Capacity planning and reliability improvements

Goals / success measures:
- Improved incident mean-time-to-detect/resolve (MTTD/MTTR)
- Stable alerting with low noise
- Successful runbook-guided incident responses

Typical communication:
- On-call rotation handoffs and incident channels
- Pre-release reliability reviews with PM and Release Manager

Key interactions:
- Works with Developers for observability and instrumentation
- Coordinates with Release Manager for rollout and rollback plans

---

### Release Manager

Role summary:
Coordinates releases across services and teams to ensure safe deployments.

Responsibilities:
- Maintain release calendar and coordination plan
- Validate pre-release checklist for all teams
- Coordinate communications, rollback plans, and post-release verification
- Liaise with support/communications as needed

Goals / success measures:
- Predictable, low-risk releases
- Clear rollback and mitigation plans available
- Smooth cross-team release coordination

Typical communication:
- Release readiness syncs and status updates
- Post-release verification and reporting

Key interactions:
- Coordinates with PM, SRE, QA, and Communications/Support for release execution

---

### Business Analyst (BA)

Role summary:
Clarifies requirements, maps business rules, and ensures acceptance criteria are testable.

Responsibilities:
- Elicit requirements and produce example scenarios
- Draft clear acceptance criteria and rule mappings
- Validate requirements with stakeholders and PdM
- Support QA by clarifying edge cases and business logic

Goals / success measures:
- Reduced requirement rework during implementation
- Improved clarity of acceptance criteria
- Faster validation cycles with QA

Typical communication:
- Requirement workshops and stakeholder interviews
- Backlog refinement sessions with PdM and PM

Key interactions:
- Works with PdM and PM to translate business needs into backlog items

---

### Security / Compliance SME

Role summary:
Provides security guidance, conducts threat modeling and compliance reviews.

Responsibilities:
- Run security reviews and threat models for features
- Triage vulnerabilities and recommend fixes
- Ensure compliance checks (privacy, regulatory) are performed
- Define security-related acceptance criteria

Goals / success measures:
- Timely security reviews integrated into planning
- Reduced production vulnerabilities
- Compliance controls met as required

Typical communication:
- Early involvement during planning and pre-release reviews
- Security findings and remediation timelines communicated to PM/Developers

Key interactions:
- Engages with Developers, SRE, and PM early in planning and prior to releases

---

### Support / Customer Success Representative

Role summary:
Surfaces customer issues, provides product impact insights, and triages incoming incidents.

Responsibilities:
- Triage customer reports and classify impact and severity
- Provide context and reproduction steps to engineering teams
- Track and communicate status to customers and stakeholders
- Feed product insights back to PdM and PM

Goals / success measures:
- Faster resolution of customer-impacting issues
- Clear communication to customers during incidents
- Actionable feedback loops into product decisions

Typical communication:
- Incident channels and customer-facing updates
- Regular triage meetings with PM and SRE

Key interactions:
- Feeds critical issues to PM and PdM; works with SRE and Developers on incident resolution

---

### Legal / Compliance Advisor

Role summary:
Advises on contractual, privacy, and regulatory constraints affecting delivery.

Responsibilities:
- Review changes for legal and regulatory risk
- Advise on privacy, data handling, and contract implications
- Ensure release notes and product documentation meet compliance needs

Goals / success measures:
- No regulatory lapses or delays from late-stage legal reviews
- Clear guidance integrated early in planning

Typical communication:
- Consults with PM and PdM during planning and before releases
- Provide rapid reviews for high-priority releases

Key interactions:
- Works with PM, PdM, and Release Manager on regulatory-sensitive deliverables

---

## Suggested next steps

1. Add these personas as new sections in docs/octoacme-roles-and-personas.md (this file).
2. Add a short role-responsibility template (docs/role-responsibility-template.md) to standardize entries.
3. Add a release coordination checklist (docs/release-coordination-checklist.md) to reduce release ambiguity.
4. Review with PM, PdM, engineering leadership, SRE, Security, and Support for alignment and sign-off.
