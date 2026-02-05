# cracked-dev

Spec-driven development workflow for AI agents shipping code with quality.

**Branch → Verify → PR → Repeat.**

## What This Is

A structured workflow skill for AI coding agents (Claude, Codex, etc.) that enforces discipline across the full development lifecycle:

- **Project Setup** — Bootstrap the context that makes agents effective: CLAUDE.md, stack rules, specs, spawn templates, and institutional memory.
- **Planning** — Break epics into phases into tickets. Map dependencies. Write specs that agents can actually execute.
- **Execution** — Branch-per-ticket git flow with mandatory verification (typecheck, lint, build) before every PR.
- **Orchestration** — Spawn sub-agents for parallel work. Track streams. Use CLAUDE.md as institutional memory so agents don't repeat each other's mistakes.

## Who It's For

AI agents shipping code via sub-agents. Specifically:

- AI assistants executing development tickets from specs
- Orchestrator agents coordinating multiple coding sub-agents
- Teams using AI agents for parallel feature development
- Anyone who wants a repeatable, quality-enforced dev workflow for AI-assisted coding

## Quick Start

### 1. Install the skill

Copy the `SKILL.md` file into your agent's skill directory, or reference it directly.

### 2. Set up project context (Part 0)

Before anything else, create the context files that make agents effective:
- `CLAUDE.md` in project root (use `templates/CLAUDE.md.template`)
- `TOOLS.md` with repo paths, URLs, env locations
- Stack rules in `docs/dev/` for your frameworks
- Detailed spec docs for every feature

See SKILL.md Part 0 for the full setup guide and checklist.

### 3. Bootstrap your project

Copy `templates/CLAUDE.md.template` into your project root as `CLAUDE.md`. Fill in:
- Project overview and stack
- Phase status table
- Architecture rules
- Build/lint/test commands
- Documentation index

### 4. Plan your work

Use `templates/PHASE-TRACKER.md.template` to create a tracker for each phase. Break work into tickets with:
- Clear scope (specific files to touch)
- Explicit dependencies
- Verification commands

### 5. Execute

Point your agent at a ticket. The skill enforces:
1. Read CLAUDE.md first (pre-flight)
2. Create a feature branch
3. Implement only in-scope changes
4. Run all verification checks
5. Update CLAUDE.md with what happened
6. Push and create a PR (don't merge)

### 6. Orchestrate (optional)

For multi-agent work, use the sub-agent spawn template in SKILL.md Part 3. Max 2 concurrent agents per repo. Track streams. Report progress.

## Templates

| Template | Purpose |
|----------|---------|
| `templates/CLAUDE.md.template` | Starter CLAUDE.md for any project |
| `templates/PHASE-TRACKER.md.template` | Phase tracker with ticket table and dependency graph |
| `templates/PR-BODY.md.template` | PR description with verification checklist |

## Stack Rules

The skill is stack-agnostic. For framework-specific patterns, create rules files in your project:

```
docs/dev/
  ├── react_rules.txt
  ├── database_rules.txt
  └── api_conventions.txt
```

Reference these in your CLAUDE.md documentation index. Agents read them during pre-flight.

## Philosophy

- **Opinionated over flexible.** The workflow is fixed. What varies is your stack, your specs, and your verification commands.
- **Institutional memory over tribal knowledge.** CLAUDE.md is the single source of truth. Every agent reads it, every agent updates it.
- **Verification over trust.** Every PR must pass typecheck + lint + build. No exceptions.
- **Atomic over monolithic.** One ticket = one branch = one PR. Small, reviewable, revertable.
- **Explicit over clever.** Specs tell agents exactly which files to touch and which commands to run. Ambiguity creates bugs.

## License

MIT
