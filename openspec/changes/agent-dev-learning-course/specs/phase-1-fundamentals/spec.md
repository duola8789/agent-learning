## ADDED Requirements

### Requirement: Prompt Engineering 系统学习
课程 SHALL 提供 Prompt Engineering 的系统学习内容：
- 角色设定（System Prompt 设计）
- Few-shot 学习（示例驱动）
- Chain of Thought（CoT）推理
- 输出格式控制
- Prompt 模板设计与管理

#### Scenario: 学员掌握 Prompt 技巧
- **WHEN** 学员完成 1.1 节学习
- **THEN** 学员能设计出结构清晰、效果稳定的 Prompt，并建立个人 Prompt 模板库

### Requirement: LLM API 深入使用
课程 SHALL 提供 LLM API 的深入学习：
- 流式响应（Streaming）处理
- 多模态输入（图片、文件）
- 结构化输出（Structured Output）[推荐]
- 错误处理与重试策略
- Token 管理与成本控制

#### Scenario: 学员实现流式对话
- **WHEN** 学员完成 1.2 节实战练习
- **THEN** 学员能实现带流式输出的对话应用，正确处理 API 错误

### Requirement: Function Calling / Tool Use 实战
课程 SHALL 提供 Function Calling 的完整学习：
- 工具定义格式（JSON Schema）
- 工具描述最佳实践
- 调用解析与执行
- 结果返回格式
- 多工具调用处理

#### Scenario: 学员实现带工具的对话助手
- **WHEN** 学员完成 1.3 节实战练习
- **THEN** 学员能实现一个带有自定义工具（如天气查询、计算器）的对话助手

### Requirement: 简单 Evals 入门
课程 SHALL 在 Phase 1 穿插简单的评估实践：
- 如何测试 Prompt 效果
- 输入输出断言
- 基本的准确率评估

#### Scenario: 学员编写 Prompt 测试
- **WHEN** 学员完成 Phase 1 学习
- **THEN** 学员能为自己的 Prompt 编写基本的测试用例
