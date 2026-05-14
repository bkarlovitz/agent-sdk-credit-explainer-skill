# Policy details

Source of truth for amounts, eligibility, and mechanics. Mirrors Anthropic's support article "Use the Claude Agent SDK with your Claude plan" (support.claude.com article 15036540), captured mid-May 2026.

## Effective date

**June 15, 2026.** Before that date, Agent SDK and `claude -p` usage continues to count against subscription usage limits as it does today.

## Eligibility

Available on **Pro, Max, Team, and Enterprise** plans.

Not available to:
- **Claude Developer Platform accounts using an API key.** They keep pay-as-you-go billing and receive no credit. Nothing changes for them.
- **Members of seat-based Enterprise plans on Standard seats.** Only Premium seats on seat-based Enterprise plans are eligible.

## Monthly credit amounts

| Plan | Monthly Agent SDK credit |
| --- | --- |
| Pro | $20 |
| Max 5x | $100 |
| Max 20x | $200 |
| Team — Standard seats | $20 per user |
| Team — Premium seats | $100 per user |
| Enterprise — usage-based | $20 per user |
| Enterprise — seat-based Premium seats | $200 per user |
| Enterprise — seat-based Standard seats | Not eligible |

Notable: the credit is **denominated in dollars at standard API rates**, not in tokens or sessions. So $20 buys whatever $20 of API usage would buy at list price.

## What the credit covers

The Agent SDK monthly credit applies to:

- Claude Agent SDK usage in your own projects (Python or TypeScript)
- The `claude -p` command in Claude Code (non-interactive mode)
- The Claude Code GitHub Actions integration
- Third-party apps that authenticate with your Claude subscription through the Agent SDK

## What the credit does NOT cover

The credit does not apply to:

- **Interactive Claude Code** in the terminal or IDE (this still draws from your subscription's usage limits)
- **Claude conversations** on the web, desktop, or mobile apps
- **Claude Cowork**
- Other features that draw from extra usage

## How the credit works

- **Per-user, not pooled.** Credits belong to individual accounts. They can't be shared, transferred, or pooled across teammates.
- **Refreshes monthly.** Resets at the start of each billing cycle.
- **Does not roll over.** Unused credit at the end of the cycle is forfeited.
- **One-time opt-in.** You claim your credit through your Claude account once. After that, it refreshes automatically each cycle.
- **Drains first.** Agent SDK usage draws from this monthly credit before any other source.

## What happens when the credit runs out

- If **extra usage** (overage billing) is enabled on the account, additional Agent SDK usage flows to extra usage at **standard API rates**.
- If extra usage is **not** enabled, Agent SDK requests **stop** (pause / fail) until the next monthly credit refresh. They do not silently fall back to consuming your subscription's interactive usage limits.

## What stays the same

- **Subscription usage limits.** Plan usage limits themselves haven't changed as part of this update.
- **Interactive Claude Code.** Terminal/IDE Claude Code continues to draw from subscription usage limits exactly as before.
- **Claude chat.** Web, desktop, and mobile chat continue to use subscription usage limits.
- **API key users.** Agent SDK usage with a Claude Developer Platform API key continues as pay-as-you-go. No credit, no change.

## For Team and Enterprise admins

- **Credits are per-user.** Each eligible user on the team claims their own credit. No pooling, transferring, or organizational sharing.
- **Sized for individual experimentation.** Anthropic explicitly steers teams running shared production automation toward the Claude Developer Platform with an API key for predictable pay-as-you-go billing, rather than trying to run production off pooled subscription credits.
- **Admin action required: none right now.** Eligible users will receive an email with claim instructions before June 15, 2026.

## How to opt in

According to Anthropic, eligible users receive an email with details and instructions to claim their credit before June 15, 2026. The claim is a one-time action through the user's Claude account; subsequent months refresh automatically.

## Quick reference for common user questions

- *"Do I have to do anything?"* — Yes, claim the credit once when prompted. Otherwise the refresh mechanism doesn't start.
- *"Will my Claude Code in the terminal still work the same?"* — Yes. Interactive Claude Code is unchanged. Only non-interactive paths move.
- *"Does Claude Code GitHub Actions still work?"* — Yes, but it now draws from the Agent SDK credit, not your subscription limits.
- *"Does this affect API key users?"* — No.
- *"Can my team pool the credit?"* — No.
- *"Does unused credit roll over?"* — No.
- *"What if I'm on an Enterprise Standard seat?"* — You don't get the credit. Programmatic Agent SDK use on subscription auth won't be subsidized for you under this policy.
