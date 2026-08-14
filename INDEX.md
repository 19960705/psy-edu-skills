# 《心理学理论怎么用：教育心理学》 — Skill Index

> 本书由 cangjie-skill 蒸馏, 共产出 **25** 个 skills。
> 处理时间: 2026-08-14

## 关于这本书

- **作者**: 边玉芳、李白璐
- **出版年**: 2015（浙江教育出版社）
- **一句话主旨**: 用教育心理学经典理论回答"学生如何学、教师如何教"，为课堂与家庭教育提供可操作的理论工具。
- **整书理解**: 见 [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- **术语词典**: [GLOSSARY.md](./GLOSSARY.md)

---

## Skill 列表 (按主题分组)

### 一、学习的本质（行为主义与认知主义基础）

- [`reinforcement-quadrants`](./reinforcement-quadrants/SKILL.md) — 正强化、负强化、惩罚四象限概念辨析，纠正"负强化=惩罚"的高频误用
- [`behavior-shaping`](./behavior-shaping/SKILL.md) — 连续接近法：从零到一逐步塑造新行为的系统程序
- [`role-model-observational`](./role-model-observational/SKILL.md) — 榜样示范·观察学习四阶段（注意→保持→复制→动机）
- [`discovery-learning-steps`](./discovery-learning-steps/SKILL.md) — 布鲁纳发现学习五步骤：让学生自己得出结论
- [`advance-organizer-teaching`](./advance-organizer-teaching/SKILL.md) — 奥苏贝尔先行组织者：先给认知框架再填充新知识
- [`systematic-desensitization`](./systematic-desensitization/SKILL.md) — 系统脱敏：用放松反应替代焦虑条件反射

### 二、记忆与认知策略

- [`spaced-review`](./spaced-review/SKILL.md) — 遗忘曲线·间隔复习：先密后疏的科学复习节奏
- [`elaboration-toolbox`](./elaboration-toolbox/SKILL.md) — 精细加工策略工具箱：位置记忆法、首字连词、联想法等
- [`golden-hours-memory`](./golden-hours-memory/SKILL.md) — 干扰理论·黄金时段：善用睡前醒后、交叉复习
- [`zeigarnik-suspense`](./zeigarnik-suspense/SKILL.md) — 蔡加尼克效应·悬念留白：利用未完成感驱动记忆
- [`metacognition-loop`](./metacognition-loop/SKILL.md) — 元认知三环·计划监控调节：自主学习能力的核心

### 三、学习中的动机因素

- [`self-efficacy-boost`](./self-efficacy-boost/SKILL.md) — 自我效能感·四来源提升：比实际能力更能预测表现
- [`attribution-retraining`](./attribution-retraining/SKILL.md) — 归因训练·四方法：将"我笨"转为"不够努力"
- [`praise-effort-not-ability`](./praise-effort-not-ability/SKILL.md) — 表扬努力而非聪明：培养成长型思维
- [`target-classroom`](./target-classroom/SKILL.md) — TARGET 教学模式：六维度课堂动机环境设计
- [`self-determination-internalization`](./self-determination-internalization/SKILL.md) — 自我决定·外在动机内化：三种需要驱动的四级连续体
- [`yerkes-dodson-matching`](./yerkes-dodson-matching/SKILL.md) — 耶克斯-多德森·动机-难度匹配：倒 U 曲线的实操应用

### 四、问题解决与创造力培养

- [`mental-set-balance`](./mental-set-balance/SKILL.md) — 心理定势·扬长避短：双刃剑的判断与切换
- [`functional-fixedness-overcome`](./functional-fixedness-overcome/SKILL.md) — 功能固着克服·发散思维：去功能化训练
- [`dewey-problem-solving`](./dewey-problem-solving/SKILL.md) — 杜威五阶段问题解决：从困惑到验证的完整闭环
- [`creativity-investment`](./creativity-investment/SKILL.md) — 创造力投资·六要素：智力、知识、思维风格、人格、动机、环境

### 五、道德与态度发展

- [`moral-dilemma-discussion`](./moral-dilemma-discussion/SKILL.md) — 道德两难讨论法：阶段适配的认知冲突引导
- [`cognitive-dissonance-persuasion`](./cognitive-dissonance-persuasion/SKILL.md) — 认知失调·态度改变：小报酬比大报酬更能改变态度

### 六、个体发展与教育

- [`zpd-scaffolding`](./zpd-scaffolding/SKILL.md) — 最近发展区·支架式教学：预热→探索→独立探索
- [`maturation-readiness`](./maturation-readiness/SKILL.md) — 成熟等待·避免超前教育：抢跑反而输

---

## 引用图

```mermaid
graph LR
    subgraph 行为主义基础
        RQ[reinforcement-quadrants] -->|depends-on| BS[behavior-shaping]
        BS -.->|contrasts-with| RMO[role-model-observational]
        RQ -.->|contrasts-with| SDI[self-determination-internalization]
    end

    subgraph 记忆策略三件套
        SR[spaced-review] ===>|composes-with| GHM[golden-hours-memory]
        SR ===>|composes-with| ETB[elaboration-toolbox]
        GHM ===>|composes-with| ETB
        SR ===>|composes-with| ZS[zeigarnik-suspense]
    end

    subgraph 动机调控
        SEB[self-efficacy-boost] ===>|composes-with| AR[attribution-retraining]
        SEB ===>|composes-with| PEA[praise-effort-not-ability]
        SEB -.->|contrasts-with| YDM[yerkes-dodson-matching]
        AR ===>|composes-with| PEA
        PEA ===>|composes-with| TC[target-classroom]
        TC ===>|composes-with| SDI
        YDM ===>|composes-with| SD[systematic-desensitization]
    end

    subgraph 教学法
        DLS[discovery-learning-steps] -.->|contrasts-with| AOT[advance-organizer-teaching]
        ZPD[zpd-scaffolding] -.->|contrasts-with| MR[maturation-readiness]
        ZPD ===>|composes-with| MC[metacognition-loop]
    end

    subgraph 问题解决与创造力
        MSB[mental-set-balance] ===>|composes-with| FFO[functional-fixedness-overcome]
        MSB ===>|composes-with| CI[creativity-investment]
        FFO ===>|composes-with| CI
        MC ===>|composes-with| DPS[dewey-problem-solving]
    end

    subgraph 道德与态度
        MDD[moral-dilemma-discussion] -.->|contrasts-with| CDP[cognitive-dissonance-persuasion]
    end

    RMO ===>|composes-with| SEB
```

**图例:**
- `-->`  depends-on（依赖：使用前需先理解）
- `-.->` contrasts-with（对比：可选方案，看情境选一）
- `===>` composes-with（组合：常配合使用）

---

## 推荐学习顺序

从依赖图的叶子节点（无前置依赖）开始，逐层向上。同一层内的 skill 可并行学习。

### 第 1 层：概念基础（无前置依赖）

1. **reinforcement-quadrants** — 行为主义核心概念辨析，是行为塑造的前置知识
2. **elaboration-toolbox** — 独立的记忆编码策略，无前置
3. **golden-hours-memory** — 独立的时间优化策略，无前置

### 第 2 层：基础应用（依赖第 1 层）

4. **behavior-shaping** — 依赖 reinforcement-quadrants（需先理解强化概念）
5. **spaced-review** — 与 elaboration-toolbox、golden-hours-memory 组合使用
6. **zeigarnik-suspense** — 与 spaced-review 组合，编码+保持

### 第 3 层：元认知与教学法（独立或轻度依赖）

7. **metacognition-loop** — 自主学习能力的核心，独立可用
8. **discovery-learning-steps** — 教学法，独立可用
9. **advance-organizer-teaching** — 教学法，与 discovery-learning 对比学习
10. **role-model-observational** — 与 behavior-shaping 对比学习

### 第 4 层：动机调控（核心技能群）

11. **self-efficacy-boost** — 动机的核心变量
12. **attribution-retraining** — 与 self-efficacy 组合
13. **praise-effort-not-ability** — 日常操作技巧，与归因训练组合
14. **yerkes-dodson-matching** — 压力调节，与 self-efficacy 对比
15. **target-classroom** — 系统框架，需理解成就目标理论
16. **self-determination-internalization** — 动机内化，与 reinforcement-quadrants 对比

### 第 5 层：发展与高阶能力

17. **zpd-scaffolding** — 与 metacognition-loop 组合
18. **maturation-readiness** — 与 zpd-scaffolding 对比
19. **systematic-desensitization** — 焦虑干预，与 yerkes-dodson 组合
20. **dewey-problem-solving** — 与 metacognition-loop 组合

### 第 6 层：创造力与道德（进阶主题）

21. **mental-set-balance** — 思维障碍克服
22. **functional-fixedness-overcome** — 与 mental-set 组合
23. **creativity-investment** — 宏观框架，整合前两个 skill
24. **moral-dilemma-discussion** — 道德教育专用
25. **cognitive-dissonance-persuasion** — 态度改变通用方法，与道德两难对比

---

## 安装使用

本目录是构建产物, 宿主不会从这里加载 skill。要让 agent 真正调用, 把 skill 目录复制到宿主的 skills 目录:

```bash
# 用户级 (所有项目可用)
cp -r spaced-review ~/.claude/skills/

# 或项目级
cp -r spaced-review <project>/.claude/skills/    # Claude Code
cp -r spaced-review <project>/.cursor/skills/    # Cursor
```

---

## 接入 darwin-skill

所有 skill 均带有 `test-prompts.json` (darwin-skill 兼容格式), 可直接接入自动进化:

```
darwin evolve books/心理学理论怎么用-教育心理学/
```

---

## 审计轨迹

- 候选单元池: [candidates/](./candidates/)
- 被淘汰的候选 (含原因): [rejected/](./rejected/)
- BOOK_OVERVIEW: [BOOK_OVERVIEW.md](./BOOK_OVERVIEW.md)
- 术语词典: [GLOSSARY.md](./GLOSSARY.md)
