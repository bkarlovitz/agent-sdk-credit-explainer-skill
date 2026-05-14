# Source post

**Author:** @ClaudeDevs (Anthropic's developer-relations account on X)
**URL:** https://x.com/ClaudeDevs/status/2054610152817619388
**Approximate date:** Mid-May 2026 (the announced effective date is June 15, 2026)

## Verbatim text of the post

> Starting June 15, paid Claude plans can claim a dedicated monthly credit for programmatic usage. The credit covers usage of:
> - Claude Agent SDK
> - claude -p
> - Claude Code GitHub Actions
> - Third-party apps built on the Agent SDK

## What each bullet means in plain terms

- **Claude Agent SDK** — Anthropic's Python and TypeScript SDK for building agentic apps on top of the same agent loop, tools, and context management that power Claude Code. Anyone building a custom agent against a Claude subscription uses this.
- **`claude -p`** — The non-interactive (one-shot) mode of the Claude Code CLI. You pipe in a prompt, Claude runs the agent loop until it exits, and the process terminates. Commonly used in scripts, CI jobs, cron, and "claude as a unix tool" pipelines.
- **Claude Code GitHub Actions** — The official GitHub Actions integration that runs Claude Code in CI on PRs, issues, etc.
- **Third-party apps built on the Agent SDK** — External tools (OpenClaw, Hermes Agent, various community harnesses) that authenticate with the user's Claude subscription via the Agent SDK rather than an API key.

## What the post does not say

The X post itself is short. It does not state:

- The credit amount per plan
- That this means programmatic usage no longer draws from subscription rate limits
- What happens when the credit is exhausted
- That it's opt-in
- That credits do not pool across teammates
- That credits do not roll over

All of those details live in the linked support article and are captured in `policy-details.md`. Read that file before answering questions about specifics.

## Related official source

The canonical companion article: **"Use the Claude Agent SDK with your Claude plan"** at `https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan`. The Claude Code docs page for the Agent SDK also links to this and notes the June 15, 2026 effective date.
