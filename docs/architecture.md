# Architecture Overview

## System Design

The AI PR Review Team is a multi-agent system built entirely with Copilot custom agents. No CLI, no API keys, no build step.

## Agent Responsibilities

| Agent | Role | Input | Output |
|-------|------|-------|--------|
| code-reviewer | Orchestrates review, analyzes code quality | PR URL | Structured review report |
| requirement-analyzer | Fetches PR + user story, summarizes requirements | PR URL (delegated) | Requirement summary |

## Communication Flow

```mermaid
graph TD
    USER[User pastes PR URL] --> CR[code-reviewer agent]
    CR --> RA[requirement-analyzer agent]
    RA --> GH1[cai-mcp: getGithubPullRequest]
    RA --> PARSE[Extract story ID from title]
    PARSE --> RALLY[cai-mcp: getRallyStory]
    RALLY --> REQ_SUMMARY[Requirement Summary]
    REQ_SUMMARY --> CR
    CR --> GH2[cai-mcp: getGithubPullRequestFiles]
    CR --> GH3[cai-mcp: getGithubPullRequestComments]
    CR --> SKILLS[Load review skills]
    SKILLS --> S1[code-review-skill.md]
    SKILLS --> S2[readability-skill.md]
    SKILLS --> S3[maintainability-skill.md]
    SKILLS --> S4[test-review-skill.md]
    CR --> REPORT[Structured Review Report]
```

## Multi-Agent Delegation

The code-reviewer agent delegates to the requirement-analyzer agent before performing its review. This demonstrates:

1. **Agent-to-agent delegation** — One agent invokes another as a subagent
2. **Separation of concerns** — Requirement analysis is isolated from code review
3. **Context passing** — The requirement summary flows into the code review as context

## Skills

Skills are markdown files in `src/skills/` that agents load for domain expertise:

- **code-review-skill.md** — Security vulnerabilities, bug risks, error handling, performance
- **readability-skill.md** — Naming, complexity, comments, consistency
- **maintainability-skill.md** — Coupling, DRY, scalability, testability
- **test-review-skill.md** — Coverage gaps, edge cases, assertion quality

## MCP Integration

Agents use cai-mcp tools directly (no custom abstraction needed):

- `mcp_cai-mcp_getGithubPullRequest` — PR metadata
- `mcp_cai-mcp_getGithubPullRequestFiles` — Changed files and diffs
- `mcp_cai-mcp_getGithubPullRequestComments` — Existing review comments
- `mcp_cai-mcp_getRallyStory` — User story details
- `mcp_cai-mcp_getRallyDefect` — Defect details
