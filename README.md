# Claude Code Internals — Interactive Course Series

> An interactive visualization course on how Claude Code works under the hood.  
> Each chapter is a self-contained HTML file — open directly in any browser, no server needed.

## Chapters

| # | Topic | File | Status |
|---|-------|------|--------|
| 01 | **Context Engineering** — How Claude Code assembles the API request body | [01-context/index.html](01-context/index.html) | ✅ Ready |
| 02 | **Skills** — How SKILL.md files get injected into context | *(coming soon)* | 🚧 |
| 03 | **Subagents** — How Agent tool forks child processes and isolates context | *(coming soon)* | 🚧 |
| 04 | **Compact & Compression** — 6 compression mechanisms and when they fire | *(coming soon)* | 🚧 |
| 05 | **Prompt Cache** — How cache keys are computed and why cache hits happen | *(coming soon)* | 🚧 |
| 06 | **Tool Use Loop** — How the agent loop decides to continue or exit | *(coming soon)* | 🚧 |

## How to Use

Each chapter is a standalone interactive HTML page:
- **Click any block** in the canvas to see the real prompt content and source code
- **JSON panel** (right arrow `←`) shows the actual HTTP request body at each step
- **Step by step** — progress through how context is assembled, with real captured API call data

## Chapter 01: Context Engineering

**Question answered**: When you press Enter in Claude Code, how does your input become a POST request to `api.anthropic.com/v1/messages`?

Covers:
- The 8 assembly steps from `onSubmit` → `anthropic.beta.messages.create()`
- Real captured request: `system` array[3] + `tools` array[26] + `messages`
- Which parts are hardcoded vs loaded from files vs computed at runtime
- How `cache_control` markers are placed and why `cache_read` is so high

## Data Sources

All visualizations use **real captured API call data** from DeepGate logs, with session-specific values anonymized.
