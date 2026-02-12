---
name: cracked-dev
description: Spec-driven development workflow for AI agents shipping code with quality. Covers planning (epics → phases → tickets), execution (branch → verify → PR), and orchestration (sub-agent spawning, parallel streams, institutional memory).
homepage: https://github.com/regentoken/cracked-dev
metadata: {"openclaw":{"emoji":"🚀"}}
---

# Cracked Dev

Ship code fast, ship code right. Setup → Plan → Execute → Orchestrate.

---

## Part 0: Project Setup — Making Agents Effective

Most agents fail not because they're dumb, but because the project context is missing. Before you start executing tickets, set up these layers. This is the difference between agents that flail and agents that ship.

### 1. CLAUDE.md (Project Context File)

The single most important file in any agent-driven project. Every agent reads it first. Use the template at `templates/CLAUDE.md.template`.

Must contain:
- **Phase status table** — what's done, what's in progress, what's next
- **Architecture rules** — hard-won "DO NOT do X" constraints. e.g., "Don't add webpack config to Next.js 15+ (uses Turbopack)", "Never import server functions from client components"
- **Known issues & warnings** — accumulated mistakes with ⚠️ prefix so sub-agents don't repeat them
- **Commands** — exact build/test/lint/deploy commands. No guessing.
- **Doc index** — pointers to specs, stack rules, API docs
- **Last commit log** — what just shipped, on what branch, what status

### 2. TOOLS.md / Workspace Cheat Sheet

Everything a sub-agent would waste 5 minutes discovering on its own:
- Repo paths, deploy URLs, preview URLs
- API endpoints and auth patterns (headers, tokens)
- Git config (email, name, remote URLs)
- Environment variable locations (.env files, CI secrets)
- CLI tool paths and versions
- Database connection info, admin dashboards

### 3. Stack Rules Files

Framework-specific coding patterns that prevent agents from writing code that "looks right" but doesn't work with your stack:

```
docs/dev/
  ├── nextjs_rules.txt      # App Router patterns, server components
  ├── database_rules.txt     # ORM conventions, migration patterns
  └── api_conventions.txt    # Endpoint signatures, error handling
```

- Sub-agents load these during pre-flight before writing any code
- Most frameworks ship official AI/LLM rules files now — find them, include them
- Keep these practical: code patterns and examples, not philosophy

### 4. Spec Documents

The quality of your specs determines the quality of sub-agent output. Directly.

- **Bad spec**: "add a scoring system"
- **Good spec**: "create `src/scoring/record.ts` exporting `recordInteraction(platform: string, handle: string, action: string)` that computes a spam signal from interactions in the last 24h window, updates the user's composite score via `calculateComposite()`, and returns `{ score: number, signals: Signal[] }`"

Include: exact schema/types, function signatures, data flow, edge cases, and what to do when things go wrong. If a sub-agent has to ask you a question, the spec failed.

### 5. The Spawn Prompt

This is the single most impactful thing. A vague spawn = vague results.

Every spawn prompt must include:
- **Exact file paths** to read and modify
- **Exact branch name** to create from which base
- **Exact verification commands** to run before pushing
- **Scope boundaries** — "do NOT modify files outside X"
- **Read order** — "read CLAUDE.md → spec doc → stack rules"
- **What NOT to do** — based on known issues and past failures

Template this. See the spawn template in Part 3. The more specific you are, the less you debug later.

### 6. Institutional Memory

Every failure should be written down somewhere. This is what makes the 10th sub-agent dramatically better than the 1st.

- Add failures to CLAUDE.md Known Issues, or maintain a `docs/lessons-learned.md`
- Sub-agents read this during pre-flight and avoid repeating mistakes
- A catastrophic multi-commit revert spiral becomes a one-line warning that saves hours
- Include: what went wrong, why, and what to do instead

The pattern: agent fails → human or agent documents the failure → next agent reads the doc → next agent doesn't fail the same way. Compound this over weeks and your agents get shockingly reliable.

### Quick Setup Checklist

- [ ] `CLAUDE.md` created with phase status, architecture rules, commands, known issues
- [ ] `TOOLS.md` or equivalent with repo paths, URLs, env locations
- [ ] Stack rules files in `docs/dev/` for each framework in your stack
- [ ] Spec docs detailed enough for a sub-agent to execute without questions
- [ ] Spawn prompt template ready with scope boundaries and read order
- [ ] Known issues documented from every previous failure

Do this before spawning your first sub-agent. Skip it and you'll spend more time debugging agents than writing code.

---

## Part 1: Execution

The core loop. Every ticket follows this flow, no exceptions.

### Pre-Flight

Before writing ANY code:

1. Read `CLAUDE.md` in the project root — phase status, architecture rules, known issues, last commit log
2. Read the spec referenced by your ticket (usually in `docs/`)
3. Check **Last Commit Log** — know what just shipped and what broke
4. Check **Known Issues** — don't repeat someone else's mistake
5. Read any **stack rules** files (e.g., `docs/dev/*_rules.txt`) for framework-specific patterns

### Branch

```bash
git checkout <base-branch>
git pull origin <base-branch>
git checkout -b <type>/<scope>-<ticket-name>
```

**Types:** `feat` | `fix` | `refactor` | `docs` | `test` | `chore`

Examples: `feat/phase-2-auth-flow`, `fix/phase-2-login-redirect`, `refactor/api-helpers`

### Implement

- Only touch files in scope for your ticket
- Follow existing code patterns (check nearby files)
- Reference spec sections in comments where non-obvious
- If the spec is unclear, flag it — don't guess

### Verify

Run every check. No exceptions. No "it probably works."

```bash
# Configure these per project in CLAUDE.md
# Typical checks:
tsc --noEmit          # Type-check
npm run lint          # Lint
npm run build         # Production build
npm test              # Tests (if they exist)
```

Projects may have additional checks (database type-checking, contract compilation, etc.).
Document them in `CLAUDE.md` under Commands.

**If ANY check fails → fix it before proceeding.** Do not commit broken code.

### Commit

```bash
git add -A
git commit -m "type(scope): short description

- what changed
- why
- spec reference: docs/{spec}.md §{section}"
```

Keep commits atomic. One ticket = one commit (or a small focused series). Squash noise.

### Update CLAUDE.md

**Mandatory.** Before pushing, update the project's `CLAUDE.md`:

- **Last Commit Log** — hash, branch, what you did, status
- **Patterns That Work** — discovered something good? Add it
- **Known Issues** — hit a gotcha? Document it with ⚠️ so the next agent doesn't repeat it

This is how institutional memory gets built. The next agent reads CLAUDE.md first.

### Push + PR

```bash
git push origin <branch-name>

gh pr create \
  --base <base-branch> \
  --title "type(scope): ticket title" \
  --body-file templates/PR-BODY.md  # or inline
```

Use the PR template in `templates/PR-BODY.md.template`. Fill in all checklist items.

**Do NOT merge.** Create the PR, then stop. Merging is a human decision.

### Post-Merge (only when told to merge)

1. Verify deployment succeeds (preview/staging)
2. Verify any backend changes are live (database, APIs)
3. Smoke-test critical paths if applicable
4. Delete the feature branch

### Anti-Patterns

- ❌ Pushing directly to `main` or the base branch
- ❌ Skipping the build step ("tsc passed so it's fine")
- ❌ Modifying files outside your ticket scope
- ❌ Guessing when the spec is unclear — ask or flag
- ❌ Leaving CLAUDE.md un-updated
- ❌ Force-pushing shared branches
- ❌ Committing secrets, API keys, or .env files
- ❌ Creating a PR that depends on another un-merged PR (unless explicitly stacking)

---

## Part 2: Planning

How to break down work so agents can actually execute it.

### Epic → Phase → Ticket

Structure every project as:

```
Epic (the full vision)
  └── Phase 1 (shippable milestone)
        ├── Ticket 1.1 (atomic unit of work)
        ├── Ticket 1.2
        └── Ticket 1.3
  └── Phase 2
        ├── Ticket 2.1
        └── ...
```

**Epics** define the destination. They contain architecture decisions, trade-offs, and the full scope.

**Phases** are shippable milestones. Each phase should be deployable independently. Use MoSCoW to scope:
- **Must** — phase isn't done without these
- **Should** — high value, include if time allows
- **Could** — nice to have
- **Won't** — explicitly out of scope (important to list)

**Tickets** are the atomic unit. One ticket = one branch = one PR. A ticket must be:
- Completable by a single agent in a single session
- Verifiable (clear "done" criteria)
- Scoped to specific files

### Writing Specs Agents Can Execute

A good ticket spec includes:

```markdown
### Ticket N: {Name}
**Branch**: `feat/{phase}-{name}`
**Spec section**: §{X.Y} in docs/{spec}.md
**Scope**:
- Exactly what to create/modify
- File paths where possible
**Files touched**: list of files
**Verify**: specific commands to run
**Depends on**: Ticket {N} (or "Nothing")
```

Bad specs say "implement the auth system." Good specs say "create `src/auth/login.ts` that exports a `login(email, password)` function per §3.2 of the auth spec."

### Dependency Graphs

Map ticket dependencies before execution. Identify parallelism.

```
#1 (schema) ──────────────────────────────→ merge
    │
    ├── #2 (helpers) ──→ #3 (core) ───────→ merge
    │                       │
    │                       ├── #4 (api) ──→ merge
    │                       ├── #5 (cron) ─→ merge
    │                       │
    ├── #6 (util) ──────────┤
    │                       │
    └───────────────────────┴── #7 (integration) → merge
```

Rules:
- Tickets with no shared dependencies can run in parallel
- Integration tickets (connecting subsystems) go last
- Schema/foundation tickets go first — they unblock everything

### Phase Tracker

Use the template at `templates/PHASE-TRACKER.md.template` for every phase.

Track: ticket status, dependency graph, execution log, blockers, and retrospective notes. This is the single source of truth for phase progress.

---

## Part 3: Orchestration

Coordinating multiple agents working on the same codebase.

### Sub-Agent Spawn Template

When spawning an agent for a ticket, give it exactly this structure:

```
Execute Ticket {N} ({Name}) for {Project} {Phase}.

Working directory: {path}
Branch: {branch-name} (create from {base-branch})

1. Read CLAUDE.md for project context
2. Read {spec-file} §{section} for the exact requirements
3. Read stack rules if applicable: docs/dev/*_rules.txt
4. Implement ONLY what's in scope: {file list}
5. Run verification: {commands}
6. Update CLAUDE.md Last Commit Log
7. Commit and push
8. Create PR into {base-branch} using gh pr create

Do NOT merge the PR.
Do NOT modify files outside: {scoped file list} and CLAUDE.md.
```

Be explicit. Agents do exactly what you tell them. Ambiguity creates scope creep.

### Claude Code CLI for Ticket Execution

For well-scoped tickets with clear file boundaries, use Claude Code CLI with `--dangerously-skip-permissions` to avoid interactive confirmation prompts.

**⚠️ Only use this flag when:**
- Ticket scope is explicitly defined (exact files to create/modify)
- Working in a feature branch (never on main/dev directly)
- The ticket spec is detailed enough that no clarification is needed
- You trust the agent won't need to reach outside the defined scope

**Spawn Pattern (background, no prompts):**

```bash
cd /path/to/project && claude --dangerously-skip-permissions -p "
Execute Ticket {N}: {Name}

1. Read CLAUDE.md for project context
2. Read {spec-file} for requirements
3. Create/modify ONLY these files:
   - {file1}
   - {file2}
4. Run: {verification-commands}
5. Commit with message: 'type(scope): description'
6. Push to origin/{branch}

Do NOT modify files outside scope.
When done, run: openclaw gateway wake --text 'Done: {summary}' --mode now
"
```

**Key flags:**
- `--dangerously-skip-permissions` — bypasses file creation/edit confirmations
- `-p` / `--print` — non-interactive mode, prints output and exits
- Combined: agent runs autonomously, writes files, exits when done

**From OpenClaw (orchestrating Claude Code):**

```bash
exec pty:true workdir:/path/to/project background:true command:"claude --dangerously-skip-permissions -p 'your prompt here'"
```

**When NOT to use `--dangerously-skip-permissions`:**
- Exploratory work where scope may expand
- Tickets that might need human judgment mid-execution
- Any work touching production configs, secrets, or deploy scripts
- First-time work on unfamiliar codebases

**Fallback: `--permission-mode acceptEdits`**

If `--dangerously-skip-permissions` feels too risky, use `--permission-mode acceptEdits` as a safer fallback:

```bash
claude --permission-mode acceptEdits -p "your prompt"
```

This auto-approves file edits but still prompts for bash commands — useful when:
- Ticket only writes/modifies code (no shell commands needed)
- You want guardrails on potentially destructive operations
- Working on sensitive parts of the codebase

**Permission mode options:**
| Mode | File Edits | Bash Commands | Use Case |
|------|-----------|---------------|----------|
| `default` | Ask | Ask | Interactive work |
| `acceptEdits` | Auto ✅ | Ask | Code-only tickets (fallback) |
| `bypassPermissions` | Auto ✅ | Auto ✅ | Well-scoped tickets (primary) |
| `plan` | Show only | Show only | Review before execute |

**Recommended escalation:**
1. Try `--permission-mode acceptEdits` first for code-focused tickets
2. Escalate to `--dangerously-skip-permissions` only when bash automation is needed AND scope is locked

### Parallel Stream Management

**Max 2 concurrent sub-agents** on the same repo. More than that and you get merge conflicts, race conditions on CLAUDE.md, and chaos.

Track active streams:

```markdown
| Stream | Ticket | Branch | Agent | Status |
|--------|--------|--------|-------|--------|
| A      | #2     | feat/phase-1-helpers | sub-agent-1 | 🔨 Working |
| B      | #5     | feat/phase-1-utils   | sub-agent-2 | 🔨 Working |
```

Rules:
- Never assign two agents to tickets that touch the same files
- Stagger launches — let the first agent commit before spawning the second on a dependent ticket
- If agents need each other's output, serialize them

### CLAUDE.md as Institutional Memory

`CLAUDE.md` is the entry point for every agent. It must contain:

1. **Project overview** — what this is, what stack it uses
2. **Phase status table** — what's done, what's next
3. **Documentation index** — where to find specs
4. **Architecture rules** — hard constraints (things that break if violated)
5. **Commands** — how to build, test, lint, deploy
6. **Known issues** — gotchas with ⚠️ prefix
7. **Last commit log** — what just shipped

Use the template at `templates/CLAUDE.md.template` to bootstrap a new project.

Every agent reads CLAUDE.md first. Every agent updates it before pushing. This is how knowledge transfers between sessions and agents without humans repeating themselves.

### Stack Rules Files

For framework-specific patterns (e.g., database conventions, API design rules, component patterns), create dedicated rules files:

```
docs/dev/
  ├── database_rules.txt
  ├── api_conventions.txt
  └── component_patterns.txt
```

These get referenced in CLAUDE.md's documentation index. Agents read them during pre-flight. Keep them focused and practical — coding patterns, not philosophy.

### Progress Reporting

After each ticket completes, report to the human:

```
✅ Ticket #N ({name}) — PR #{pr-number}
- Branch: {branch}
- Verification: tsc ✅ lint ✅ build ✅
- Files changed: {count}
- Ready for review

Next up: Ticket #M ({name}) — {dependency status}
```

Don't spam updates. Report on completion, report on blockers, stay quiet while working.

### Rollback Plans

If something breaks after merging:

1. **Revert the PR** on GitHub (creates a revert commit on the base branch)
2. **Database changes**: Additive changes (new tables/columns) can stay. Destructive changes need a migration revert.
3. **Redeploy** if backend functions were affected
4. **Never force-push** the base branch
5. **Document the failure** in CLAUDE.md Known Issues

---

## Branch Strategy Reference

```
main (production)
  └── dev (staging / preview deploys)
        └── feat/phase-1-auth (one branch per ticket)
        └── fix/phase-1-redirect
        └── refactor/api-helpers
```

- All work happens on feature branches created from the base branch
- Every feature branch targets the base branch via PR
- Base branch auto-deploys to staging/preview
- Base → main happens manually when ready for production
- Never push directly to `dev` or `main`

## Commit Convention Reference

```
type(scope): short description

- detail 1
- detail 2
- references docs/{spec}.md §{section}
```

**Types:** `feat` `fix` `docs` `refactor` `test` `chore`
**Scope:** phase name, feature area, or module name
