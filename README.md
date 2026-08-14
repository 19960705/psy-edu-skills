# Psy-Edu Skills — 教育心理学方法论 Skills 集

> 由《心理学理论怎么用：教育心理学》（边玉芳、李白璐，浙江教育出版社 2015）经 cangjie-skill 流水线蒸馏而来。
> 25 个原子化、可被 agent 在真实教育场景中调用的 skills，全部通过三重验证 + 独立盲测（99%）。

## 这是什么

不是书摘，是可执行的方法论 skill 集。每个 skill 包含：原文引用（R）、方法论骨架（I）、书中案例（A1）、触发场景（A2）、可执行步骤（E）、边界（B）六段结构，并附带 darwin 兼容的 test-prompts.json。

## 安装

将任意 skill 目录复制到宿主环境的 skills 目录：

```bash
# Claude Code（用户级，所有项目可用）
cp -r <skill-slug> ~/.claude/skills/

# opencode
cp -r <skill-slug> ~/.config/opencode/skills/

# Cursor
cp -r <skill-slug> <project>/.cursor/skills/
```

## Skills 一览（25 个）

### 学习与记忆
| slug | 主题 |
|---|---|
| spaced-review | 遗忘曲线·间隔复习 |
| self-efficacy-boost | 自我效能感·四来源提升 |
| behavior-shaping | 行为塑造·连续接近法 |
| reinforcement-quadrants | 强化四象限（正负强化与惩罚） |
| yerkes-dodson-matching | 动机-难度匹配 |
| metacognition-loop | 元认知·计划监控调节 |
| elaboration-toolbox | 精细加工策略工具箱 |
| golden-hours-memory | 干扰理论·记忆黄金时段 |
| zeigarnik-suspense | 蔡加尼克效应·悬念留白 |

### 动机与教学
| slug | 主题 |
|---|---|
| zpd-scaffolding | 最近发展区·支架式教学 |
| attribution-retraining | 归因训练·四方法 |
| target-classroom | TARGET 教学模式 |
| moral-dilemma-discussion | 道德两难讨论法 |
| cognitive-dissonance-persuasion | 认知失调·态度改变 |
| self-determination-internalization | 自我决定·外在动机内化 |
| discovery-learning-steps | 发现学习·五步骤 |
| advance-organizer-teaching | 先行组织者教学 |
| role-model-observational | 榜样示范·观察学习 |
| praise-effort-not-ability | 表扬努力而非聪明 |

### 问题解决与创造力
| slug | 主题 |
|---|---|
| mental-set-balance | 心理定势·扬长避短 |
| functional-fixedness-overcome | 功能固着克服·发散思维 |
| dewey-problem-solving | 杜威五阶段问题解决 |
| creativity-investment | 创造力投资·六要素 |

### 发展与环境
| slug | 主题 |
|---|---|
| maturation-readiness | 成熟等待·避免超前教育 |
| systematic-desensitization | 系统脱敏·考试焦虑干预 |

## 配套文档

- [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md) — 整书理解（Adler 四步：结构/解释/批判/应用）
- [verified.md](./verified.md) — 通过三重验证的方法论单元及验证理由
- [INDEX.md](./INDEX.md) — skill 总览 + 引用图（Zettelkasten 关系网络）
- [GLOSSARY.md](./GLOSSARY.md) — 28 条共享术语词典
- [DIGEST.md](./DIGEST.md) — 面向读者的精华长文（不读全书看这篇）

## 质量保证

- **三重验证**：跨域（V1）/ 预测力（V2）/ 独特性（V3），25/72 候选入选（35%）
- **压力测试**：每 skill 含 test-prompts.json（darwin 兼容），独立盲测 149/150（99%）
- **关系网络**：25 个 skill 之间 45 条依赖/对比/组合关系，防互相抢调用

## 接入 darwin-skill 进化

所有 skill 均带 darwin 兼容的 test-prompts.json：

```
darwin evolve .
```

## 许可

Skills 内容基于原书方法论提炼（文本引用均 ≤150 字并标注出处），方法论本身属于学术公共知识。原书版权归原作者及出版社所有。

## 维护

由 cangjie-skill 流水线生成。后续可扩展其余分册（管理/传播/经济/健康/社会/儿童发展心理学）。
