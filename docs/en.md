Segue a tradução integral para inglês, preservando a estrutura, a terminologia técnica, os identificadores dos documentos e o caráter normativo do manual.

# Documentation and Governance Methodology for AI-Assisted Software Development

**Version:** 1.0\
**Status:** Approved\
**Purpose:** Standardize the documentation, execution, traceability, and continuity of software projects developed with the assistance of Artificial Intelligence agents.

---

# 1. Methodology Objectives and Principles

This methodology establishes a documentation standard to guide the entire software development lifecycle, from product conception through implementation, validation, maintenance, and evolution.

Documentation must function as an external, persistent, and shared project memory, enabling different AI agents and human developers to understand the context, retrieve previous decisions, and continue development without depending on the conversation history of previous sessions.

This standard was designed to address four fundamental challenges:

### 1.1. Context Persistence

Documentation must preserve the knowledge accumulated throughout development.

A new work session must be able to retrieve the essential project information, including its purpose, business rules, architecture, requirements, technical decisions, and current implementation status.

### 1.2. Traceability

There must be an identifiable relationship between:

- Business rules.
- Functional and non-functional requirements.
- Architectural decisions.
- Implementation phases and tasks.
- Acceptance criteria.
- Tests and validation results.

This relationship makes it possible to identify which parts of the system satisfy a given requirement and which features still need to be implemented or validated.

### 1.3. Recoverability

Development must not depend on the continuity of a specific session, the availability of credits from a particular provider, or the continued use of a specific AI agent.

In the event of an interruption, exhausted credits, model switching, session termination, or agent replacement, the documentation must enable accurate recovery of the development state.

### 1.4. Knowledge Transfer

Documentation must allow human developers and AI agents who have never participated in the project to understand its structure, purpose, functionality, and previous decisions.

Relevant knowledge must remain in the repository, rather than existing exclusively in the memory of those who developed the software.

---

# 2. Project Documentation Structure

The standard documentation structure consists of seven primary documents:

| Document                   | Responsibility                                                         |
| -------------------------- | ---------------------------------------------------------------------- |
| `PRODUCT_SPEC.md`          | Complete product specification, domain definition, and business rules. |
| `REQUIREMENTS.md`          | Functional and non-functional requirements and acceptance criteria.    |
| `ARCHITECTURE.md`          | Architecture, technologies, folder structure, and technical decisions. |
| `IMPLEMENTATION_PLAN.md`   | Planning, phases, dependencies, and implementation tasks.              |
| `IMPLEMENTATION_STATUS.md` | Current status, pending work, and resumption point.                    |
| `DEVELOPMENT_LOG.md`       | Chronological history of relevant changes and decisions.               |
| `AGENTS.md`                | Operational instructions and behavioral guidelines for AI agents.      |

Each document has a distinct responsibility. This separation prevents excessive redundancy, information conflicts, and the concentration of all project knowledge in large, difficult-to-maintain files.

## 2.1. PRODUCT_SPEC.md — Product Specification

**Central question: What are we building, for whom, why, and how does the business work?**

This document represents the conceptual and functional specification of the product.

It must provide a comprehensive understanding of the business domain, independently of the technologies used to implement the software.

Its content must cover:

- Product overview and purpose.
- The problem the software aims to solve.
- Objectives and expected outcomes.
- Target audience and user profiles.
- Actors involved and their responsibilities.
- Description of all modules and features.
- Operational workflows and user journeys.
- Domain entities and their conceptual relationships.
- Complete business rules.
- Constraints and special conditions.
- Exceptions and expected behaviors.
- Domain vocabulary and terminology.

### Application Example

In an educational platform, this document must describe the concepts of courses, modules, lessons, enrollments, progress, and assessments.

It must also specify:

- How students access courses.
- Which conditions allow access to a lesson.
- How module completion works.
- How progress is calculated.
- Which conditions allow a course to be completed.
- What restrictions apply to each user profile.

Business rules must be explicitly documented, preventing AI agents from having to infer behaviors from component names, database structures, or previous conversations.

This document describes the expected product behavior, not its technical implementation.

## 2.2. REQUIREMENTS.md — System Requirements

**Central question: What must the system satisfy?**

This document transforms the product specification into identifiable, objective, and verifiable requirements.

It must cover:

- Functional Requirements (FR).
- Non-Functional Requirements (NFR).
- Security requirements.
- Performance requirements.
- Accessibility and responsiveness.
- Browser and device compatibility.
- Acceptance criteria.
- Technical and operational constraints.
- Quality and reliability requirements.

Each requirement must have a unique identifier and a sufficiently precise description to guide its implementation and validation.

### Example

| ID      | Requirement       | Acceptance Criteria                             |
| ------- | ----------------- | ----------------------------------------------- |
| FR-001  | User registration | Users can create a valid account.               |
| FR-002  | Authentication    | Users can sign in and sign out of the platform. |
| FR-003  | Lesson access     | Enrolled students can access available lessons. |
| NFR-001 | Security          | Users cannot access other users' private data.  |

Requirements must be linked to their corresponding business rules and the tasks responsible for their implementation.

A requirement may only be considered fulfilled once its acceptance criteria have been verified.

## 2.3. ARCHITECTURE.md — Architecture and Technical Decisions

**Central question: How will the system be built?**

This document records the current technical architecture and the engineering decisions that guide implementation.

It must cover:

- Technology stack and versions.
- Rationale behind technology choices.
- Overall application architecture.
- Folder organization and structure.
- Responsibilities of each module.
- Layers and separation of concerns.
- Communication between frontend, backend, and external services.
- Technical data modeling.
- Integrations and APIs.
- Authentication and authorization strategies.
- Security strategies.
- Testing strategies.
- Deployment, infrastructure, and environments.
- Relevant architectural decisions.

### Application Example

In a project using Supabase, this document must specify:

- PostgreSQL usage.
- Authentication strategy using Supabase Auth.
- Storage usage.
- Row Level Security (RLS) policies.
- Table organization and relationships.
- Communication strategy between the frontend and Supabase.
- Responsibilities of each application layer.

Relevant technical decisions must include their rationale, considered alternatives, and the consequences of each choice.

The documented folder structure must match the actual repository structure.

Whenever architectural or structural changes occur, this document must be updated.

## 2.4. IMPLEMENTATION_PLAN.md — Implementation Plan

**Central question: What needs to be built, in what order, and through which tasks?**

This document establishes the executive and technical development plan.

It must not be a generic list of activities. It must break down the project into coherent units of work, respecting:

1. Business logic and dependencies.
2. The defined architecture.
3. The required implementation order.
4. Technical dependencies between features.
5. AI agents' execution and context-handling capabilities.
6. The ability to validate and deliver each unit of work independently.

The breakdown must follow this hierarchy:

**Phase → Stage → Task**

### Phase

Represents a high-level project division, with a defined objective and expected outcome.

Example: Project Foundation.

### Stage

Represents a logical development unit within a phase.

Example: Initial Configuration and Structure.

### Task

Represents an executable unit of work with a clearly defined scope and objective completion criteria.

Example: Configure Authentication.

### Mandatory Task Specification

Each task must include:

- Unique identifier: `TASK-001`.
- Title.
- Objective.
- Scope description.
- Related requirements.
- Related business rules.
- Dependencies.
- Files and modules involved, when known.
- Technical guidelines.
- Implementation constraints.
- Acceptance criteria.
- Required tests.
- Expected outcome.

### Task Sizing

Tasks must be sized to allow an AI agent to execute, understand, validate, and document the work without requiring the entire project context to be reconstructed.

Task decomposition must consider:

- Technical complexity.
- Number of files involved.
- Dependencies between components.
- Business rule complexity.
- Risk of inconsistency.
- Independent validation capabilities.
- Context and execution limits of available agents.

The objective is not to fragment development excessively, but to establish sufficiently independent and verifiable units of work.

The plan must be updated whenever new needs, dependencies, or scope changes are identified.

## 2.5. IMPLEMENTATION_STATUS.md — Implementation Status

**Central question: What is the actual project status, and where should development resume?**

This document is the primary mechanism for recovering operational context.

It must allow an agent that has never participated in the development process to quickly identify the current project state and the next required action.

It must cover:

- Overall project status.
- Current phase and stage.
- Last completed task.
- Task currently in progress.
- Pending tasks.
- Implemented features.
- Partially implemented features.
- Created or modified files.
- Executed tests and their respective results.
- Known issues.
- Blockers and dependencies.
- Recommended next action.
- Exact resumption point.

### Reference Structure

```
# IMPLEMENTATION_STATUS.md

## Overall Status

In development.

## Progress

- Current Phase: 02 - Authentication
- Current Stage: 02.03 - Registration
- Last Completed Task: TASK-014
- Current Task: TASK-015

## TASK-015 — Registration Implementation

Status: IN PROGRESS

### Implemented
- Registration form created.
- Field validation implemented.
- Initial Supabase Auth integration completed.

### Pending
- API error handling.
- Success feedback.
- Integration tests.

### Files Involved
- src/features/auth/RegisterForm.tsx
- src/services/auth.ts

### Validation
- Build: passed.
- Automated tests: pending.

## HANDOFF — Resumption Point

Next Action:
Implement error handling for responses returned
by Supabase Auth in the registration flow.

Before continuing:
1. Inspect the affected files.
2. Review the code already implemented.
3. Check the requirements and acceptance criteria.
4. Do not recreate existing functionality.

## Blockers
None.
```

### Accuracy Requirement

This document must not rely exclusively on progress percentages.

Statements such as "authentication 60% complete" are insufficient to ensure development continuity.

The agent must know:

- What has actually been implemented.
- What has not yet been implemented.
- Which files have been affected.
- Which validations have been performed.
- Which issues remain.
- What the next concrete action is.

### HANDOFF Section

The `HANDOFF` section must be maintained as the primary reference for resuming work.

It must describe the exact point at which execution was interrupted, including partially completed tasks and any potential continuity risks.

This mechanism must enable the replacement of agents, models, and providers without losing operational context.

## 2.6. DEVELOPMENT_LOG.md — Development History

**Central question: What happened during the project's evolution, and why were certain changes made?**

This document functions as a chronological technical journal.

Its purpose is to record relevant development events, preserving the history of changes, identified issues, decisions, and their rationale.

It must not replace the documents that describe the current project state.

The distinction between these documents is:

- `ARCHITECTURE.md`: records the current architecture.
- `IMPLEMENTATION_STATUS.md`: records the current implementation state.
- `DEVELOPMENT_LOG.md`: records the events that led the project to its current state.

### When to Create an Entry

Relevant events must be recorded, including:

- Implementation of significant features.
- Architectural changes.
- Changes to technologies or relevant dependencies.
- Significant refactoring.
- Resolution of important issues.
- Changes to business rules.
- Technical decisions with long-term impact.
- Identified problems and limitations.
- Changes in implementation strategy.

It is not necessary to record every modified line of code or every trivial operation.

### Reference Structure

```
# DEVELOPMENT_LOG.md

## 2026-12-24 — Authentication Implementation

### Context
Start of the registration flow implementation.

### Changes
- Created RegisterForm.tsx.
- Created authentication service.
- Configured Supabase Auth integration.

### Decisions
Authentication will be centralized in auth.ts,
avoiding direct Supabase calls across multiple components.

### Identified Issues
Error handling does not yet cover
all possible API responses.

### Outcome
Partial implementation.
Build executed successfully.

### Affected Documents
- ARCHITECTURE.md
- IMPLEMENTATION_STATUS.md
```

The history must make it possible to understand not only what was changed, but also the motivation and consequences of those changes.

Important architectural decisions must be reflected in the current architecture document. The history preserves their evolution.

## 2.7. AGENTS.md — Operational Guidelines for AI Agents

**Central question: How should agents operate within this project?**

This document establishes the behavioral, execution, and governance rules applicable to AI agents working within the repository.

It functions as a persistent operational contract.

It must cover:

- Mandatory documents to be read.
- Context retrieval order.
- Coding standards.
- Naming conventions.
- Architectural constraints.
- Installation, execution, testing, and build commands.
- Policies for changes outside the defined scope.
- Guidelines for handling missing information.
- Documentation update rules.
- Validation procedures.
- Session completion and handoff procedures.

### Reference Structure

```
# AGENTS.md

## 1. Mandatory Context

Before starting any activity, consult:

1. PRODUCT_SPEC.md
2. REQUIREMENTS.md
3. ARCHITECTURE.md
4. IMPLEMENTATION_PLAN.md
5. IMPLEMENTATION_STATUS.md
6. DEVELOPMENT_LOG.md, when relevant.

Also inspect the existing code before making changes.

## 2. Execution Rules

- Do not implement features outside the agreed scope.
- Do not invent business rules.
- Respect current architectural decisions.
- Do not recreate already implemented features.
- Do not consider a task complete without validation.
- Identify discrepancies between documentation and code.

## 3. Documentation Updates

After each implementation:

- Update affected documents.
- Record relevant decisions in DEVELOPMENT_LOG.md.
- Update IMPLEMENTATION_STATUS.md.
- Update IMPLEMENTATION_PLAN.md when necessary.
- Record the exact resumption point.

## 4. Completion

Before completing a task, report:

- What was implemented.
- What was validated.
- What remains pending.
- Which documents were updated.
- Which issues remain.
- What the recommended next action is.
```

`AGENTS.md` must be concise enough to function as an operational guideline without duplicating the complete product or architecture specifications.

---

# 3. Relationships and Traceability Between Documents

The documents must not function as isolated files.

They must form an integrated documentation system in which each artifact has a specific responsibility and maintains identifiable relationships with the others.

## 3.1. Documentation Flow

The conceptual information flow is:

1. `PRODUCT_SPEC.md`: defines the product and its business rules.
2. `REQUIREMENTS.md`: transforms these definitions into verifiable requirements.
3. `ARCHITECTURE.md`: defines how the requirements will be addressed technically.
4. `IMPLEMENTATION_PLAN.md`: breaks down the work into phases, stages, and tasks.
5. `IMPLEMENTATION_STATUS.md`: records the actual execution state.
6. `DEVELOPMENT_LOG.md`: preserves the history of changes.
7. `AGENTS.md`: defines how agents must operate across all these artifacts.

## 3.2. Identifier-Based Traceability

A system of unique identifiers must be adopted to connect project elements.

Example:

`BR-012 → FR-018 → TASK-025 → TEST-031`

Where:

- `BR-012`: business rule.
- `FR-018`: related functional requirement.
- `TASK-025`: task responsible for implementation.
- `TEST-031`: test responsible for validation.

This relationship makes it possible to trace a business rule from its definition through its implementation and validation.

Traceability also makes it possible to identify:

- Business rules without corresponding requirements.
- Requirements without planned tasks.
- Tasks without acceptance criteria.
- Implementations without tests.
- Requirements whose implementation has not yet been completed.

---

# 4. Mandatory Development Protocol

Every agent working on the project must follow a standardized execution cycle.

## 4.1. Before Starting an Implementation

The agent must:

1. Read `AGENTS.md`.
2. Consult the documents required to understand the scope.
3. Inspect the existing code.
4. Identify the corresponding task in the implementation plan.
5. Consult related requirements and business rules.
6. Check task dependencies.
7. Review the current implementation status.
8. Identify discrepancies between documentation and code.
9. Confirm the scope and acceptance criteria before execution.

No feature may be implemented based exclusively on assumptions or previous conversation history.

## 4.2. During Implementation

The agent must:

- Follow the current architecture and technical agreements.
- Respect the defined scope.
- Never invent business rules.
- Preserve existing functionality.
- Avoid unrelated changes.
- Update the plan when new dependencies are identified.
- Record relevant decisions.
- Communicate issues and blockers.
- Maintain consistency between code and documentation.

When a requirement is insufficiently specified, the agent must identify the gap and seek clarification or document a proposed decision before assuming any behavior.

## 4.3. After Implementation

The agent must:

1. Execute the required tests.
2. Verify acceptance criteria.
3. Validate the build, lint, and other applicable checks.
4. Update the task status.
5. Update the plan when changes have occurred.
6. Update the architecture when technical decisions have changed.
7. Update requirements or product specifications when product changes have occurred.
8. Record relevant events in the development history.
9. Update the resumption point.

A task may only be marked as complete when its acceptance criteria have been verified and the results have been recorded.

If any validation cannot be performed, this limitation must be explicitly documented.

## 4.4. Before Ending a Session

The agent must ensure that another agent can continue development without depending on the current conversation.

To achieve this, the agent must:

- Report what has been completed.
- Report what remains pending.
- Identify issues and blockers.
- Record affected files.
- Record validation results.
- Update the `HANDOFF` section.
- Specify the next concrete action.
- Confirm that all affected documents have been updated.

Ending a session must not result in the loss of operational context.

---

# 5. Documentation Update Matrix

All documents are living records.

Any relevant change to the product, business rules, requirements, architecture, or implementation must trigger a review of the affected documents.

| Event                      | Documents to Be Reviewed                                   |
| -------------------------- | ---------------------------------------------------------- |
| New business rule          | PRODUCT_SPEC, REQUIREMENTS, PLAN, and STATUS               |
| Business rule modification | PRODUCT_SPEC, REQUIREMENTS, PLAN, and STATUS               |
| New requirement            | REQUIREMENTS, PLAN, and STATUS                             |
| Requirement modification   | REQUIREMENTS, PLAN, and STATUS                             |
| Technology change          | ARCHITECTURE, PLAN, and STATUS                             |
| Folder structure change    | ARCHITECTURE                                               |
| New feature                | PLAN, STATUS, LOG, and relevant specifications             |
| Task completion            | PLAN, STATUS, and LOG                                      |
| Architectural change       | ARCHITECTURE, LOG, and affected documents                  |
| Bug fix                    | STATUS and LOG, as well as relevant requirements and tests |
| Unexpected interruption    | STATUS, especially HANDOFF                                 |
| Scope change               | PRODUCT_SPEC, REQUIREMENTS, PLAN, and STATUS               |
| Change to agent procedures | AGENTS.md                                                  |

Reviewing affected documents is mandatory, but this does not mean every document must be modified during every execution.

The objective is to avoid redundant documentation and ensure that each file accurately reflects its assigned responsibility.

---

# 6. Authority Hierarchy and Discrepancy Resolution

Consistency between documentation and implementation is a fundamental requirement.

Situations may arise in which the implemented code does not match the current documentation, or two documents contain conflicting information.

To address these situations, the following authority hierarchy must be adopted:

| Source                                 | Authority                                    |
| -------------------------------------- | -------------------------------------------- |
| Executable code and validated behavior | Actual implemented state                     |
| PRODUCT_SPEC.md                        | Agreed product definition and business rules |
| REQUIREMENTS.md                        | Conditions the system must satisfy           |
| ARCHITECTURE.md                        | Current technical decisions                  |
| IMPLEMENTATION_PLAN.md                 | Planned work and its dependencies            |
| IMPLEMENTATION_STATUS.md               | Operational implementation state             |
| DEVELOPMENT_LOG.md                     | History of events and decisions              |

### Resolution Rules

1. Code is the reference for identifying the behavior actually implemented, but it does not replace the specification of the intended behavior.
2. `PRODUCT_SPEC.md` defines the agreed business behavior.
3. `REQUIREMENTS.md` formalizes the verifiable conditions of that behavior.
4. `ARCHITECTURE.md` records current technical decisions.
5. `IMPLEMENTATION_PLAN.md` guides future work.
6. `IMPLEMENTATION_STATUS.md` reports the actual execution state.
7. `DEVELOPMENT_LOG.md` preserves historical information without replacing current-state documentation.

When a discrepancy is identified, the agent must not arbitrarily choose one version.

It must:

- Identify the conflict.
- Investigate its origin.
- Verify the current code behavior.
- Consult current requirements and decisions.
- Determine whether an approved change occurred or the implementation deviated from the specification.
- Record the resolution.
- Update affected documents.

If the correct intent cannot be determined, the agent must stop the dependent change and request clarification.

---

# 7. Documentation Quality Requirements

Documentation must comply with the following principles:

### 7.1. Clarity

Information must be understandable to developers and agents who did not participate in the project's conception.

### 7.2. Precision

Vague descriptions must be avoided. Rules, requirements, tasks, and criteria must be objective and verifiable.

### 7.3. Currency

Documents must reflect the current state of the project.

Outdated information must be corrected or explicitly identified.

### 7.4. Traceability

Rules, requirements, tasks, and tests must have identifiers whenever necessary to establish relationships between artifacts.

### 7.5. Non-Redundancy

Each piece of information must have a primary reference document.

Other documents may reference it, but must avoid reproducing its entire content.

### 7.6. Tool Independence

The methodology must be usable across different agents, models, IDEs, and AI providers.

No essential information may depend exclusively on a specific platform.

### 7.7. Verifiability

Every completion claim must be supported by compatible implementation and validation evidence.

Tests, features, or changes that have not actually been executed or verified must not be reported as completed.

### 7.8. Security

Credentials, tokens, passwords, private keys, and other secrets must not be stored in documentation.

Only their configuration methods, environment variable references, and secure usage procedures should be documented.

---

# 8. Expected Outcomes of the Methodology

Adopting this standard establishes a development environment in which project knowledge remains independent of the agents responsible for its execution.

Documentation consequently serves four strategic functions:

| Dimension           | Expected Outcome                                             |
| ------------------- | ------------------------------------------------------------ |
| Context Persistence | Recovery of accumulated project knowledge.                   |
| Traceability        | Relationships between rules, requirements, tasks, and tests. |
| Recoverability      | Continuity despite interruptions or agent replacement.       |
| Knowledge Transfer  | Project comprehension by new developers and agents.          |

## 8.1. Agent Independence

Artificial intelligence must be considered a replaceable executor within the development process.

Knowledge of the product, its rules, architecture, decisions, and implementation status must remain in the repository.

As a result, project continuity is no longer conditioned by the memory of a specific model, conversation history, or the availability of credits from a particular provider.

## 8.2. Applicability

This standard is recommended for projects requiring continuous evolution, multiple features, maintenance, service integrations, and recurring participation by AI agents.

Its application may be simplified for small prototypes, provided that the information necessary to understand and recover the work is preserved.

## 8.3. Fundamental Principle

**Documentation is not an addition to implementation. It is an integral part of the software engineering process.**

Development is only considered documentationally consistent when the code, requirements, architecture, planning, and implementation status are aligned.

Completing a task must deliver not only functional code, but also updated knowledge sufficient for any authorized agent or developer to understand, validate, maintain, and continue the project.

**Adoption recommendation:** maintain this manual as a reusable standard, for example, `DOCUMENTATION_STANDARD.md`, in a dedicated template repository. Within individual projects, `AGENTS.md` must instruct agents to follow this standard.

This separates the methodology governing projects from the documentation specific to each product, allowing the development method to evolve without having to recreate it for every repository.
