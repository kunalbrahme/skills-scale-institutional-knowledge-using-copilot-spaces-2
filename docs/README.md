# OctoAcme Project Management Docs

## Overview

Welcome to the OctoAcme Project Management Documentation Hub. This folder contains comprehensive guides and processes that define how OctoAcme plans, executes, and continuously improves cross-functional projects.

---

## Project Management Process Summary

OctoAcme operates within a **structured yet iterative lifecycle** that progresses through five core phases: **initiation, planning, execution, release, and retrospective**. The organization is guided by five foundational principles that shape how cross-functional teams approach product feature delivery:

- **Customer-first**: Prioritize customer value and usability in all decisions
- **Iterative delivery**: Deliver small, testable increments to gather feedback early
- **Clear ownership**: Each project has named Project Manager (PM) and Product Manager (PdM) for accountability
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and create a learning culture

### Core Roles & Responsibilities

**Project Managers (PM)** coordinate delivery activities, manage schedules, risks, and communications to ensure projects stay on track. **Product Managers (PdM)** define customer value, prioritize the backlog, validate solutions through research and metrics, and own success measurement. **Developers** implement features collaboratively, maintain test coverage and documentation, and help identify technical risks. **QA/Testing** teams validate quality and acceptance criteria, and **Stakeholders** provide inputs and approvals throughout the lifecycle.

### Communication Cadence

OctoAcme maintains a regular rhythm to keep teams aligned:
- **Weekly syncs** between PM + PdM for strategic alignment
- **Twice-weekly standups** for delivery teams (or as agreed) to surface blockers
- **Monthly stakeholder updates** for high-level progress and milestones
- **Ad-hoc escalations** as needed for urgent issues

### Execution & Quality Framework

Day-to-day execution follows a disciplined rhythm: **daily standups** (15 min, focused on progress and blockers), **weekly delivery syncs** to show progress and flag risks, and **sprint-end demos/reviews**. Work is tracked using project boards with columns: Backlog, Ready, In Progress, In Review, QA, Done. 

Quality is embedded throughout:
- Small pull requests (≤400 lines when possible)
- Unit tests, integration tests, and end-to-end smoke tests for critical flows
- Security scanning in CI and manual QA when needed
- Require at least one approval before merging

### Risk Management & Continuous Improvement

OctoAcme maintains a **Risk Register** that tracks ID, description, impact, likelihood, owner, mitigation plan, and status—updated weekly during syncs. The organization also embeds continuous improvement through **retrospectives** after each sprint, release, or milestone, where teams reflect on what went well, identify improvements, and create 2–3 prioritized action items to avoid overload.

---

## Documentation

### Quick Links to Process Docs

| Document | Purpose |
|----------|---------|
| [Project Management Overview](octoacme-project-management-overview.md) | High-level introduction to OctoAcme's approach, principles, and core roles |
| [Roles and Personas](octoacme-roles-and-personas.md) | Detailed definitions of Developers, Product Managers, and Project Managers |
| [Project Planning](octoacme-project-planning.md) | Turn approved initiatives into actionable plans, backlogs, and milestones |
| [Execution and Tracking](octoacme-execution-and-tracking.md) | Manage day-to-day execution, team rhythm, workflows, and reporting |
| [Risks and Communication](octoacme-risks-and-communication.md) | Identify, manage, and communicate risks and dependencies to stakeholders |
| [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Capture learnings and convert them into actionable improvements |

---

## Using These Docs

- **New team members**: Start with [Project Management Overview](octoacme-project-management-overview.md) for context, then review [Roles and Personas](octoacme-roles-and-personas.md) to understand your role.
- **Project leads**: Reference [Project Planning](octoacme-project-planning.md) and [Execution and Tracking](octoacme-execution-and-tracking.md) for day-to-day guidance.
- **Stakeholders**: Check [Risks and Communication](octoacme-risks-and-communication.md) for how projects stay aligned and risks are escalated.
- **Retrospectives**: Use [Retrospective and Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) to structure learning sessions.

Keep process documentation updated in your project repository, and add process-specific docs into `.copilot/` if you want Copilot Spaces to use them as context for AI-assisted guidance.

---

## Key Artifacts

Every OctoAcme project maintains:
- **Project Charter / One-pager**: Problem statement, stakeholders, high-level timeline
- **Roadmap and Release Plan**: Feature prioritization and milestone map
- **Sprint/Iteration Backlog**: Prioritized work items with acceptance criteria
- **Acceptance Criteria & Definition of Done**: Quality standards for deliverables
- **Risk Register**: Tracked risks with mitigation plans
- **Retrospective notes and action items**: Learnings and continuous improvements

---

For questions or to suggest improvements to these processes, reach out to your Project Manager or Product Manager.