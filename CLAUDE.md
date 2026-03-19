# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an AI Agent development learning course project for frontend engineers transitioning to AI development. The project uses TypeScript/Node.js and follows a structured learning path from basics to advanced Agent development.

## Tech Stack

- **Runtime**: Node.js >= 18
- **Language**: TypeScript (strict mode)
- **Package Manager**: pnpm (required, do not use npm or yarn)
- **Formatter**: Prettier
- **AI APIs**: OpenAI, Anthropic

## Project Structure

```
agent-learning/
├── docs/           # Learning notes and summaries (by phase)
├── exercises/      # Practice code (by phase)
├── src/            # Final capstone project code
├── openspec/       # Course planning (OpenSpec artifacts)
└── .agents/        # AI skills configuration
```

## Commands

```bash
# Install dependencies
pnpm install

# Run TypeScript file
pnpm exec ts-node <file.ts>

# Format code
pnpm exec prettier --write .

# Type check
pnpm exec tsc --noEmit
```

## Code Style

- Use TypeScript strict mode
- Prefer `const` over `let`, avoid `var`
- Use arrow functions for callbacks
- Use async/await over Promise chains
- No semicolons (Prettier config)
- Single quotes for strings
- 2-space indentation

## Commit Convention

Use Conventional Commits format:

- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation only
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `chore`: Maintenance tasks

Example: `feat(phase-1): add streaming chat implementation`

## Learning Course Structure

The course is organized into phases:

- **Phase 0**: Introduction - AI era positioning for frontend engineers
- **Phase 1**: Fundamentals - Prompt Engineering, LLM API, Function Calling
- **Phase 2**: Agent Core - Agent Loop, ReAct, Plan-and-Execute, Reflection
- **Phase 3**: Enhanced - Memory, Agentic RAG, MCP Protocol
- **Phase 4**: Advanced - Multi-Agent, Browser Use, Agentic Workflow
- **Phase 5**: Engineering - Evals, Guardrails, Observability
- **Phase 6**: Capstone Project

## Technology Maturity Labels

When discussing technologies, use these labels:

- **[Recommended]**: Current mainstream and effective
- **[Classic]**: Important to understand the principles
- **[FYI]**: Know the concept, not recommended for production
- **[Deprecated]**: Should not be used

## Environment Variables

Copy `.env.example` to `.env` and fill in your API keys:

- `OPENAI_API_KEY`: Your OpenAI API key
- `ANTHROPIC_API_KEY`: Your Anthropic API key
