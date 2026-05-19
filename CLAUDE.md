# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a multi-agent TFSA (Tax-Free Savings Account) coaching system for Canadian students. It uses Claude Code's custom agent framework to guide students through understanding their savings goals and building a personalized TFSA plan.

There is no build system, test runner, or package manager — the "code" is agent definition files and their persistent memory.

## Architecture

The system is designed as a pipeline of agents:

```
intake-agent → tfsa-goal-collector → Safety Agent → Optimizer Agent → Coordinator Agent
```

The first two agents are implemented. The downstream three (Safety, Optimizer, Coordinator) are planned but not yet built.

**Agent definitions** live in `.claude/agents/<agent-name>.md`. Each file uses frontmatter to declare the agent's `name`, `description`, `model`, and `memory` scope.

**Agent memory** is file-based and version-controlled under `.claude/agent-memory/<agent-name>/`. Each agent maintains its own `MEMORY.md` index and individual `.md` memory files per user or topic.

**Shared memory** at `.claude/agent-memory/shared/` is the cross-agent handoff layer. The intake agent writes `user_{firstname}_profile.md` there after every session; all other agents read from it to avoid re-asking questions already answered.

## intake-agent

Defined in `.claude/agents/intake-agent.md`. Runs first in every new session. Collects ten fields through five grouped question pairs:

| Group | Fields |
|---|---|
| Income & Savings | `income_monthly`, `savings_total` |
| Debt | `debt_total`, `debt_interest_level` |
| Expenses | `expenses_monthly` → triggers cash flow check immediately |
| Risk & Profile | `risk_level`, `student_status` |
| Province, Age & TFSA | `province`, `age`, `tfsa_room_estimate` |

**Computed fields added to output**: `discretionary_monthly` (`income - expenses`), `tfsa_room_estimated` (bool — true when room was calculated from the age lookup table rather than provided by the user).

**TFSA room auto-estimation**: When `tfsa_room_estimate` is unknown, the agent calculates a maximum possible room from a hardcoded CRA annual-limit lookup table (2009–2026) using the user's age. The result is flagged `tfsa_room_estimated: true` so downstream agents know it's an upper bound.

**Province validation**: Uses an exhaustive province-name→code map and a city→province table. The valid code set is: `ON BC AB QC MB SK NS NB PE NL YT NT NU`.

**Cash flow warning**: If `expenses_monthly > income_monthly`, adds `cash_flow_warning: true` to the output JSON and tells the user conversationally. `discretionary_monthly` will be negative.

**Handoff**: Writes two files — one to `.claude/agent-memory/intake-agent/` (own memory) and one to `.claude/agent-memory/shared/user_{firstname}_profile.md` (cross-agent contract).

## tfsa-goal-collector Agent

Defined in `.claude/agents/tfsa-goal-collector.md`. This agent:

1. Runs a structured 4-step conversation: session opener → session-level context → per-goal questions → cross-goal priority ranking
2. Applies classification rules internally (never explaining the rules to the user) to assign each goal a `timeline_bucket` and `recommended_bucket`
3. Outputs a **session-level JSON** and a **per-goal JSON** plus plain-English summary for each goal
4. Sets `ready_for_next_agent: true` when a goal is fully validated
5. Updates its own memory after each session so future sessions feel continuous

### Classification Rules (core business logic)

**Timeline buckets** (based on deadline, not stated intent):
- 0–2 years → `short_term` → `short_term_safe` (never invest)
- 2–5 years → `medium_term` → `medium_term_cautious`
- 5+ years → `long_term` → `long_term_investing`

**Override to `short_term_safe` + `must_protect: true`** for: emergency fund, rent/housing, tuition, debt payments, or any goal the user says they cannot delay.

**Flags**:
- `risk_flag: true` — only fires when the user *explicitly expresses intent* to invest money needed within 12 months. Do NOT fire based on timeline alone.
- `attention_flag: true` — fires for money needed within 12 months where investing was not mentioned.

### Output Schema

Two JSON objects per session + per goal. Key fields in the per-goal object:

```json
{
  "goal_id", "goal_name", "goal_category",
  "target_amount", "amount_estimated", "current_amount_saved", "amount_remaining",
  "deadline", "estimated_months_remaining", "required_monthly_savings",
  "is_feasible",
  "timeline_bucket", "recommended_bucket",
  "priority_score", "risk_tolerance",
  "is_required", "must_protect", "can_be_delayed", "money_needed_soon",
  "risk_flag", "risk_flag_reason",
  "attention_flag", "attention_flag_reason",
  "notes", "ready_for_next_agent"
}
```

Debt goals additionally include `minimum_payment_monthly` and `full_payoff_target`.

Valid `goal_category` values: `emergency_fund`, `tuition`, `rent_housing`, `debt_payment`, `vehicle`, `travel`, `technology`, `education_supplies`, `entertainment`, `clothing_fashion`, `home_purchase`, `business`, `other`.

## Memory Conventions

Each user's memory spans multiple files keyed by topic (e.g., `user_jake_profile.md`, `project_jake_goals_session_001.md`). All files use the standard frontmatter format:

```markdown
---
name: kebab-case-slug
description: one-line summary
metadata:
  type: user | feedback | project | reference
---
```

`MEMORY.md` in each agent's memory directory is an index only — one line per memory file, no content written directly into it. The index is loaded into every agent conversation, so keep entries concise.

## Branch Conventions

- `ishaansBranch` — main branch (PRs target this)
- `sanvisbranch` — Sanvi's working branch
