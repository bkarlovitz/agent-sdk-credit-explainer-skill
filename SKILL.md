---
name: agent-sdk-credit-explainer
description: Explain Anthropic's June 15, 2026 change that moves Claude Agent SDK, claude -p, Claude Code GitHub Actions, and third-party Agent-SDK apps off Claude subscription usage limits and onto a separate monthly Agent SDK credit. Use whenever the user asks about this announcement, the ClaudeDevs X post 2054610152817619388, "the new Agent SDK credit", "the June 15 change", the OpenClaw / Hermes / third-party-agent reversal on Claude subscriptions, programmatic vs interactive use, the per-plan credit amounts (Pro / Max 5x / Max 20x / Team / Enterprise), or what happens when the credit runs out. Trigger even if the user just pastes the URL, or asks adjacent things like "is claude -p still free on my Max plan", "do Claude Code GitHub Actions still use my subscription", or "why are people upset about the Agent SDK credit". Use this skill before answering from memory — details are precise and easy to get wrong.
---

# Agent SDK Credit Explainer

A skill for explaining the June 15, 2026 Anthropic change that carves out Agent SDK / `claude -p` / GitHub Actions usage from Claude subscription limits into a separate monthly credit pool, and for fielding follow-up questions about it.

## When to use this skill

Trigger this skill when the user:

- Pastes or asks about the ClaudeDevs X post (status `2054610152817619388`)
- Asks anything about the "monthly Agent SDK credit", "$20 / $100 / $200 Agent SDK credit", or "programmatic credit"
- Asks whether `claude -p`, the Agent SDK, Claude Code GitHub Actions, or third-party Agent-SDK apps (OpenClaw, Hermes Agent, custom harnesses) still draw from their Claude Pro/Max/Team/Enterprise subscription
- Asks what changes for them specifically on June 15, 2026
- Asks about the OpenClaw/third-party-agent reversal or the broader history of Anthropic restricting programmatic use on subscriptions
- Asks how the credit interacts with extra/overage usage

The details are precise (credit amounts, what's covered, drain order, opt-in flow, what happens past the cap). Always load the relevant reference file before answering rather than relying on memory.

## How to use this skill

### Step 1: Lead with the one-sentence summary

Start the explanation with a single sentence that captures the change, then expand. The change in one sentence:

> Starting **June 15, 2026**, Agent SDK / `claude -p` / Claude Code GitHub Actions / third-party Agent-SDK apps stop counting against your Claude subscription's usage limits, and instead draw from a separate monthly Agent SDK credit ($20 on Pro, $100 on Max 5x and Premium Team seats, $200 on Max 20x and Premium Enterprise seats) that you opt into once and that refreshes each billing cycle but does not roll over.

### Step 2: Pull the post itself before paraphrasing

Read `references/source-post.md` so you quote the post accurately and don't drift. The post is short — quote it verbatim once at the top of the explanation, then explain.

### Step 3: Pull canonical policy details before answering specifics

For any question about amounts, eligibility, what's covered, opt-in mechanics, overage behavior, or admin behavior on Team/Enterprise, read `references/policy-details.md`. It mirrors Anthropic's support article and is the source of truth for this skill. Do **not** answer specific dollar-amount or mechanic questions from memory — load the file.

### Step 4: For "why are people upset" / "is this a downgrade" questions, load reaction context

If the user asks about reception, the OpenClaw reversal, criticisms, or framing as a "regression vs upgrade", read `references/community-reaction.md`. It captures the substantive points raised by power users and journalists without editorializing.

### Step 5: When the user gives their plan, give them a personalized answer

If you know the user's plan (from context or memory — e.g., "I'm on Max 20x", or memory indicates they run paid Claude tooling for clients), tailor the explanation:

- **Pro ($20/mo)** → $20 Agent SDK credit. Roughly enough for individual experimentation; will not cover heavy `claude -p` or third-party-agent workloads.
- **Max 5x ($100/mo)** → $100 Agent SDK credit.
- **Max 20x ($200/mo)** → $200 Agent SDK credit.
- **Team Standard seat** → $20 per user. **Team Premium seat** → $100 per user. Per-user, not pooled.
- **Enterprise usage-based** → $20 per user. **Enterprise seat-based Premium** → $200 per user. **Enterprise seat-based Standard** → not eligible.
- **API key on the Claude Developer Platform** → nothing changes; no credit.

Always note that credits are **per-user and don't pool** if the user is on Team or Enterprise.

### Step 6: Address the two questions almost everyone asks

These come up so often that you should usually proactively answer them if they fit the user's context:

1. **"Will my interactive Claude Code / chat usage be affected?"** No. Interactive use of Claude Code (terminal/IDE), Claude Cowork, and Claude chat (web/desktop/mobile) continues to draw from your subscription's normal usage limits, unchanged.
2. **"What happens when my Agent SDK credit runs out?"** If you have extra usage / overage billing enabled, Agent SDK calls keep working at standard API rates. If you don't, Agent SDK calls **pause until the next refresh** — they do not silently fall back to your subscription limits.

### Step 7: Stay grounded, don't editorialize

When the user asks "is this good or bad", give the structured trade-off (light users gain headroom, heavy `claude -p` users effectively pay API rates after the cap, third-party agents are unblocked but metered) rather than a verdict. Point to `references/community-reaction.md` for representative criticisms and to `references/policy-details.md` for the official framing — let the user form their own view.

## Anti-patterns to avoid

- **Don't conflate the Agent SDK credit with general subscription credit.** They're separate buckets. The new credit only covers programmatic Agent SDK paths.
- **Don't say "Claude Code is moving to API billing".** Only the non-interactive paths are (Agent SDK, `claude -p`, GitHub Actions, third-party Agent-SDK apps). Interactive Claude Code is unchanged.
- **Don't quote dollar amounts or "what's covered" lists from memory.** Load `references/policy-details.md` first.
- **Don't describe this as a "free bonus credit on top of your plan".** Anthropic frames it that way, but it replaces previously-included programmatic usage on the subscription. The reaction reference file covers why this framing is contested.
- **Don't speculate on whether this is a GPU-capacity move, a pricing move, or an anti-abuse move.** The skill is for explaining the announcement, not for theorizing.

## Reference files

- `references/source-post.md` — The ClaudeDevs post text and link, plus the immediately surrounding context.
- `references/policy-details.md` — Canonical details from Anthropic's support article: credit amounts by plan, what is and isn't covered, opt-in flow, drain order, overage behavior, admin notes for Team/Enterprise.
- `references/community-reaction.md` — Representative criticisms and framing concerns (regression vs upgrade, $200 erroneous API charge incident, OpenClaw reversal history) for use when the user asks about reception.
