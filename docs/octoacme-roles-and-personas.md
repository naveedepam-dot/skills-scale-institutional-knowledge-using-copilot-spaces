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
Release Managers coordinate release readiness, deployment activities, rollback planning, and post-release verification.

### Responsibilities
- Plan deployment windows and release sequencing
- Confirm that acceptance criteria, CI, security checks, and rollback plans are ready
- Coordinate deployment and post-release verification
- Communicate release status and known issues to stakeholders and support teams

### Goals
- Deliver releases safely and predictably
- Minimize deployment risk and customer disruption
- Ensure operational and stakeholder readiness

### Typical Communication
- Release readiness reviews with Engineering and QA
- Go/no-go discussions with Product and Security leads
- Release announcements and rollback updates

### Interactions with Existing Roles
- Works with **Project Managers** on timelines and risk tracking.
- Partners with **Product Managers** on scope and release decisions.
- Coordinates with **Developers** on release candidates and rollback steps.
- Uses **QA/Testing** evidence to confirm readiness.
- Shares plans and outcomes with **Stakeholders**, support teams, and operations teams.

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent customer needs in the product experience and ensure solutions are usable, accessible, and consistent.

### Responsibilities
- Conduct or synthesize user research
- Define interaction patterns, prototypes, and accessibility requirements
- Validate designs with users and stakeholders
- Collaborate on design acceptance criteria

### Goals
- Improve usability and accessibility
- Reduce rework caused by unclear or untested experience decisions
- Maintain a consistent, evidence-based customer experience

### Typical Communication
- Design reviews and usability sessions
- Design specifications and acceptance criteria
- Feedback on prototypes and implementation

### Interactions with Existing Roles
- Partners with **Product Managers** to translate customer needs into prioritized solutions.
- Collaborates with **Developers** on feasibility and implementation details.
- Works with **QA/Testing** to define visual, usability, and accessibility checks.
- Aligns with **Project Managers** on design dependencies and reviews.
- Incorporates feedback from **Stakeholders** and customers.

---

## Security Leads

### Role Summary
Security Leads establish security requirements, identify and prioritize security risks, and guide secure delivery practices.

### Responsibilities
- Define threat, compliance, and secure-development requirements
- Review significant design and implementation changes
- Coordinate remediation of security findings
- Advise on risk acceptance and mitigations

### Goals
- Reduce security exposure
- Make security requirements clear and measurable
- Accelerate safe remediation of identified risks

### Typical Communication
- Threat modeling and security reviews
- Security findings and remediation plans
- Go/no-go and exception discussions

### Interactions with Existing Roles
- Advises **Developers** on secure design and implementation.
- Works with **QA/Testing** on security test coverage and validation.
- Partners with **Project Managers** to track and escalate security risks.
- Provides risk input to **Release Managers** before deployment.
- Aligns recommendations with **Product Managers** and **Stakeholders**.

---

## Data and Analytics Leads

### Role Summary
Data and Analytics Leads define success measurement, instrumentation quality, and evidence for product decisions.

### Responsibilities
- Define metrics, baselines, and evaluation plans
- Specify telemetry and data-quality requirements
- Analyze outcomes and validate hypotheses
- Communicate findings and limitations clearly

### Goals
- Establish reliable, decision-useful measures
- Improve data-informed prioritization and learning
- Detect unexpected customer or system outcomes

### Typical Communication
- Metrics reviews and experiment planning
- Instrumentation requirements and dashboards
- Analysis summaries and recommendations

### Interactions with Existing Roles
- Partners with **Product Managers** to set success metrics and interpret outcomes.
- Works with **Developers** on instrumentation and data availability.
- Coordinates with **QA/Testing** on data-quality and validation checks.
- Provides reporting and trends to **Project Managers** and **Stakeholders**.
- Supplies evidence to **Release Managers** for staged rollout decisions.

---

## SRE/Operations Leads

### Role Summary
SRE/Operations Leads define and uphold reliability, observability, incident response, and operational readiness requirements.

### Responsibilities
- Define service-level objectives and operational requirements
- Plan observability, on-call readiness, and incident response
- Review capacity and failure modes
- Coordinate mitigations and recovery practices

### Goals
- Improve availability and recovery time
- Make operational risks visible before release
- Reduce repeated production incidents

### Typical Communication
- Reliability and readiness reviews
- Operational dashboards and incident updates
- Capacity, rollback, and recovery planning

### Interactions with Existing Roles
- Partners with **Developers** on operability, telemetry, and failure handling.
- Works with **QA/Testing** on resilience and recovery testing.
- Coordinates with **Release Managers** on deployment readiness and rollback.
- Raises operational risks to **Project Managers** and **Stakeholders**.
- Aligns service goals and customer impact with **Product Managers**.

---

## Support and Customer Success Leads

### Role Summary
Support and Customer Success Leads represent customer impact and ensure teams are prepared to support launches and resolve issues.

### Responsibilities
- Aggregate customer feedback and support trends
- Prepare support documentation and team enablement
- Communicate known issues and mitigations
- Provide customer context for prioritization and incident response

### Goals
- Reduce customer friction and resolution time
- Improve readiness for launches and known issues
- Ensure customer needs inform delivery priorities

### Typical Communication
- Support readiness reviews
- Customer feedback summaries
- Known-issue updates and launch communications

### Interactions with Existing Roles
- Shares customer evidence with **Product Managers** and **Stakeholders**.
- Provides defect context to **Developers** and **QA/Testing**.
- Coordinates launch messaging and known issues with **Release Managers**.
- Raises support and customer risks to **Project Managers**.
- Collaborates with **UX/Design Leads** on customer experience improvements.

---

## Technical Leads

### Role Summary
Technical Leads guide architecture and implementation decisions while helping the team manage technical risk and dependencies.

### Responsibilities
- Establish and communicate technical direction
- Review significant designs and cross-team dependencies
- Identify technical debt and delivery constraints
- Support Developers with design tradeoffs and estimates

### Goals
- Maintain a maintainable and scalable implementation
- Resolve technical ambiguity early
- Align technical decisions with product and delivery goals

### Typical Communication
- Architecture and design reviews
- Technical risk and dependency discussions
- Planning estimates and implementation guidance

### Interactions with Existing Roles
- Partners with **Developers** on implementation quality and reusable solutions.
- Works with **Product Managers** to clarify technical feasibility and tradeoffs.
- Provides dependency and risk input to **Project Managers**.
- Collaborates with **QA/Testing** on testability and automation.
- Coordinates operational and security requirements with SRE and Security leads.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

