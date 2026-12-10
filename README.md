# Codex Skill 生命周期手册

一套围绕 Skill 创建、管理与持续迭代的工作流。用真实任务发现问题，把值得复用的纠偏交给人工审核，经验证和版本记录后应用到正式 Skill。

| 入口 | 负责的工作 |
| --- | --- |
| [AI 工作进化日志](skills/ai-correction-journal/SKILL.md) | 收录纠偏和明确要求，集中澄清隐性需求，形成可追溯的迭代交接 |
| [Skill 生命周期构建器](skills/skill-iteration-and-update/SKILL.md) | 创建、审计、变更暂存、方案与差异审核、回归验证、本地 Git 纳管 |

[工作流手册](docs/skill-lifecycle.md)整理了原对话中与 Skill 建立、管理和生长有关的内容。仓库还提供观察记录、批次审阅、变更提案、验收和 Git 记录模板，以及目录、差异和结构检查脚本。

## 本地使用

1. 下载本仓库，把 `skills/` 下两个目录连同各自资源安装到 Codex 的 Skill 搜索目录。
2. 使用进化日志前，从[目录配置样例](skills/skill-iteration-and-update/assets/templates/catalog-config.example.json)建立本机配置，填写技能目录、迭代日志和 `journal_bindings.ai-correction-journal`。把生成的目录 Markdown 指向已安装的 `skill-iteration-and-update/references/current-skills-index.md`。[目录生成说明](skills/skill-iteration-and-update/references/skill-catalog.md)
3. 可以从“为这项重复任务建立一个 Skill”“记下本次纠偏，供后续审阅”或“把已确认的需求交给技能迭代”开始。创建新 Skill 时使用 Codex 自带的 `skill-creator`，其实现由运行环境提供。

校验脚本及现有测试使用 Python 3，目录与版本管理需要本地 Git。初审排程由各使用者配置。两个 Skill 的公开副本包含通用模板和配置样例。本机目录快照、已批准范围和运行记录由使用者在本地建立。仓库整体尚未声明开源许可证。
