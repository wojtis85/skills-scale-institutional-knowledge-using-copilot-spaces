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

## Program Managers

### Role Summary
Program Managers coordinate multiple related projects and align shared resources, milestones, dependencies, and portfolio-level risks.

### Responsibilities
- Maintain visibility across the connected projects and their schedules
- Resolve cross-project dependencies and resource constraints
- Align sequencing and trade-offs across project teams
- Escalate portfolio-level risks and decisions to sponsors and stakeholders

### Goals
- Deliver coordinated outcomes across related initiatives
- Reduce cross-project delays and duplicated work
- Improve transparency of shared risks and decisions

### Decision Boundaries
- Manages cross-project sequencing and shared delivery commitments within approved portfolio priorities
- Coordinates escalation and recommendations; does not override Product Manager scope decisions or sponsor priorities

### Typical Interactions
- Work with Project Managers on delivery plans, dependencies, and escalations
- Align with Product Managers on priorities, sequencing, and product trade-offs
- Provide portfolio status and decision requests to sponsors and stakeholders

---

## Scrum Masters / Agile Delivery Leads

### Role Summary
Scrum Masters or Agile Delivery Leads facilitate an agreed delivery rhythm, improve team process health, and help the team remove impediments.

### Responsibilities
- Facilitate sprint planning, reviews, retrospectives, and daily coordination
- Protect the team from avoidable distractions and process waste
- Track and help remove delivery impediments
- Coach the team on continuous improvement

### Goals
- Improve predictable and sustainable delivery
- Strengthen team collaboration and psychological safety
- Shorten feedback loops and reduce recurring blockers

### Decision Boundaries
- Facilitates team process and impediment resolution within the team's agreed working agreements
- Recommends process changes but does not independently reprioritize backlog or redefine product scope

### Typical Interactions
- Coordinate with Developers and QA on sprint flow and delivery readiness
- Share delivery risks and dependencies with Project Managers
- Help Product Managers prepare backlog items and understand change impact

---

## QA Leads / Test Managers

### Role Summary
QA Leads or Test Managers own the test strategy and quality gates for a project. They provide confidence that implemented solutions meet acceptance criteria and quality expectations.

### Responsibilities
- Define test scope, approaches, environments, and tooling needs
- Establish and monitor quality gates
- Coordinate functional, integration, regression, and exploratory testing
- Track quality trends and release risks

### Goals
- Prevent defects and catch high-impact issues early
- Make release readiness and residual risk explicit
- Maintain an effective and maintainable test approach

### Decision Boundaries
- Defines test approach and recommends quality gates within the project Definition of Done
- Raises release quality risks; final release approval remains with the accountable delivery and release roles

### Typical Interactions
- Collaborate with Developers on testability, automation, and defect resolution
- Confirm acceptance criteria and quality risks with Product Managers
- Report quality status and dependencies to Project Managers
- Coordinate release readiness with Release Managers

---

## Release Managers / Release Coordinators

### Role Summary
Release Managers or Release Coordinators plan and coordinate the activities required to deliver a validated change to users safely.

### Responsibilities
- Schedule release windows and coordinate approvals
- Confirm deployment, rollback, and communication readiness
- Coordinate release candidates, smoke tests, and post-release verification
- Track release dependencies and outstanding risks

### Goals
- Reduce deployment risk and recovery time
- Make releases repeatable and observable
- Ensure a clear operational and stakeholder handoff

### Decision Boundaries
- Owns release coordination and rollout/rollback execution according to approved release criteria
- Does not change product scope or bypass required approvals for a deployment

### Typical Interactions
- Coordinate release candidates and smoke tests with Developers and QA
- Align schedules, risks, and stakeholder communications with Project Managers
- Confirm support coverage and customer messaging with Support and Operations

---

## UX Designers / User Researchers

### Role Summary
UX Designers and User Researchers represent customer needs through research, interaction design, usability validation, and accessibility considerations.

### Responsibilities
- Explore customer problems and validate assumptions
- Define interaction flows, prototypes, and design specifications
- Incorporate accessibility and usability requirements
- Validate designs and implemented experiences with users

### Goals
- Improve usefulness, usability, and accessibility
- Reduce the risk of building the wrong experience
- Create consistent, evidence-informed customer experiences

### Decision Boundaries
- Owns the UX process and recommends customer-facing designs within the approved product strategy
- Validates and explains trade-offs; final product scope and priority remain with the Product Manager

### Typical Interactions
- Partner with Product Managers on problem definition, prioritization, and validation
- Work with Developers to clarify behavior and feasible implementation
- Coordinate with QA on usability, accessibility, and acceptance checks

---

## Data / Analytics Leads

### Role Summary
Data or Analytics Leads define how project outcomes will be measured and ensure that teams collect trustworthy evidence for decisions.

### Responsibilities
- Define success metrics and reporting requirements
- Specify instrumentation and data-quality needs
- Analyze outcomes and explain evidence and limitations
- Identify opportunities and risks revealed by data

### Goals
- Enable measurable, data-informed decisions
- Ensure success metrics are observable after launch
- Improve the accuracy and usefulness of project reporting

### Decision Boundaries
- Defines metric and measurement methods and interprets available evidence
- Reports findings and recommendations; does not independently change approved success criteria or product priority

### Typical Interactions
- Align success measures and reporting needs with Product Managers
- Coordinate event definitions and telemetry implementation with Developers
- Provide evidence, forecasts, and measurement updates to Project Managers

---

## Security Leads / Security Engineers

### Role Summary
Security Leads or Security Engineers advise on threat modeling, security requirements, control implementation, remediation, and incident readiness.

### Responsibilities
- Identify security risks and recommend proportionate mitigations
- Review security-sensitive designs and changes
- Define security testing and verification needs
- Support incident triage, remediation, and lessons learned

### Goals
- Reduce exposure and security-impact risk
- Integrate security decisions throughout delivery
- Improve readiness for security incidents and release gates

### Decision Boundaries
- Defines security guidance and recommends controls, remediation, and release risk treatment
- Escalates unresolved material risk to accountable delivery leaders; does not accept risk on behalf of product or business owners

### Typical Interactions
- Work with Developers on secure design, implementation, and remediation
- Coordinate security testing and acceptance evidence with QA
- Report security risks and release blockers to Project Managers

---

## Support / Operations Representatives

### Role Summary
Support or Operations Representatives represent operational readiness, supportability, incident coverage, and customer feedback.

### Responsibilities
- Review launch readiness, runbooks, escalation paths, and support capacity
- Coordinate service monitoring, incident response, and operational handoffs
- Collect and summarize recurring customer issues and feedback
- Communicate known issues and resolution status

### Goals
- Improve operational readiness and customer support
- Reduce incident recovery time and repeated support work
- Surface operational and customer feedback for prioritization

### Decision Boundaries
- Controls support and operational readiness actions within approved incident and escalation procedures
- Recommends prioritization and resolution; does not independently change product scope or release approvals

### Typical Interactions
- Share recurring issues and customer needs with Product Managers
- Coordinate fixes, diagnostics, and runbooks with Developers
- Align launch plans and stakeholder communications with Project Managers
- Work with Release Managers on announcements and post-release support

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Teams can adopt, combine, or omit these personas according to project size and complexity. A persona label does not imply that a separate full-time role is required; the responsibilities may be shared or assigned to an existing team member.

