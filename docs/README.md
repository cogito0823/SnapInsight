# SnapInsight 文档索引

从[项目协作指南](contributing.md)进入。通用[文档规范](governance/documentation.md)和[工作流程](governance/workflow.md)适用于 Codex 和 Cursor。

## 目录导航

各目录的职责按[文档规范](governance/documentation.md)划分，具体文档及其当前状态见下方索引。

| 目录 | 内容 |
| --- | --- |
| [governance/](governance/) | 文档与工作流规则、项目路径配置及来源记录 |
| [discovery/](discovery/) | 需求与技术探索、待解决问题和证据 |
| [prd/](prd/) | 产品需求、范围和验收标准 |
| [rfcs/](rfcs/) | 需要明确记录的决策、备选方案和权衡 |
| [design/](design/) | 架构、模块职责和实施设计 |
| [specs/](specs/) | 状态、接口和项目治理契约 |
| [plans/](plans/) | 实施计划、进度、清单和评审记录 |
| [product/](product/) | 兼容性、隐私、发布及商店资料 |
| [assets/](assets/) | 文档使用的媒体资源 |

## 现行实施依据

<!-- governance:current:start -->
- [SnapInsight 扩展架构](design/extension-architecture.md)
- [Prompt 会话延迟实施设计](design/implementation-design/prompt-session-latency-implementation-design.md)
- [SnapInsight 实施计划](plans/implementation-plan.md)
- [共享代理治理实施计划](plans/shared-agent-governance-implementation-plan.md)
- [PRD：SnapInsight 产品需求](prd/PRD-snapinsight.md)
- [RFC-007：Prompt 会话生命周期与延迟](rfcs/RFC-007-prompt-session-lifecycle-and-latency.md)
- [RFC-008：共享代理项目治理](rfcs/RFC-008-shared-agent-project-governance.md)
- [RFC-009：Cursor 验收前的治理上线](rfcs/RFC-009-governance-rollout-before-cursor-acceptance.md)
- [RFC-010：Prompt 性能事件字段](rfcs/RFC-010-prompt-performance-event-fields.md)
- [SnapInsight 扩展状态与契约](specs/extension-state-spec.md)
- [项目治理规范](specs/project-governance-spec.md)
<!-- governance:current:end -->

## 待审提案

<!-- governance:proposed:start -->
<!-- governance:proposed:end -->

## 当前工作记录

<!-- governance:records:start -->
- [批准与基线证据](plans/baseline-approvals.md)
- [SnapInsight 实施清单](plans/implementation-checklist.md)
- [SnapInsight 项目进度](plans/project-progress.md)
- [共享代理治理设计评审](plans/shared-agent-governance-design-review.md)
<!-- governance:records:end -->

## 历史实现与验证

<!-- governance:historical:start -->
- [SnapInsight 扩展与本地服务设计](design/extension-and-local-service-design.md)
- [配套应用 MVP 实施设计](design/implementation-design/companion-app-mvp-implementation-design.md)
- [SnapInsight 内容脚本交互实施设计](design/implementation-design/content-script-interaction-implementation-design.md)
- [SnapInsight 选项页与设置界面实施设计](design/implementation-design/options-page-and-settings-surface-implementation-design.md)
- [SnapInsight 服务端流式处理与编排实施设计](design/implementation-design/server-streaming-and-orchestration-implementation-design.md)
- [SnapInsight Worker、设置与本地 API 实施设计](design/implementation-design/worker-settings-and-local-api-implementation-design.md)
- [SnapInsight 仓库与代码结构设计](design/repository-and-code-structure.md)
- [SnapInsight 实施设计正式评审](plans/implementation-design-formal-review.md)
- [Prompt 会话延迟实施计划](plans/prompt-session-latency-implementation-plan.md)
- [RFC-001：扩展架构](rfcs/RFC-001-extension-architecture.md)
- [RFC-002：本地通信与安全](rfcs/RFC-002-local-communication-and-security.md)
- [RFC-003：Python 服务与 Ollama 集成](rfcs/RFC-003-python-service-and-ollama-integration.md)
- [RFC-004：页面内交互生命周期](rfcs/RFC-004-in-page-interaction-lifecycle.md)
- [RFC-005：权威启动与契约语义](rfcs/RFC-005-authoritative-startup-and-contract-semantics.md)
- [RFC-006：本地配套应用架构](rfcs/RFC-006-local-companion-app-architecture.md)
- [SnapInsight API 规范](specs/api-spec.md)
<!-- governance:historical:end -->

## 探索、发布与资源

- [探索记录](discovery/)记录范围澄清和技术验证。
- [首版需求与范围问答](discovery/requirements-scope-questions.md)保留项目启动时的讨论记录。当前产品要求见上方 PRD。
- [开发与发布流程](product/release-process.md)和[商店发布清单](product/chrome-web-store-checklist.md)指导发布。
- [兼容性](product/compatibility.md)、[隐私政策](product/privacy-policy.md)（[HTML 版](product/privacy-policy.html)）及[商店文案](product/store-listing.md)描述产品发布信息。
- [版本变更记录](../CHANGELOG.md)记录版本变更。最新 GitHub Release 与商店状态分别见[商店发布清单](product/chrome-web-store-checklist.md)。
- [产品资料](product/)和[文档资源](assets/)包括版本历史、说明及图片。
