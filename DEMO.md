# Demo Guide: Multi-Agent Concepts

This document explains each concept demonstrated in this project.

---

## 1. Agent

**What**: A Copilot custom agent defined by a markdown file in `.github/agents/`. It gives Copilot a specialized persona with specific instructions and capabilities.

**In this project**:
- `requirement-analyzer` — Fetches PR metadata, extracts story IDs, retrieves user stories from Rally, summarizes requirements
- `code-reviewer` — Delegates to requirement-analyzer, then reviews code against requirements and quality criteria

**Key pattern**: Each agent has a clear, focused responsibility defined in its markdown file.

---

## 2. Multi-Agent Delegation

**What**: One agent invokes another agent as a subagent to handle a specific part of the workflow. This demonstrates separation of concerns and agent collaboration.

**In this project**:
- The `code-reviewer` agent delegates to `requirement-analyzer` before performing its review
- The requirement summary from agent 1 becomes context for agent 2's code review

**Key pattern**: The code-reviewer's instructions say "First, delegate to the requirement-analyzer agent." Copilot handles the inter-agent communication automatically.

---

## 3. Skill

**What**: A markdown file loaded at review time as domain expertise. Skills provide detailed criteria without being hardcoded into agent instructions.

**In this project** (`src/skills/`):
- `code-review-skill.md` — Security, bugs, performance focus areas
- `readability-skill.md` — Naming, complexity, clarity criteria
- `maintainability-skill.md` — Coupling, DRY, scalability concerns
- `test-review-skill.md` — Coverage gaps, test quality evaluation

**Key pattern**: Skills are referenced in agent files and loaded on demand. You can modify skills without changing agent definitions.

---

## 4. MCP (Model Context Protocol)

**What**: External tools that agents can call to fetch data from services like GitHub and Rally. Provided by the cai-mcp server configured in VS Code.

**In this project**:
- `mcp_cai-mcp_getGithubPullRequest` — Fetches PR metadata
- `mcp_cai-mcp_getGithubPullRequestFiles` — Fetches changed files and diffs
- `mcp_cai-mcp_getRallyStory` — Fetches user story details from Rally

**Key pattern**: Agents call MCP tools directly — no custom code or abstraction needed. The MCP server handles authentication and API calls.

---

## Architecture Flow

```
User: "Review https://github.com/org/repo/pull/123"
    │
    ▼
code-reviewer agent
    │
    ├── Delegates to requirement-analyzer agent
    │   ├── Fetches PR metadata (cai-mcp GitHub)
    │   ├── Extracts story ID from PR title
    │   ├── Fetches user story (cai-mcp Rally)
    │   └── Returns requirement summary
    │
    ├── Fetches PR file diffs (cai-mcp GitHub)
    │
    ├── Loads review skills
    │   ├── code-review-skill.md
    │   ├── readability-skill.md
    │   ├── maintainability-skill.md
    │   └── test-review-skill.md
    │
    └── Produces structured review report
        ├── Requirement alignment
        ├── Findings by severity
        └── Overall assessment
```
