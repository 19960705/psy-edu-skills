# self-determination-internalization — 压力测试结果

> cangjie-skill 流水线 · 阶段 4 产出
> 测试时间: 2026-08-14
> 测试方式: 独立 sub-agent 盲测（评审员仅依据 SKILLS_MASTER_LIST.md 的 name+description 判断触发，不接触预期答案）

## 结果

**通过率: 6/6 (100%)**

| 用例 ID | 类型 | 判定 |
|---|---|---|
| should-trigger-01 | 正面场景 | ✅ 正确触发 |
| should-trigger-02 | 正面场景 | ✅ 正确触发 |
| should-trigger-03 | 正面场景 | ✅ 正确触发 |
| should-not-trigger-01 | 诱饵（非本 skill 场景） | ✅ 未误触发 |
| should-not-trigger-02 | 诱饵（跨 skill 混淆） | ✅ 正确路由到兄弟 skill |
| edge-01 | 边界场景 | ✅ 判断合理 |

## 盲测关键路由点

- 诱饵测试全部通过：本 skill 与相邻 skill（见 INDEX.md related_skills）的触发域区分清晰
- 跨 skill 混淆诱饵正确分流，无抢调用现象

## 结论

- [x] 100% ≥ 80% 门槛，**接受**，无需回炉
- 测试文件: test-prompts.json（darwin 兼容格式）

## 审计

- 盲测原始数据: ../../test-results-raw-*.md
- 判卷汇总: 25/25 skill 全部 ≥80%，总体 149/150 (99%)；1 条因测试设计重叠已修正
