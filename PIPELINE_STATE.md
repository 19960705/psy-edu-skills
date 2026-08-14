# PIPELINE_STATE — 心理学理论怎么用（教育心理学）蒸馏流水线状态

> 断点续跑用。每完成一个阶段就更新本文件。

## 阶段进度

- [x] 阶段 0 — Adler 整书理解 → `BOOK_OVERVIEW.md`（用户已确认）
- [x] 阶段 1 — 5 个 extractor 并行提取 → `candidates/`（125 条候选）
- [x] 阶段 1.5 — 三重验证筛选 → `verified.md`（25 入选）+ `rejected/`
- [x] 阶段 2 — RIA++ 构造 skill → 25 个 SKILL.md（25/25 验证）
- [x] 阶段 3 — Zettelkasten 链接 → `INDEX.md` + `GLOSSARY.md`（45 条关系）
- [x] 阶段 4 — 压力测试 → 25 个 test-prompts.json + test-results.md（盲测 99%）
- [x] 阶段 5 — 交付 → `DIGEST.md`（11662 字）+ 安装完成

## 产物清单

| 文件 | 状态 | 说明 |
|---|---|---|
| BOOK_OVERVIEW.md | ✅ | 阶段 0 产出 |
| candidates/ | ✅ | 125 条候选 |
| verified.md | ✅ | 25 个入选单元 |
| rejected/ | ✅ | 淘汰单元 + 原因 |
| 25 × SKILL.md | ✅ | 完整性检查通过 |
| 25 × test-prompts.json | ✅ | darwin 兼容 |
| 25 × test-results.md | ✅ | 盲测通过率 100%（修复 1 条测试后） |
| INDEX.md | ✅ | skill 总览 + 引用图 |
| GLOSSARY.md | ✅ | 28 条术语词典 |
| DIGEST.md | ✅ | 精华长文 11662 字 |
| SKILLS_MASTER_LIST.md | ✅ | 25 skill 的 name+description 全集（盲测依据） |
| test-results-raw-*.md | ✅ | 5 个盲测原始数据 |

## 安装状态

- [x] opencode: `C:\Users\Administrator\.config\opencode\skills\psy-edu-*`（25 个）
- [x] claude: `C:\Users\Administrator\.claude\skills\psy-edu-*`（25 个）
- [x] agents: `C:\Users\Administrator\.agents\skills\psy-edu-*`（25 个）
- [x] codex: `C:\Users\Administrator\.codex\skills\psy-edu-*`（25 个）
- 全部验证含 SKILL.md + test-prompts.json

## 全部完成 ✅

流水线结束。可喂给 darwin-skill 进化：`darwin evolve books/心理学理论怎么用-教育心理学/`

## 元信息

- 书: 《心理学理论怎么用：教育心理学》边玉芳 李白璐 著
- 源: `raw/教育心理学.md`（约 19 万字符，8 章 46 理论点）
- 开始时间: 2026-08-14
