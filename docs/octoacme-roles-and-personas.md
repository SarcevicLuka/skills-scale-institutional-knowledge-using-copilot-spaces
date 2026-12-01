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

## Release Managers

### Role Summary
Release Managers coordinate release readiness, scheduling, and execution across technical and business stakeholders.

### Responsibilities
- Define release windows and coordinate go/no-go decisions
- Verify that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Coordinate deployment, rollback, release notes, and stakeholder announcements
- Track release readiness and communicate risks or delays

### Goals
- Reduce deployment risk and operational disruption
- Provide clear, repeatable release and rollback processes
- Ensure stakeholders and support teams have accurate release information

### Typical Communication
- Release readiness reviews and go/no-go meetings
- Deployment runbooks and rollback plans
- Release announcements and post-deployment status updates

### Interactions with Existing Roles
- Work with Developers to confirm implementation readiness and rollback dependencies.
- Coordinate with Project Managers on schedules, dependencies, and escalation decisions.
- Use QA/Testing evidence to confirm acceptance before release.
- Partner with Product Managers and stakeholders on scope, communications, and release approvals.

---

## Security Leads

### Role Summary
Security Leads establish security requirements and provide guidance for technical risks, vulnerabilities, and incident response.

### Responsibilities
- Define applicable security requirements and review security-sensitive changes
- Assess vulnerabilities and coordinate remediation priorities
- Support threat modeling and security testing
- Coordinate security incident communication and follow-up actions

### Goals
- Reduce security risk in delivered features
- Improve security awareness across the delivery team
- Ensure vulnerabilities are remediated and incidents produce actionable improvements

### Typical Communication
- Security reviews and threat-modeling sessions
- Vulnerability and incident reports
- Security acceptance criteria and remediation tracking

### Interactions with Existing Roles
- Guide Developers on secure implementation and remediation.
- Work with QA/Testing to ensure required security checks are planned and completed.
- Help Product Managers understand security trade-offs and priority impacts.
- Partner with Project Managers to track security risks and escalation needs.

---

## Business Analysts

### Role Summary
Business Analysts translate stakeholder needs into clear, traceable requirements and identify process or workflow gaps.

### Responsibilities
- Gather and validate business, process, and functional requirements
- Document workflows, edge cases, and acceptance details
- Trace requirements to project outcomes and backlog items
- Facilitate requirement reviews and resolve ambiguities

### Goals
- Improve requirement clarity and completeness
- Reduce rework caused by misunderstood or missed needs
- Ensure delivered work maps to measurable business outcomes

### Typical Communication
- Stakeholder and requirements workshops
- Process flows, requirements, and decision logs
- Backlog refinement and acceptance-criteria reviews

### Interactions with Existing Roles
- Collaborate with Product Managers on priorities, outcomes, and scope.
- Clarify requirements and edge cases with Developers during planning and implementation.
- Help QA/Testing translate requirements into acceptance and test scenarios.
- Work with Project Managers to expose scope changes and dependencies.

---

## Customer/Support Representatives

### Role Summary
Customer/Support Representatives represent customer impact and operational needs, bringing support experience and recurring feedback into delivery decisions.

### Responsibilities
- Aggregate customer issues, requests, and support trends
- Document known issues and supportable workflows
- Reproduce customer scenarios and validate operational readiness
- Communicate known issues and post-release outcomes

### Goals
- Improve customer experience and supportability
- Surface recurring problems early
- Ensure teams understand operational and customer-impact consequences

### Typical Communication
- Customer feedback summaries and support escalations
- Issue reproduction notes and known-issue lists
- Release support briefings and post-release reports

### Interactions with Existing Roles
- Share customer evidence and feedback with Product Managers for prioritization.
- Work with Developers and QA/Testing to reproduce issues and validate fixes.
- Coordinate with Release Managers and Project Managers on rollout communications and support readiness.
- Provide Stakeholders with clear customer-impact and known-issue updates.

---

## Data/Analytics Partners

### Role Summary
Data/Analytics Partners define success measurement, ensure reliable telemetry, and help teams use evidence to evaluate outcomes.

### Responsibilities
- Define success metrics and analysis approaches
- Specify instrumentation and data-quality requirements
- Analyze delivery, adoption, quality, and business outcomes
- Recommend adjustments based on observed results

### Goals
- Improve the reliability and usefulness of project metrics
- Enable data-informed prioritization and decisions
- Demonstrate whether delivered work achieves intended outcomes

### Typical Communication
- Metrics plans and dashboard definitions
- Instrumentation and data-quality reviews
- Analysis reports and outcome updates

### Interactions with Existing Roles
- Partner with Product Managers to define success measures and interpret outcomes.
- Coordinate with Developers on telemetry, event design, and reporting needs.
- Support QA/Testing with data-quality and acceptance validation.
- Provide Project Managers with evidence for status reports and milestone decisions.

---

## Change/Enablement Leads

### Role Summary
Change/Enablement Leads prepare users and stakeholders for process or product changes and coordinate adoption activities.

### Responsibilities
- Assess stakeholder impact and change readiness
- Coordinate documentation, training, migration, and communication plans
- Track adoption and barriers to enablement
- Facilitate feedback after rollout

### Goals
- Improve adoption and time-to-value
- Reduce disruption caused by process or product changes
- Connect rollout activities to customer and business outcomes

### Typical Communication
- Change-impact assessments and enablement plans
- Training and migration schedules
- Adoption reports and stakeholder feedback

### Interactions with Existing Roles
- Collaborate with Product Managers on messaging and desired customer outcomes.
- Coordinate with Project Managers on rollout schedules, dependencies, and status.
- Provide Support and Customer/Support Representatives with documentation and readiness information.
- Align with Stakeholders on communications, training, and adoption expectations.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Use each persona only when needed for the project context; not every role must be assigned to every project.
