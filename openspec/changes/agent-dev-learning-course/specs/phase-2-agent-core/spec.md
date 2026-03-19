## ADDED Requirements

### Requirement: Agent Loop 原理与实现
课程 SHALL 提供 Agent Loop 的完整学习：
- Agent Loop 核心概念（思考 → 决策 → 执行 → 观察 → 循环）
- 从零实现简单的 Agent Loop
- 终止条件设计
- 状态管理

#### Scenario: 学员从零实现 Agent Loop
- **WHEN** 学员完成 2.1 节实战练习
- **THEN** 学员能不依赖框架实现一个基础的 Agent Loop，包含工具调用和结果观察

### Requirement: ReAct 模式学习 [经典]
课程 SHALL 提供 ReAct 模式的系统学习：
- ReAct 论文核心思想
- Thought → Action → Observation 流程
- ReAct Prompt 设计
- 与纯 CoT 和纯 Act 的对比

#### Scenario: 学员实现 ReAct Agent
- **WHEN** 学员完成 2.2 节实战练习
- **THEN** 学员能实现一个遵循 ReAct 模式的 Agent，能清晰输出思考过程

### Requirement: Plan-and-Execute 模式学习
课程 SHALL 提供 Plan-and-Execute 模式的学习：
- 先规划后执行的设计思想
- 动态计划调整
- 与 ReAct 的适用场景对比

#### Scenario: 学员实现规划执行 Agent
- **WHEN** 学员完成 2.3 节实战练习
- **THEN** 学员能实现一个先生成计划、再逐步执行的 Agent

### Requirement: Reflection / Self-Critique 模式学习
课程 SHALL 提供自我反思模式的学习：
- 执行后自我评估
- 错误检测与修正
- 迭代改进机制

#### Scenario: 学员实现自我反思 Agent
- **WHEN** 学员完成 2.4 节实战练习
- **THEN** 学员能实现一个具有自我反思能力的 Agent，能检测并修正自己的错误

### Requirement: Human-in-the-Loop 设计
课程 SHALL 提供人机协作模式的学习：
- 何时需要人工介入
- 审批/确认机制设计
- 回退与修正流程
- [了解即可] AutoGPT 式全自主 Agent 的局限性

#### Scenario: 学员设计人机协作流程
- **WHEN** 学员完成 2.5 节学习
- **THEN** 学员能为 Agent 设计合理的人工介入点，避免过度自主带来的风险

### Requirement: Agent Evals 入门
课程 SHALL 在 Phase 2 穿插 Agent 评估实践：
- Agent 行为测试的挑战（非确定性输出）
- 基于场景的评估方法
- 成功率/失败分析

#### Scenario: 学员评估 Agent 行为
- **WHEN** 学员完成 Phase 2 学习
- **THEN** 学员能设计测试场景并评估 Agent 的任务完成率
