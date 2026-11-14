# CHANGELOG 归档(2026-09-30 及以前)

当前记录见根目录 `CHANGELOG.md`。

## 2026-09-06

- 建库骨架、`.gitignore`(PDF 与 `sources/` 不入库)、`AGENTS.md` 规则与实施计划。
- 新增 `scripts/extract_text.sh`、`check_overlap.py`(12 词重合检查)与完整版 `verify.sh`。
- 新增 `notes/` 读书笔记:书A 9 份(前言引言 + 8 单元)、书B 11 份(10 章 + 附录)。
- 新增 `skills/sci-writing/SKILL.md` 路由与硬规则及 13 个 reference(00–12)。
- 新增 Methods 样例 `samples/methods-draft-zh.md` 与 `expected-points-methods.md`。
- 按 Methods 实测与复测反馈修订 `SKILL.md` 及 00/02/08/11 号 reference。
- 新增审阅报告 `docs/reviews/2026-09-06-review-R1..R4.md` 与统一裁决 `docs/reviews/2026-09-06-decisions.md`。
- 按 16 条统一裁决修复审阅中的全部 blocker 与 major,涉及 `skills/sci-writing/` 各文件。
- 新增引言、摘要、审稿回复三份样例与评审要点,索引为 `samples/README.md`。
- 按回归反馈修订 `SKILL.md` 及 00/01/05/08/09/10/12 号 reference。
- README 安装章节改为 npx / curl / marketplace 一行安装。
- 新增安装脚本 `scripts/install.sh` 与 `.claude-plugin/marketplace.json`。

## 2026-09-07

- `references/` 移除书名、两书分歧与内部裁决指针,改写为可直接执行的最终规则。
- 精简 `SKILL.md` 入口描述,消除 09a 读取条件与路由规则的歧义。
- 新增按目录划分的 MIT / CC BY 4.0 双许可(`LICENSE`、`LICENSES/`)。
- 新增 `assets/` HERO 图、结构图、流程图并嵌入中英文 README,`AGENTS.md` 补展示资产规则。
- 新增裸代理 RED 基线与增量分析 `tests/regression/baseline-delta-2026-09-07.md`。
- 两书分歧节抽到 `docs/decisions/two-book-divergences.md`,拆出 09a,references 242 → 216 KB。
- 测试输出与判定从 `samples/` 移到 `tests/regression/`,随 skill 分发的 samples ~140 → 40 KB。
- `SKILL.md` description 补英文触发句(571 字符)。
- reference 互指上提:执行必读指针内联或上提到 `SKILL.md` 路由表,其余改“另见”或删除。
- 按 `docs/reviews/2026-09-07-slimming-round2-rules.md` 第二轮压缩 references,216 → 188 KB。
- 按两轮回归反馈修补 `SKILL.md` 及 02/05/08/09/09a/10/11/12 号 reference 的规则缝隙。
- 新增英文版 `README.en.md`,中文 README 加链接并同步结构说明。
- 回归集补 Results / Discussion / Title 三份样例与评审要点,08 总表双避险改二选一。
- 按第二组回归反馈修订 `SKILL.md` 及 03/04/06/09/09a 号 reference。
- 两书三条悬决项裁决(2026-09-07)写入 `docs/decisions/two-book-divergences.md` 与 01/02 号 reference。
