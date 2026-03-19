## ADDED Requirements

### Requirement: 记忆系统学习
课程 SHALL 提供 Agent 记忆系统的学习：
- 短期记忆（对话历史管理、上下文窗口优化）
- 长期记忆（持久化存储、检索机制）
- [了解即可] 向量数据库（在大 Context Window 时代的适用场景讨论）

#### Scenario: 学员实现带记忆的 Agent
- **WHEN** 学员完成 3.1 节实战练习
- **THEN** 学员能实现一个具有持久化记忆的 Agent，能在多轮对话中保持上下文

### Requirement: RAG 与 Agentic RAG 学习
课程 SHALL 提供检索增强生成的学习：
- [了解即可] 传统 RAG pipeline（Embed → Retrieve → Generate）
- [推荐] Agentic RAG（Agent 自主决定检索策略）
- 何时需要 RAG vs 直接使用大 Context
- RAG 质量评估

#### Scenario: 学员实现 Agentic RAG
- **WHEN** 学员完成 3.2 节实战练习
- **THEN** 学员能实现一个能自主决定何时、如何检索的 Agent

### Requirement: MCP 协议开发
课程 SHALL 提供 MCP（Model Context Protocol）的完整学习：
- MCP 协议规范
- MCP Server 开发
- 工具与资源定义
- 与现有系统集成

#### Scenario: 学员开发 MCP Server
- **WHEN** 学员完成 3.3 节实战练习
- **THEN** 学员能开发一个自定义 MCP Server，提供特定领域的工具能力

### Requirement: Guardrails 护栏入门
课程 SHALL 在 Phase 3 穿插安全护栏实践：
- 输入验证与过滤
- 输出内容检查
- 行为边界限制
- 敏感操作确认

#### Scenario: 学员实现安全护栏
- **WHEN** 学员完成 Phase 3 学习
- **THEN** 学员能为 Agent 添加基本的输入输出护栏
