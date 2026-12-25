# tcm-knowledge-vault

中医方向的公开开源资源蒸馏库：知识文档 + 可复用技能文件（SKILL.md 形态）。

## 目录
- `skills/huangdi-neijing/` — 黄帝内经素问八十一篇分段编引（公版王冰本，段段带出处）
- `skills/jingfang-bianzheng/` — 经方辨证技能：六经辨证流程 + 伤寒论 312 条、本经 356 味、医方 345 首，全部带公版原著出处
- `skills/tcm-classics-index/` — 古籍篇目定位
- `skills/tcm-data-catalog/` — 数据集与模型选型（实测规模与许可）
- `skills/tcm-case-review/` — 医案结构化复盘方法
- `skills/tcm-formula-lookup/` — 方剂方证检索规范
- `skills/tcm-acupoint-lookup/` — 穴位经络检索规范
- `skills/tcm-nlp-nav/` — 中文医学 NLP 资源导航
- `SOURCES.md` — 上游仓库、许可证核验与可搬运判定

## 使用
每个 `skills/<name>/SKILL.md` 可直接放进支持 Agent Skill 的运行环境（Claude Code / Codex / OpenClaw 等），`references/` 为其数据文件。

## 边界
本仓库只做索引、方法论与许可核验，不复制未声明许可证的上游正文与数据。全部中医内容为文献整理与学习用途，不构成诊疗建议。

## 更新方式
按日增量维护：重新核验上游 stars、文件数与许可证，补充新资源，修正索引。核验时点见 SOURCES.md。
