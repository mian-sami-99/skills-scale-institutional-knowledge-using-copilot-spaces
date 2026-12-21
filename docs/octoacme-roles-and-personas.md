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

## UX Researchers and Designers

### Role Summary
UX Researchers and Designers discover user needs and turn them into accessible, usable experiences. They clarify problems, test assumptions, and define interaction and visual solutions.

### Responsibilities
- Conduct user research, journey mapping, and usability testing
- Translate findings into personas, flows, prototypes, and design specifications
- Maintain accessibility and interaction design standards
- Validate designs with users and relevant stakeholders
- Collaborate on technical feasibility and implementation details

### Goals
- Improve task success and user satisfaction
- Reduce usability risks before and during implementation
- Maintain consistent, accessible experiences

### Typical Communication
- Research plans and usability findings
- Design reviews and annotated prototypes
- Handoff documentation and implementation feedback

### Interactions with Existing Roles
- With **Product Managers**, UX researchers validate problem statements, success metrics, and prioritization assumptions.
- With **Developers**, designers clarify requirements, review implemented behavior, and resolve feasible design tradeoffs.
- With **Project Managers**, they identify research and design dependencies and schedule required reviews or user sessions.

---

## Quality Assurance and Test Engineers

### Role Summary
Quality Assurance and Test Engineers define and execute quality strategies across the delivery lifecycle. They help teams build testable solutions and verify that delivered work meets acceptance criteria.

### Responsibilities
- Plan automated and exploratory test coverage
- Validate acceptance criteria and regression risks
- Triage defects and track quality risks to resolution
- Support test environments and release-readiness checks
- Improve testing practices and quality metrics

### Goals
- Prevent defects from reaching customers
- Provide fast, reliable feedback on quality
- Make release readiness and residual risks visible

### Typical Communication
- Test plans and defect reports
- Quality reviews and test status updates
- Release-readiness sign-offs or risk notes

### Interactions with Existing Roles
- With **Developers**, QA engineers improve testability, reproduce defects, and verify fixes.
- With **Product Managers**, they clarify acceptance criteria and prioritize quality risks against customer impact.
- With **Project Managers**, they communicate testing dependencies, milestones, and unresolved release risks.

---

## DevOps, Platform, and Site Reliability Engineers

### Role Summary
DevOps, Platform, and Site Reliability Engineers provide reliable environments, delivery automation, and operational capabilities. They help teams deploy and operate services safely and consistently.

### Responsibilities
- Build and maintain CI/CD pipelines and environments
- Manage infrastructure, capacity, and service dependencies
- Implement observability, alerting, and incident workflows
- Define operational readiness requirements
- Improve recovery, reliability, and deployment practices

### Goals
- Increase delivery reliability and deployment speed
- Reduce operational risk and time to recovery
- Provide consistent, observable platforms

### Typical Communication
- Operational readiness reviews
- Deployment plans and runbooks
- Service metrics, incident reports, and improvement actions

### Interactions with Existing Roles
- With **Developers**, platform engineers establish delivery workflows and help diagnose build or runtime issues.
- With **Product Managers**, they explain operational constraints and service-level tradeoffs.
- With **Project Managers**, they identify environment, deployment, and operational-readiness dependencies and risks.

---

## Security and Compliance Leads

### Role Summary
Security and Compliance Leads embed risk management and policy requirements into project delivery. They help teams identify threats, meet controls, and document risk decisions.

### Responsibilities
- Facilitate threat modeling and security reviews
- Interpret policies and compliance requirements
- Coordinate vulnerability assessment and remediation
- Maintain control evidence and release-risk records
- Define escalation and exception paths

### Goals
- Reduce security and compliance exposure
- Make risk decisions traceable
- Integrate required controls without delaying delivery unnecessarily

### Typical Communication
- Threat models and security reviews
- Compliance checklists and control evidence
- Risk assessments and remediation tracking

### Interactions with Existing Roles
- With **Developers**, security leads provide secure implementation guidance and track remediation.
- With **Product Managers**, they clarify risk and compliance tradeoffs for proposed features.
- With **Project Managers**, they identify compliance gates, evidence needs, schedules, and escalation paths.

---

## Data Analysts and Data Engineers

### Role Summary
Data Analysts and Data Engineers enable evidence-based decisions through trustworthy measurement and reporting. They ensure that project outcomes can be measured and understood.

### Responsibilities
- Define success metrics and instrumentation requirements
- Build and validate data pipelines and reports
- Investigate data quality and metric interpretation issues
- Support experiments and outcome analysis
- Document data definitions and access needs

### Goals
- Provide accurate, timely, and explainable insights
- Improve measurement of customer and business outcomes
- Reduce data and reporting gaps

### Typical Communication
- Measurement plans and metric definitions
- Data quality reports and analysis updates
- Experiment results and dashboard reviews

### Interactions with Existing Roles
- With **Product Managers**, data roles define outcomes, experiments, and evidence for prioritization decisions.
- With **Developers**, they agree on event contracts, instrumentation, and data validation.
- With **Project Managers**, they surface reporting dependencies and timelines for milestone decisions.

---

## Scrum Masters and Delivery Facilitators

### Role Summary
Scrum Masters and Delivery Facilitators improve team flow and follow-through across delivery practices. They facilitate collaboration and address process impediments without directing technical decisions.

### Responsibilities
- Facilitate ceremonies and collaborative planning
- Identify and remove team-level impediments
- Coach healthy working agreements and feedback practices
- Track flow and delivery-health metrics
- Follow through on retrospective actions

### Goals
- Improve team focus and delivery predictability
- Surface and resolve impediments quickly
- Build a sustainable continuous-improvement habit

### Typical Communication
- Ceremony facilitation and working agreements
- Impediment logs and flow metrics
- Retrospective actions and follow-up updates

### Interactions with Existing Roles
- With **Project Managers**, delivery facilitators coordinate delivery risks and cross-team dependencies.
- With **Product Managers**, they promote backlog readiness and help distinguish process constraints from prioritization needs.
- With **Developers**, they support team effectiveness and capacity conversations while leaving technical decisions to the team.

---

## Business Analysts and Operations Stakeholders

### Role Summary
Business Analysts and Operations Stakeholders connect business processes and operational needs to proposed changes. They ensure solutions are understandable, adoptable, and workable in practice.

### Responsibilities
- Analyze requirements and map current and future processes
- Assess operational impact and readiness
- Coordinate business stakeholders and approvals
- Clarify acceptance criteria and edge cases
- Support adoption and transition planning

### Goals
- Align delivered work with real operational needs
- Minimize process disruption and adoption gaps
- Make business requirements and decisions explicit

### Typical Communication
- Requirements and process documentation
- Operational impact assessments
- Readiness checklists and stakeholder reviews

### Interactions with Existing Roles
- With **Product Managers**, business analysts clarify requirements and operational tradeoffs for prioritization.
- With **Developers**, they explain process requirements, edge cases, and feasibility constraints.
- With **Project Managers**, they identify approvals, operational dependencies, rollout tasks, and adoption risks.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

