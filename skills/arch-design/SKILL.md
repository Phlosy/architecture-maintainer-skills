---
name: arch-design
description: 基于 arch-req 需求文档和现有 docs/architecture/ 文档集，设计并更新目标架构内容、索引、假设和实施切片。Use when the user has a requirement document and wants to update canonical architecture docs before code reading, diffing, or implementation.
---

# Arch Design

## 工作目标

根据 `docs/requirements/YYYYMMDD-NNN-<slug>.md` 和现有 `docs/architecture/`，更新目标架构设计。可以修改架构文档和需求文档状态，不修改业务代码。

正文和交付物使用中文。

## 架构文档集

默认维护这些文件：

```text
docs/architecture/
├── README.md
├── 01-overview.md
├── 02-subsystems.md
├── 03-modules.md
├── 04-domain-state.md
├── 05-interfaces.md
├── 06-runtime.md
├── 07-cross-cutting.md
├── 08-testing.md
└── 09-decisions-plan.md
```

`README.md` 是入口索引，概括包含关系、阅读顺序、当前状态和相关需求。

## 工作流

1. 读取需求文档，确认状态、澄清问题、用户选择和验收标准。
2. 读取 `docs/architecture/README.md` 与相关架构文件，定位影响范围。
3. 基于现有架构设计最小必要修改，按整体、子系统、模块、状态、接口、运行时、测试逐层展开。
4. 在相关文件中区分 `当前实现`、`目标设计`、`差异与决策`、`代码证据`、`测试与验证`。
5. 在 `README.md` 更新索引、包含关系、阅读顺序和状态摘要。
6. 在 `09-decisions-plan.md` 记录待确认设计决策和实施切片。
7. 回写需求文档状态为 `designed`，或记录仍然阻塞的原因。

## 输出要求

- 引用来源需求文档。
- 明确哪些是新增设计，哪些是对现有架构的调整。
- 标记假设、风险、开放问题和需要用户确认的决策。
- 不进入实现阶段，除非用户明确要求后续使用 `arch-work`。

## 约束

- 不绕过 `arch-req` 需求文档直接设计。
- 不修改业务代码。
- 不替用户做不可逆决策。
- 不把“应该如何实现”写成已经发生的代码事实。
