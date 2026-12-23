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

## Delivery / Engineering Managers

### Role Summary
Delivery / Engineering Managers support teams in delivering reliable solutions at a sustainable pace. They align engineering capacity, technical decisions, and team health with project commitments.

### Responsibilities
- Plan engineering capacity and resolve resource constraints
- Support technical decision-making and implementation standards
- Coach teams and address delivery or team-health risks
- Identify and escalate cross-team technical dependencies

### Goals
- Maintain predictable, sustainable delivery
- Improve engineering quality and team effectiveness
- Remove obstacles and manage technical risk

### Typical Communication
- Capacity and staffing discussions with the Project Manager
- Feasibility and trade-off reviews with the Product Manager
- Technical planning, staffing, and risk conversations with Developers

### Interactions with Existing Roles
- With the **Project Manager**, aligns plans, capacity, dependencies, and escalations.
- With the **Product Manager**, evaluates feasibility and recommends scope or sequencing trade-offs.
- With **Developers**, provides guidance, prioritizes technical work, and removes blockers.

---

## UX / Design Leads

### Role Summary
UX / Design Leads represent users in the design process and ensure the solution is usable, consistent, and aligned with customer needs.

### Responsibilities
- Lead user research and translate findings into design decisions
- Create interaction flows, prototypes, and visual guidance
- Validate designs with users and stakeholders
- Maintain accessibility and design-quality standards

### Goals
- Improve usability and accessibility
- Reduce rework through early user and technical validation
- Deliver a consistent experience across product surfaces

### Typical Communication
- User needs and design reviews with the Product Manager
- Feasibility discussions and design handoffs with Developers
- Acceptance and quality reviews with QA

### Interactions with Existing Roles
- With the **Product Manager**, clarifies problem statements, user outcomes, and success criteria.
- With **Developers**, agrees on feasible implementation details and resolves design trade-offs.
- With **QA**, defines usability and accessibility expectations for acceptance.

---

## Data Analysts / Data Leads

### Role Summary
Data Analysts / Data Leads turn product and operational data into evidence for planning, validation, and decisions.

### Responsibilities
- Define success metrics and measurement requirements
- Specify instrumentation, event, and data-quality needs
- Analyze experiments and product outcomes
- Report findings and recommend data-informed actions

### Goals
- Ensure decisions are based on reliable evidence
- Improve measurement coverage for project outcomes
- Detect unexpected trends or quality issues early

### Typical Communication
- Metric definitions and experiment plans with the Product Manager
- Instrumentation requirements with Developers
- Data and milestone reporting with the Project Manager

### Interactions with Existing Roles
- With the **Product Manager**, translates outcomes into measurable hypotheses and success indicators.
- With **Developers**, specifies event tracking and validates implementation and data quality.
- With the **Project Manager**, contributes evidence to milestone updates and risk discussions.

---

## QA Leads / Test Automation Owners

### Role Summary
QA Leads / Test Automation Owners define and maintain the quality strategy used to establish release confidence and customer acceptance.

### Responsibilities
- Own test strategy, quality gates, and test environments
- Develop and maintain automated test coverage
- Coordinate exploratory, integration, and acceptance testing
- Assess defects and communicate release readiness

### Goals
- Prevent defects and reduce release risk
- Improve feedback speed and test coverage
- Provide consistent quality evidence

### Typical Communication
- Testability and defect reviews with Developers
- Release-readiness updates with the Project Manager
- Acceptance criteria and customer-impact reviews with the Product Manager

### Interactions with Existing Roles
- With **Developers**, defines testability requirements and coordinates defect resolution.
- With the **Project Manager**, reports quality status and release risks.
- With the **Product Manager**, verifies that acceptance criteria cover customer and business needs.

---

## Security Leads / Security Champions

### Role Summary
Security Leads / Security Champions embed security thinking in planning and delivery, from threat identification through remediation and incident readiness.

### Responsibilities
- Define security requirements and review threats
- Assess vulnerabilities and coordinate remediation
- Support secure design and implementation practices
- Advise on release gates and incident readiness

### Goals
- Reduce security exposure and remediation time
- Build secure practices into delivery
- Maintain an effective response posture

### Typical Communication
- Security design and remediation reviews with Developers
- Security test planning with QA
- Risk, escalation, and release-gate updates with the Project Manager

### Interactions with Existing Roles
- With **Developers**, reviews threats and implementation, and guides remediation.
- With **QA**, aligns security tests and vulnerability validation.
- With the **Project Manager**, ensures security risks, decisions, and release exceptions are visible.

---

## Release Managers / Operations Leads

### Role Summary
Release Managers / Operations Leads coordinate the transition from validated builds to reliable production operations and a supported customer experience.

### Responsibilities
- Plan deployment and rollback procedures
- Coordinate release windows and operational readiness
- Configure or oversee release monitoring and verification
- Coordinate operational handoff and incident response

### Goals
- Deliver changes safely and predictably
- Minimize downtime and recovery time
- Ensure support and operations teams are ready

### Typical Communication
- Build and release validation with Developers and QA
- Release schedules and stakeholder updates with the Project Manager
- Go-live readiness and incident coordination with Support

### Interactions with Existing Roles
- With **Developers and QA**, confirms that release artifacts, tests, and rollback plans are ready.
- With the **Project Manager**, aligns timelines, communications, and escalation paths.
- With **Support / Customer Success**, prepares response content and operational ownership.

---

## Support / Customer Success Representatives

### Role Summary
Support / Customer Success Representatives connect project teams with customer needs, operational experience, and feedback after adoption.

### Responsibilities
- Collect and prioritize customer and support feedback
- Prepare help content and users for changes
- Reproduce and track reported issues
- Communicate rollout impact and adoption status

### Goals
- Improve customer readiness and satisfaction
- Surface usability and support problems early
- Accelerate feedback between customers and delivery teams

### Typical Communication
- Customer pain points and outcomes with the Product Manager
- Rollout timing and stakeholder updates with the Project Manager
- Issue reproduction and validation with Developers and QA

### Interactions with Existing Roles
- With the **Product Manager**, provides evidence for prioritization and success criteria.
- With the **Project Manager**, coordinates communications, readiness, and release timing.
- With **Developers and QA**, supplies reproduction details and validates fixes or released changes.

---

## Executive Sponsors

### Role Summary
Executive Sponsors provide strategic direction, organizational authority, and support for decisions that exceed the project team's scope.

### Responsibilities
- Confirm strategic fit and business priorities
- Resolve high-impact scope, funding, or dependency decisions
- Remove organizational barriers and sponsor stakeholder alignment
- Hold delivery accountable for agreed outcomes

### Goals
- Ensure the project delivers meaningful business value
- Align cross-organizational priorities and resources
- Resolve escalations that affect strategic commitments

### Typical Communication
- Strategic alignment and outcome reviews with the Product Manager
- Milestone, risk, and escalation updates with the Project Manager
- Sponsor briefings and decision forums with stakeholders

### Interactions with Existing Roles
- With the **Product Manager**, reinforces desired outcomes and investment priorities.
- With the **Project Manager**, resolves major scope, risk, resource, or timeline escalations.
- With **Stakeholders and delivery leaders**, provides authority, context, and cross-team alignment.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

