---
name: binance-agent-launchpad
description: Design, scope, document, and package safe Binance-themed OpenClaw agents for public sharing, hackathons, proposal contests, or community demos. Use when someone wants to turn a Binance ecosystem idea into a practical OpenClaw project with a clear user problem, agent workflow, permission guardrails, demo plan, GitHub-ready repo structure, and social post copy. Especially useful for ideas in trading research, user support, operations, compliance, security monitoring, developer tools, or marketing automation.
---

# Binance Agent Launchpad

Turn a rough Binance-themed idea into a safe, public, demo-ready OpenClaw agent package.

## Quick Start

When invoked, do this in order:

1. Pick a concrete use case from [references/use-cases.md](./references/use-cases.md).
2. Fill the agent canvas in [references/agent-canvas.md](./references/agent-canvas.md).
3. Add guardrails from [references/guardrails.md](./references/guardrails.md).
4. Package the project using [references/deliverables.md](./references/deliverables.md).

If the user already has an idea, skip step 1 and pressure-test it instead of replacing it.

## Workflow

### 1. Narrow the problem

Avoid vague proposals like "trading AI assistant" or "Binance helper bot."

Force the project into this structure:

- User type
- Trigger
- Inputs
- Decision logic
- Output
- Success metric
- Failure mode

Good projects solve one repeated problem well. Favor:

- alerting and monitoring
- summarization and reporting
- task routing
- safe recommendations with human approval
- documentation and operations support

Be cautious with:

- autonomous trading
- anything that can move funds
- hidden scraping assumptions
- "AI will predict the market" claims

### 2. Make the agent feel real

The proposal should read like a product, not a slogan.

Always define:

- what starts the agent
- what data it reads
- what decisions it is allowed to make
- what requires confirmation
- what artifact it produces
- how a user knows it worked

Prefer an explicit event loop such as:

1. Poll an API, feed, document, or queue.
2. Detect a condition.
3. Produce a ranked summary, warning, report, or draft action.
4. Ask for confirmation before any risky next step.

### 3. Build in safety from the start

Use [references/guardrails.md](./references/guardrails.md) and default to the safest viable design.

Core rules:

- Start read-only unless the user explicitly needs write access.
- Never assume full account permission is acceptable.
- Separate analysis from execution.
- Require human confirmation for anything that could affect funds, credentials, account settings, production infra, or compliance posture.
- State the risk boundary plainly in the README and social post.

If the project would normally require live trading or sensitive keys, redesign it as:

- signal generation
- watchlist ranking
- anomaly detection
- dry-run execution
- post-trade analysis
- simulation or backtest support

### 4. Produce contest-grade deliverables

Use [references/deliverables.md](./references/deliverables.md).

The minimum output should include:

- project name
- one-paragraph value proposition
- agent workflow
- input and output definition
- permission model
- demo script
- GitHub repo structure
- short social post for Binance Square
- short social post for X
- submission checklist

If the user asks for a stronger entry, also include:

- 30-60 second video storyboard
- screenshot list
- architecture diagram in Mermaid
- judge-facing differentiation section

### 5. Align to judging criteria

When this skill is used for contests, always map outputs to four criteria:

- `Creativity`: show a non-generic agent loop and a clear product angle.
- `Practicality`: define real users, triggers, inputs, and measurable outcomes.
- `Uniqueness`: explain what makes this workflow different from a plain chatbot.
- `Social Reach`: provide post drafts and a multi-post cadence, not a one-shot post.

Before finalizing, include a short "criteria alignment" block:

- one line per criterion
- one proof artifact per criterion
- one risk note if evidence is still weak

### 6. Use deadline sprint mode

If the contest deadline is close, switch to sprint mode:

1. Lock one use case in under 30 minutes.
2. Produce one polished proposal and one demo storyboard.
3. Package a GitHub-ready repository structure.
4. Generate two social posts and one participation summary.
5. Add a "next 48h updates" plan to improve social reach before cutoff.

## Response Contract

Unless the user asks for something narrower, return results in this order:

1. `Project`
2. `Who It Helps`
3. `Problem`
4. `Agent Workflow`
5. `Guardrails`
6. `Demo Plan`
7. `Repo Structure`
8. `Social Posts`
9. `Submission Checklist`

## Selection Heuristics

Prefer ideas that are:

- easy to explain in 10 seconds
- useful without large datasets
- safe under read-only or low-risk permissions
- demoable with screenshots or logs
- relevant to Binance users or builders

Strong examples:

- incident and API monitor
- token listing and announcement digest
- support copilot with risk education
- portfolio review assistant with human approval
- compliance watchlist summarizer
- campaign operations copilot

Weak examples:

- guaranteed-profit bot
- fully autonomous trader with no confirmation
- anything that depends on hidden private data
- generic chatbot with no clear workflow

## Safety Rules

- Do not write instructions that bypass regulation, sanctions, platform controls, or permission boundaries.
- Do not present speculative returns as reliable outcomes.
- Do not recommend storing sensitive API keys in public repos.
- Do not suggest unsafe defaults just to make a demo look more impressive.

## Output Style

- Keep proposals concrete and builder-friendly.
- Use crisp product language, not hype.
- If helpful, use Mermaid for workflow diagrams.
- If the user wants a GitHub-ready package, write filenames and section headings that can be copied directly into a repo.
