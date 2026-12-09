# SnapInsight Documentation Index

Start with the [project guide](contributing.md). The shared [documentation rules](governance/documentation.md) and [workflow rules](governance/workflow.md) apply to Codex and Cursor.

## Directory navigation

The [documentation rules](governance/documentation.md) define the responsibilities of each category. The index below lists the documents and their current applicability.

| Directory | Contents |
| --- | --- |
| [governance/](governance/) | Documentation and workflow rules, project configuration, and source records |
| [discovery/](discovery/) | Requirements and technical exploration, open questions, and evidence |
| [prd/](prd/) | Product requirements, scope, and acceptance criteria |
| [rfcs/](rfcs/) | Recorded decisions, alternatives, and tradeoffs |
| [design/](design/) | Architecture, component responsibilities, and implementation designs |
| [specs/](specs/) | State, interface, and project governance contracts |
| [plans/](plans/) | Implementation plans, progress, checklists, and reviews |
| [product/](product/) | Compatibility, privacy, release, and store materials |
| [assets/](assets/) | Media used in documentation |

## Current implementation references

<!-- governance:current:start -->
- [SnapInsight extension architecture](design/extension-architecture.md)
- [Prompt Session Latency Implementation Design](design/implementation-design/prompt-session-latency-implementation-design.md)
- [SnapInsight implementation plan](plans/implementation-plan.md)
- [Shared Agent Governance Implementation Plan](plans/shared-agent-governance-implementation-plan.md)
- [PRD: SnapInsight](prd/PRD-snapinsight.md)
- [RFC-007: Prompt Session Lifecycle and Latency](rfcs/RFC-007-prompt-session-lifecycle-and-latency.md)
- [RFC-008: Shared Agent Project Governance](rfcs/RFC-008-shared-agent-project-governance.md)
- [RFC-009: Governance rollout before Cursor acceptance](rfcs/RFC-009-governance-rollout-before-cursor-acceptance.md)
- [RFC-010: Prompt performance event fields](rfcs/RFC-010-prompt-performance-event-fields.md)
- [SnapInsight extension state and contracts](specs/extension-state-spec.md)
- [Project Governance Specification](specs/project-governance-spec.md)
<!-- governance:current:end -->

## Proposals under review

<!-- governance:proposed:start -->
<!-- governance:proposed:end -->

## Current work records

<!-- governance:records:start -->
- [Approval and baseline evidence](plans/baseline-approvals.md)
- [SnapInsight implementation checklist](plans/implementation-checklist.md)
- [SnapInsight project progress](plans/project-progress.md)
- [Shared Agent Governance Design Review](plans/shared-agent-governance-design-review.md)
<!-- governance:records:end -->

## Historical implementation and verification

<!-- governance:historical:start -->
- [SnapInsight Extension and Local Service Design](design/extension-and-local-service-design.md)
- [Companion App MVP Implementation Design](design/implementation-design/companion-app-mvp-implementation-design.md)
- [SnapInsight Content Script Interaction Implementation Design](design/implementation-design/content-script-interaction-implementation-design.md)
- [SnapInsight Options Page and Settings Surface Implementation Design](design/implementation-design/options-page-and-settings-surface-implementation-design.md)
- [SnapInsight Server Streaming and Orchestration Implementation Design](design/implementation-design/server-streaming-and-orchestration-implementation-design.md)
- [SnapInsight Worker, Settings, and Local API Implementation Design](design/implementation-design/worker-settings-and-local-api-implementation-design.md)
- [SnapInsight Repository and Code Structure Design](design/repository-and-code-structure.md)
- [SnapInsight Implementation Design Formal Review](plans/implementation-design-formal-review.md)
- [Prompt Session Latency Implementation Plan](plans/prompt-session-latency-implementation-plan.md)
- [RFC-001: Extension Architecture](rfcs/RFC-001-extension-architecture.md)
- [RFC-002: Local Communication and Security](rfcs/RFC-002-local-communication-and-security.md)
- [RFC-003: Python Service and Ollama Integration](rfcs/RFC-003-python-service-and-ollama-integration.md)
- [RFC-004: In-Page Interaction Lifecycle](rfcs/RFC-004-in-page-interaction-lifecycle.md)
- [RFC-005: Authoritative Startup and Contract Semantics](rfcs/RFC-005-authoritative-startup-and-contract-semantics.md)
- [RFC-006: Local Companion App Architecture](rfcs/RFC-006-local-companion-app-architecture.md)
- [SnapInsight API Specification](specs/api-spec.md)
<!-- governance:historical:end -->

## Exploration, release, and resources

- [Discovery records](discovery/) document scope clarification and technical verification.
- [Initial requirements and scope questions](discovery/requirements-scope-questions.md) preserve the discussions at project inception. Current product requirements are in the PRD above.
- The [development and release process](product/release-process.md) and [store checklist](product/chrome-web-store-checklist.md) guide releases.
- [Compatibility](product/compatibility.md), the [privacy policy](product/privacy-policy.md) ([HTML version](product/privacy-policy.html)), and the [store listing](product/store-listing.md) describe product release information.
- The [changelog](../CHANGELOG.md) records version changes. The latest GitHub Release and store status are tracked in the [store checklist](product/chrome-web-store-checklist.md).
- [Product materials](product/) and [documentation assets](assets/) include release history, reference material, and images.
