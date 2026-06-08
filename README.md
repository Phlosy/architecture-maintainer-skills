# Architecture Maintainer Skills

一组用于维护系统架构文档、需求分析、代码现状同步、架构差异决策和 TDD 实现的 agent skills。整套流程使用中文输出，并围绕两类文档协作：

- `docs/requirements/YYYYMMDD-NNN-<slug>.md`：每个需求一份独立需求分析文档。
- `docs/architecture/`：系统架构文档集，`README.md` 作为索引和包含关系概括。

## Skills

- [`arch-req`](./skills/arch-req/SKILL.md)：把新需求整理为按日期编号的需求分析文档，包含澄清问题、推荐选项、需求拆解和架构影响地图。
- [`arch-design`](./skills/arch-design/SKILL.md)：基于需求文档和现有 `docs/architecture/`，更新目标架构设计、索引和实施切片。
- [`arch-read`](./skills/arch-read/SKILL.md)：静态阅读当前仓库代码并同步当前实现到架构文档集；不运行测试、不启动服务、不改业务代码。
- [`arch-diff`](./skills/arch-diff/SKILL.md)：比较目标架构与当前实现，生成带推荐项和推荐原因的差异决策清单。
- [`arch-work`](./skills/arch-work/SKILL.md)：基于已确认方案，用 TDD 流程和简洁编码准则小步实现代码，并回写需求和架构文档。

## Workflow

常规顺序：

1. 用 `$arch-read` 在已有代码仓库中建立当前架构基线。
2. 用 `$arch-req` 为新需求创建 `docs/requirements/` 需求分析文档。
3. 用 `$arch-design` 根据需求文档更新 `docs/architecture/` 目标架构。
4. 用 `$arch-diff` 比较当前实现和目标架构，让用户选择对齐方向。
5. 用 `$arch-work` 在决策确认后按 TDD 小步实现。

也可以从任意阶段开始，但不要让 `arch-work` 实现未确认的架构决策。

## Local Development

`scripts/` 下面放的是本地开发辅助脚本，不会被 npx 安装器当作 skill 使用：

- [`scripts/list-skills.sh`](./scripts/list-skills.sh)：列出 `skills/` 下所有 `SKILL.md`，用于检查仓库暴露了哪些 skill。
- [`scripts/link-skills.sh`](./scripts/link-skills.sh)：把 `skills/` 下的 skill 软链接到本机 agent skills 目录，默认是 `~/.claude/skills`；可用 `DEST_SKILLS_DIR` 覆盖目标目录。

列出仓库中的 skills：

```bash
./scripts/list-skills.sh
```

链接到本机 Claude Code skills 目录：

```bash
./scripts/link-skills.sh
```

链接到其他 agent skills 目录：

```bash
DEST_SKILLS_DIR="$HOME/.codex/skills" ./scripts/link-skills.sh
```

## npx Installation

本仓库已经包含 `.claude-plugin/plugin.json`，这是 `npx skills@latest add ...` 识别和安装 skill 集合所需的入口文件。

当前仓库地址：

```bash
git@github.com:Phlosy/architecture-maintainer-skills.git
```

通过 `npx` 安装：

```bash
npx skills@latest add Phlosy/architecture-maintainer-skills
```

安装器会读取：

```text
.claude-plugin/plugin.json
```

其中列出了本项目暴露的五个 skill：

```json
{
  "name": "architecture-maintainer-skills",
  "skills": [
    "./skills/arch-req",
    "./skills/arch-design",
    "./skills/arch-read",
    "./skills/arch-diff",
    "./skills/arch-work"
  ]
}
```

要让 npx 安装可用，需要满足：

- 仓库已推送到 GitHub。
- `.claude-plugin/plugin.json` 位于仓库根目录下。
- `skills` 数组里的路径都指向包含 `SKILL.md` 的目录。
- 运行 `npx skills@latest add Phlosy/architecture-maintainer-skills` 的环境可以访问该仓库。

## Validation

每个 skill 都可以用 Codex 的 skill 校验脚本检查：

```bash
python3 /home/node6/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./skills/arch-req
python3 /home/node6/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./skills/arch-design
python3 /home/node6/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./skills/arch-read
python3 /home/node6/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./skills/arch-diff
python3 /home/node6/.codex/skills/.system/skill-creator/scripts/quick_validate.py ./skills/arch-work
```
