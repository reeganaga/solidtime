<!--
Sync Impact Report
- Version change: template -> 1.0.0
- Modified principles:
	- [PRINCIPLE_1_NAME] -> I. User Time Data Integrity
	- [PRINCIPLE_2_NAME] -> II. Verification by Automated Tests
	- [PRINCIPLE_3_NAME] -> III. Tenant Isolation and Security Defaults
	- [PRINCIPLE_4_NAME] -> IV. Contract and Compatibility Discipline
	- [PRINCIPLE_5_NAME] -> V. Operability and Traceability
- Added sections:
	- Engineering Standards
	- Delivery Workflow and Quality Gates
- Removed sections:
	- None
- Templates requiring updates:
	- .specify/templates/plan-template.md: ✅ updated
	- .specify/templates/spec-template.md: ✅ updated
	- .specify/templates/tasks-template.md: ✅ updated
	- .specify/templates/commands/*.md: ⚠ pending (no files present)
- Follow-up TODOs:
	- None
-->

# solidtime Constitution

## Core Principles

### I. User Time Data Integrity
All feature and refactor work MUST preserve correctness of tracked time, billable
amounts, and reporting totals. Changes that can alter persisted time or billing
math MUST include explicit migration and backfill safety notes in the plan and
MUST provide a rollback strategy before merge.
Rationale: solidtime is a system of record for time and billing decisions.

### II. Verification by Automated Tests
Every behavior change MUST ship with automated test evidence at the lowest
practical level and at least one workflow-level verification when user flows are
affected. Bug fixes MUST include a regression test that fails before the fix and
passes after the fix.
Rationale: reliable releases depend on reproducible verification, not manual checks.

### III. Tenant Isolation and Security Defaults
Code paths that read or write organization-scoped resources MUST enforce
authorization and tenant boundaries by default. Sensitive data MUST never be
logged in plaintext, and secrets MUST stay outside source control.
Rationale: multi-organization data separation and secure defaults are mandatory.

### IV. Contract and Compatibility Discipline
Public API contracts, import/export formats, and shared frontend-backend data
shapes MUST remain backward compatible within a release line unless a deliberate
breaking change is approved and documented. Any approved break MUST include
upgrade notes and migration guidance.
Rationale: consumers and self-hosters rely on stable interfaces.

### V. Operability and Traceability
User-impacting operations and failures MUST emit actionable diagnostics through
existing logging/monitoring mechanisms, and changes MUST preserve debuggability.
Work items MUST remain traceable from spec to plan to tasks to tests.
Rationale: maintainers need fast incident response and clear delivery history.

## Engineering Standards

- The primary application stack remains Laravel/PHP plus TypeScript frontend
	assets; new dependencies MUST be justified in planning artifacts.
- Static analysis and formatting gates MUST stay green for modified areas
	(PHPStan, Pint, ESLint, and related project linters).
- Database migrations MUST be reversible where technically feasible and MUST
	include notes for operational safety when reversal is not possible.
- New cross-boundary payloads MUST be documented in contracts or equivalent
	design artifacts before implementation.

## Delivery Workflow and Quality Gates

- Proposed feature work SHOULD start with an issue or discussion aligned with
	CONTRIBUTING guidance before implementation begins.
- Implementation plans MUST document constitution gates and explicitly call out
	any required exception with justification.
- Pull requests MUST reference related specs/tasks and include evidence that
	required tests and checks were executed.
- Reviews MUST block merges when constitution requirements are unmet.

## Governance

This constitution supersedes ad-hoc local practices for feature delivery and
quality decisions in this repository.

Amendment process:
- Propose changes in a dedicated pull request that explains rationale, impact,
	and any migration requirements.
- Obtain approval from project maintainers responsible for affected areas.
- Update dependent templates under `.specify/templates/` in the same change.

Versioning policy:
- MAJOR: Remove or redefine a principle in a backward-incompatible way.
- MINOR: Add a new principle or materially expand mandatory guidance.
- PATCH: Clarify wording, fix ambiguity, or make editorial improvements only.

Compliance review expectations:
- Plans MUST pass constitution gates before implementation starts.
- Tasks and pull requests MUST show explicit evidence of test, security,
	compatibility, and operability obligations where applicable.

**Version**: 1.0.0 | **Ratified**: 2026-07-02 | **Last Amended**: 2026-07-02
