# AI PR Review Team

A multi-agent system that reviews GitHub Pull Requests using Copilot custom agents. No CLI, no API keys — runs entirely inside VS Code with Copilot.

## How to Use

1. Open this project in VS Code with GitHub Copilot enabled
2. Open Copilot Chat and select the **code-reviewer** agent from the dropdown
3. Paste a PR URL:

```
Review https://github.com/org/repo/pull/123
```

That's it. The agent will:
- Delegate to **requirement-analyzer** to understand the PR's purpose (fetches user story from Rally)
- Fetch the PR's file diffs
- Review code against requirements + quality criteria (security, readability, maintainability, testing)
- Produce a structured review report

## Architecture

```
User: "Review <PR URL>"
  → code-reviewer agent
    → delegates to requirement-analyzer agent
    │   → fetches PR metadata (cai-mcp)
    │   → extracts story ID from PR title
    │   → fetches user story from Rally (cai-mcp)
    │   → returns requirement summary
    → fetches PR file diffs (cai-mcp)
    → loads review skills for detailed criteria
    → reviews code against requirements + quality
    → produces structured review report
```

## Project Structure

```
.github/
├── agents/
│   ├── code-reviewer.md         # Main review agent (delegates to requirement-analyzer)
│   └── requirement-analyzer.md  # Fetches PR + user story, summarizes requirements
├── copilot-instructions.md      # Project-wide Copilot instructions
src/
└── skills/                      # Domain expertise loaded by agents
    ├── code-review-skill.md     # Security, bugs, performance
    ├── readability-skill.md     # Naming, complexity, clarity
    ├── maintainability-skill.md # Coupling, DRY, scalability
    └── test-review-skill.md     # Coverage gaps, test quality
docs/
└── architecture.md              # Detailed architecture overview
```

## Concepts Demonstrated

- **Multi-Agent Delegation**: code-reviewer delegates to requirement-analyzer before reviewing
- **Skills**: Markdown files loaded at review time for domain expertise
- **MCP Integration**: Agents use cai-mcp tools for GitHub PR data and Rally user stories
- **No Infrastructure**: No CLI, no API keys, no build step — pure Copilot agents

## Prerequisites

- VS Code with GitHub Copilot
- cai-mcp configured for GitHub and Rally access
