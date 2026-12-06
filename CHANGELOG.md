# Changelog / 变更记录

## 0.1.0 — 2026-12-06

### Added / 新增

- 初始登记和平候选课题：新闻自由与记者安全保护——CPJ/RSF 国际倡导组织、记者遇害与监禁记录、有罪不罚对抗及表达自由国际法框架。
- Initial registration of the Peace candidate topic: press freedom and journalist safety — CPJ/RSF international advocacy, killing and imprisonment records, impunity pushback and the free-expression legal framework.
- 中英双语 README（README.md / README.en.md），章节逐条对齐。
- Bilingual READMEs (README.md / README.en.md), section by section aligned.
- Lean 4 工具链骨架：lakefile.toml、lean-toolchain（leanprover/lean4:v4.37.0-rc1）、.gitignore；库名 NobelDaily。
- Lean 4 toolchain skeleton: lakefile.toml, lean-toolchain (leanprover/lean4:v4.37.0-rc1), .gitignore; library name NobelDaily.
- 和平议题无合适数学表述，按约定省略 Topic.lean。
- Topic.lean omitted by convention: the peace topic has no suitable mathematical statement.

### Notes / 说明

- 「有望获奖」为基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。
- The candidate framing is a selection based on public visibility and impact, not a prize prediction, and does not claim original research.
- 云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；本仓库无已完成证明。
- No Lean toolchain or Mathlib cache in the cloud environment; lake build success is not guaranteed, and this repository contains no completed proof.
