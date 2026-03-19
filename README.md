# Agent Learning 🤖

从零开始学习 AI Agent 开发的完整课程项目。（持续更新中)

> 整个项目都是 AI 生成的，我想试着用 AI 教会我，如何开发 Agent
> 
> 前端工程师这个职业，可能就要不存在了，如果你也有这个焦虑，那就和我一起学学，看看会怎样

## 📖 项目简介

本项目是一个系统性的 Agent 开发学习课程，面向有前端开发经验的工程师，帮助你掌握从基础到高级的 Agent 开发技术，最终具备独立开发类似 OpenClaw 的自主 Agent 的能力。

## 🎯 学习目标

- 建立完整的 Agent 开发知识体系
- 掌握 Prompt Engineering、Tool Use、Agent Loop 等核心能力
- 学会 Evals、Guardrails、Observability 等工程化实践
- 能够独立开发生产级 Agent 产品

## 📚 课程大纲

| Phase | 主题 | 核心内容 |
|-------|------|----------|
| **Phase 0** | 导论 | AI 时代前端工程师定位、Agent 全景概述 |
| **Phase 1** | 基础能力 | Prompt Engineering、LLM API、Function Calling |
| **Phase 2** | Agent 核心 | Agent Loop、ReAct、Plan-and-Execute、Reflection |
| **Phase 3** | 增强能力 | 记忆系统、Agentic RAG、MCP 协议 |
| **Phase 4** | 高级 Agent | Multi-Agent、Browser Use、Agentic Workflow |
| **Phase 5** | 工程化专题 | Evals、Guardrails、Observability、生产部署 |
| **Phase 6** | 综合项目 | 从零构建完整 Agent 产品 |

## 📁 项目结构

```
agent-learning/
├── docs/                    # 学习笔记和总结文档
│   ├── phase-0/
│   ├── phase-1/
│   └── ...
├── exercises/               # 各阶段练习代码
│   ├── phase-1/
│   ├── phase-2/
│   └── ...
├── src/                     # 最终综合项目代码
├── openspec/                # 课程规划（OpenSpec artifacts）
│   ├── changes/
│   └── specs/
├── LICENSE
└── README.md
```

## 🚀 快速开始

### 前置要求

- Node.js >= 18
- TypeScript
- OpenAI 或 Anthropic API Key

### 环境配置

1. 克隆项目
```bash
git clone <your-repo-url>
cd agent-learning
```

2. 安装依赖
```bash
npm install
```

3. 配置环境变量
```bash
cp .env.example .env
# 编辑 .env 文件，填入你的 API Key
```

## 📖 学习流程

每个学习单元采用五步法：

```
📖 阅读 → ❓ 问答 → 🔨 实战 → ✅ 验收 → 📝 总结
```

1. **阅读学习**: 按照学习指南阅读推荐资源
2. **概念问答**: 回答概念验证问题
3. **实战练习**: 完成编码练习任务
4. **验收测试**: 代码审查 + 综合提问
5. **总结输出**: 整理学习笔记

## 🏷️ 技术标注说明

课程中的技术点会标注成熟度：

- **[推荐]** - 当前主流且效果好的技术
- **[经典]** - 原理重要，需掌握
- **[了解即可]** - 知道概念即可，不推荐工程使用
- **[已过时]** - 不应再使用的技术

## 📊 学习进度

查看当前学习进度：
```bash
openspec status --change agent-dev-learning-course
```

## 🤝 贡献

欢迎提交 Issue 和 PR 来改进这个学习项目！

## 📄 License

[MIT License](LICENSE)

---

> 🌟 **目标**: 从前端工程师转型为 AI Agent 开发工程师
