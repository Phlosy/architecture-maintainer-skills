---
name: arch-diff
description: 比较目标架构设计与当前代码架构总结，生成带推荐项和推荐原因的差异决策清单。Use when the user wants to compare target architecture with current implementation and decide whether to align to code, design, or a revised idea.
---

# Arch Diff

## 工作目标

比较 `arch-design` 产出的目标架构和 `arch-read` 同步的当前实现，把差异写入 `docs/architecture/09-decisions-plan.md`。不修改业务代码。

正文和交付物使用中文。

## 工作流

1. 读取需求文档、目标架构文档、当前实现文档和 `README.md` 索引。
2. 对齐两边的术语和章节。
3. 按领域模型、模块边界、接口契约、状态生命周期、错误重试、安全权限、可观测性、测试策略、迁移路径分类差异。
4. 为每个差异写影响、风险和不少于三个选项。
5. 每个决策项必须包含推荐项和推荐原因，但不替用户最终拍板。
6. 写入 `docs/architecture/09-decisions-plan.md`，并标记阻塞 `arch-work` 的未决项。

## 决策项格式

```md
### D-001: <差异标题>

- 当前代码：<当前实现>
- 目标方案：<目标设计>
- 影响：<行为、兼容性、风险、成本>
- 可选方向：
  - A. 向当前代码对齐：<需要修改方案的内容>
  - B. 向目标方案对齐：<需要修改代码的内容>
  - C. 向新 idea 对齐：<需要重新设计的内容>
- 推荐：<A | B | C>
- 推荐原因：<为什么推荐这个选项>
- 用户决定：未决定
```

## 输出要求

- 差异总览表。
- 逐项决策，每项都包含选项、推荐项和推荐原因。
- 阻塞实现的未决项。
- 已可进入 `arch-work` 的确认项。

## 约束

- 不把差异默认当成 bug，除非当前实现明确违反需求。
- 不在用户确认前修改目标方案或业务代码。
- 不输出没有推荐项的决策项。
- 如果当前代码和目标设计都不理想，保留“向新 idea 对齐”的第三方向。
