---
name: arch-req
description: 将新的需求转化为按日期编号归档的中文需求分析文档，包含澄清问题、推荐选项、问题拆解、验收标准和架构影响地图。Use when the user introduces a new requirement, change request, business rule, or user scenario and wants requirement analysis before architecture design or implementation.
---

# Arch Req

## 工作目标

创建 `docs/requirements/YYYYMMDD-NNN-<slug>.md`。只分析需求，不修改 `docs/architecture/`，不写代码。

正文和交付物使用中文。`YYYYMMDD` 使用创建日期，`NNN` 是当天递增编号，从 `001` 开始，`<slug>` 用简短英文或拼音。

## 工作流

1. 复述原始需求，标出不明确的词、边界和假设。
2. 检查 `docs/requirements/` 中当天已有需求文档，生成下一个编号。
3. 生成澄清问题，覆盖业务目标、用户流程、数据状态、接口集成、异常边界、非功能约束、测试验收。
4. 对每个需要用户判断的问题给出建议、建议原因和不少于三个选项。
5. 将需求拆成问题、能力、约束和验收标准。
6. 判断它可能影响 `docs/architecture/` 下哪些文件和章节。
7. 输出需求文档，并标记阻塞 `arch-design` 或实现的问题。

## 选择项格式

每个用户决策问题都使用这个格式：

```md
### Q-001: <问题标题>

- 问题：<需要用户确认的问题>
- 建议：A
- 建议原因：<为什么推荐 A>
- 选项：
  - A. <推荐选项>
  - B. <备选选项>
  - C. <备选选项>
- 用户选择：未决定
```

## 需求文档骨架

```md
---
id: YYYYMMDD-NNN
title: <需求标题>
status: draft | clarified | designed | implemented
created_at: YYYY-MM-DD
architecture_index: ../architecture/README.md
last_updated_by_skill: arch-req
---

# YYYYMMDD-NNN: <需求标题>

## 原始需求

## 问题分析

## 澄清问题

## 需求拆解

## 验收标准

## 架构影响地图

- docs/architecture/README.md：
- docs/architecture/01-overview.md：
- docs/architecture/02-subsystems.md：
- docs/architecture/03-modules.md：
- docs/architecture/04-domain-state.md：
- docs/architecture/05-interfaces.md：
- docs/architecture/06-runtime.md：
- docs/architecture/07-cross-cutting.md：
- docs/architecture/08-testing.md：
- docs/architecture/09-decisions-plan.md：

## 阻塞问题

## 下一步
```

## 约束

- 不把需求直接翻译成代码任务。
- 不直接修改 `docs/architecture/`。
- 不假装模糊需求已经清楚；优先输出问题和选项。
- 不进入 `arch-design`、`arch-diff` 或 `arch-work`，除非用户确认继续。
