## Plan: AI PR Review Team

Build a TypeScript multi-agent system that reviews GitHub PRs. The coordinator agent receives a PR URL, fetches PR data through an MCP abstraction layer (mock by default, real cai-mcp pluggable), delegates to Code Review and Test Review agents (OpenAI), and produces a `review-report.md`. Focus: demonstrating multi-agent architecture concepts (agents, subagents, skills, instructions, hooks, MCP integration). Favor simplicity, readability, and explainability over advanced features.

---

### Decisions

- **MCP**: Mock implementation by default (ships with sample PR data in `src/sample-data/sample-pr.json`). Real cai-mcp is optional/pluggable via interface (`MCP_MODE=real`). Demonstrates the concept through clean abstractions.
- **LLM**: OpenAI SDK, model from env var `OPENAI_MODEL` (default: `gpt-4o`). Never hardcode model name.
- **Target Repo**: No default — user provides PR URL, system parses org/repo/number. In mock mode, URL is optional.
- **Copilot**: Include `.github/copilot-instructions.md` + agent `.md` files
- **Excluded**: No database, auth, Docker, frontend, microservices
- **Offline-first**: Project must be fully runnable without GitHub access, MCP server, or internet (using mock data). Critical for demos.

---

### Steps

**Phase 1: Project Scaffolding**
1. `package.json`, `tsconfig.json`, `.env.example`, `.gitignore` — Deps: `openai`, `typescript`, `tsx`, `@types/node`

**Phase 2: Models & Interfaces**
2. `src/models/review-result.ts` — `PRInfo`, `FileChange`, `Finding`, `AgentResult`, `ReviewReport`

**Phase 3: MCP Abstraction Layer (Mock-first, Real Optional)**
3. `src/mcp/mcp-client.interface.ts` — `IMcpClient` interface
4. `src/mcp/mock-mcp-client.ts` — Default mock that reads from `src/sample-data/sample-pr.json`. Runs without external deps.
5. `src/mcp/cai-mcp-client.ts` — Optional real implementation (spawns cai-mcp via stdio)
6. `src/mcp/index.ts` — Factory: picks mock or real based on `MCP_MODE`
7. `src/utils/parse-pr-url.ts` — Regex parser for PR URLs
8. `src/sample-data/sample-pr.json` — Realistic sample PR data (metadata + 3-4 changed files with patches)

**Phase 4: Skills** (loaded at runtime as prompt context)
9. `src/skills/` — `code-review-skill.md`, `readability-skill.md`, `maintainability-skill.md`, `test-review-skill.md`

**Phase 5: Instructions** (loaded as system prompts)
10. `src/instructions/` — `coordinator-agent.md`, `code-review-agent.md`, `test-review-agent.md`, `summary-agent.md`

**Phase 6: Agents & Subagents**
11. `src/utils/llm.ts` — `callLLM(system, user)` OpenAI wrapper. Model from `process.env.OPENAI_MODEL` (default `gpt-4o`).
12. `src/utils/load-prompt.ts` — Reads .md files from disk
13. `src/subagents/readability-subagent.ts` — Loads skill, calls LLM, returns `Finding[]`
14. `src/subagents/maintainability-subagent.ts` — Same pattern
15. `src/agents/code-review-agent.ts` — Calls both subagents in parallel, merges findings
16. `src/agents/test-review-agent.ts` — Direct LLM call with test skill
17. `src/agents/summary-agent.ts` — Takes all findings, combines into clean markdown via LLM. Simple prompts, no advanced ranking or scoring.
18. `src/agents/coordinator-agent.ts` — Orchestrates full flow. If PR has too many files, reviews only first N and adds a warning.

**Phase 7: Hooks**
19. `src/hooks/before-review.ts` — Validates PR data exists, diff non-empty
20. `src/hooks/after-review.ts` — Saves `review-report.md`, prints summary

**Phase 8: Entry Point**
21. `src/index.ts` — CLI: reads PR URL from args (optional in mock mode), runs coordinator

**Phase 9: Copilot Native Files**
22. `.github/copilot-instructions.md` + `.github/agents/code-reviewer.md`

**Phase 10: Documentation**
23. `README.md` — How to run, architecture overview, concepts demonstrated
24. `DEMO.md` — Explains each concept (Agent, Subagent, Skill, Instruction, Hook) and how this project demonstrates them. For course presentations.
25. `docs/architecture.md` — System overview, agent responsibilities, communication flow, MCP approach, Mermaid diagram

---

### Key Architecture

```
User: npx tsx src/index.ts [https://github.com/org/repo/pull/123]
  → Coordinator Agent
    → before-review hook (validate)
    → MCP Client (mock or real via IMcpClient interface)
    → [parallel] Code Review Agent → [parallel] Readability + Maintainability Subagents
    → [parallel] Test Review Agent
    → Summary Agent (combines all)
    → after-review hook (save report)
  → review-report.md
```

---

### MCP Integration

Two implementations behind `IMcpClient`:
- **Mock (default)**: Sample PR data. Runs with just `OPENAI_API_KEY`. No server needed.
- **Real (optional)**: Spawns cai-mcp binary, calls `github-pulls-get` + `github-pulls-get-files`. Set `MCP_MODE=real`.

---

### Verification

1. `npx tsx src/index.ts` — full flow with mock data (no URL needed, no internet needed)
2. `MCP_MODE=real npx tsx src/index.ts <url>` — real PR (requires GitHub access)
3. `review-report.md` generated correctly
4. `npx tsc --noEmit` — compiles clean
5. Missing `OPENAI_API_KEY` → clear error message
6. Large PR (many files) → reviews first N files + warning in report

---

### Further Considerations

1. **Large PRs** — If a PR contains too many changed files, review only the first N files and display a warning in the report. Keep implementation simple.
2. **Structured output** — Use OpenAI's `response_format: { type: "json_object" }` for agents returning Finding[]
3. **Model config** — Always read from `process.env.OPENAI_MODEL`, never hardcode
4. **Summary Agent** — Keep as AI agent (demonstrates multi-agent architecture) but use simple prompts. No advanced ranking or severity scoring. Just combine findings into clean markdown.
