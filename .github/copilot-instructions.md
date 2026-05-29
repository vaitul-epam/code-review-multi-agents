# Code Review Agent - Copilot Instructions

This project is a multi-agent system for reviewing GitHub PRs, powered entirely by GitHub Copilot custom agents.

## Architecture
- **Agents** (`.github/agents/`): Copilot custom agents that collaborate to review PRs
  - `requirement-analyzer` — Fetches PR metadata, extracts story IDs, fetches user stories from Rally, summarizes requirements
  - `code-reviewer` — Delegates to requirement-analyzer first, then reviews code against requirements and quality criteria
- **Skills** (`src/skills/`): Markdown prompt files that provide domain expertise to agents
- **MCP Tools**: Uses `cai-mcp` for GitHub PR data and Rally user stories (no custom code needed)

## Multi-Agent Flow
```
User: "Review https://github.com/org/repo/pull/123"
  → code-reviewer agent
    → delegates to requirement-analyzer agent
      → fetches PR metadata (cai-mcp GitHub)
      → extracts story ID from PR title
      → fetches user story (cai-mcp Rally)
      → returns requirement summary
    → fetches PR file diffs (cai-mcp GitHub)
    → reviews code against requirements + quality skills
    → produces structured review report
```

## Conventions
- No CLI, no API keys — runs entirely through Copilot
- Skills are loaded by agents at review time for domain expertise
- Agents use cai-mcp tools for all external data (GitHub, Rally)
