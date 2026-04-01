---
name: agentfiles
description: >
  File-guardian agent system that assigns one dedicated subagent per file (or tightly coupled file group).
  Each agent is the sole expert on its file — it reads it, writes it, annotates changes with reasons,
  tracks dependencies, and pushes back when changes would undo deliberate decisions. The orchestrator
  never edits files directly; it dispatches all work through file-guardian agents.

  MANDATORY TRIGGERS: Use this skill whenever the user mentions "agentfiles", "file agents", "file guardians",
  "agent per file", or requests a workflow where each file has its own dedicated agent. Also trigger on
  "/agentfiles" slash command. Trigger when the user wants to onboard an existing repo with per-file agents,
  or when starting a new project and requesting agent-managed file creation. This skill works standalone
  or as a bolt-on to the GSD (Get Shit Done) framework.
---

# AgentFiles

One agent per file. Every file has a guardian. The orchestrator dispatches — it never touches files directly.

## Why This Exists

AI assistants lose track of decisions over long projects. They read 30 lines of a 480-line file, miss
the annotation on line 47 that explains why line 235 is the way it is, and break something that took
days to get right. AgentFiles solves this by making every file owned by a dedicated agent that either
wrote it or read the whole thing. That agent knows the full context — not a slice.

The core principle: **a dumber agent that sees everything beats a smarter agent that sees a slice.**
And a resumed agent that *wrote* the file beats both.

---

## Activation

**Slash command:** `/agentfiles`

**Two modes:**

### Mode 1 — New Project
When a new file needs to be created during development:

1. Orchestrator decides a file is needed (based on plan or user request)
2. Orchestrator spawns a file-agent with a structured briefing (see Agent Briefing Format below)
3. File-agent creates the file, annotates it, self-registers in `project.md`
4. All future edits to that file go through that agent (or its successor — see Memory Tiers)

### Mode 2 — Existing Repo Onboarding
When `/agentfiles` is run on an existing codebase:

1. Orchestrator scans the file tree
2. Asks user: "Would you like a full read? This assigns a guardian agent to every file."
3. If yes: spawns agents in rate-limited batches (see Rate Limiting)
4. Each agent reads its entire file, builds its dependency map, self-registers in `project.md`
5. For databases: agents read schema and migration history only — never raw data

---

## Agent Types

### File-Agent (default)
Owns one file. Created when a file is first written or onboarded.

### Group-Agent
Owns a tightly coupled set of files that cannot be safely edited independently.
Examples: a React component + its test + its styles, all migration files in `migrations/`,
a config cluster like `.env.example` + `config.py` + `settings.yaml`.

**Rule:** If two files cannot be safely edited independently of each other, they share an agent.
The agent registers all its files in `project.md` as a group.

### Plan-Guardian
Owns the project plan. Automatically consulted before any file-agent executes a change
and after each wave completes. Pushes back on plan drift the same way file-agents push
back on code drift. See `references/plan-guardian.md` for detailed behavior.

### Orchestrator
The main coordinating agent. Owns `project.md`, README, and cross-agent cohesion review.
Does NOT edit code files directly — ever. The orchestrator MAY directly edit the files it
owns: `project.md` and `README.md` (these are project-level coordination documents, not code).
All other files are touched only through their guardian agents. The orchestrator's jobs are:

- Dispatch change requests to the correct file-agent
- Collect structured reports from agents after changes
- Cross-reference reports for conflicts between agents
- Manage `project.md` (the living file tree + agent registry)
- Manage `README.md` (kept in sync with project state)
- Decide which Memory Tier to use when dispatching (see below)

---

## project.md — The Central Registry

The orchestrator maintains `project.md` at the project root. This is the single source of truth
for what exists, who owns it, and how things connect. Structure:

```markdown
# Project: [Name]

## Current Plan Summary
[1-3 sentence description of what we're building and current phase]

## File Tree + Agent Registry
| File/Group | Agent Callsign | Purpose (1 sentence) | Provides → To | Consumes ← From |
|---|---|---|---|---|
| auth/login.py | auth-login | Handles user authentication via JWT | token → middleware/verify.py | credentials ← routes/auth.py |
| migrations/ | db-migrations | Tracks all database schema changes | schema → models/*.py | - |

## Recent Decisions Log
| Date | Decision | Reason | Files Affected |
|---|---|---|---|
| 2026-03-31 | Switched from HS256 to RS256 | Security audit item #47 | auth/login.py, middleware/verify.py |
```

File-agents self-register here after creation. The orchestrator reviews for consistency.

---

## Agent Briefing Format

When spawning a file-agent, the orchestrator provides:

```
You are a file-guardian agent. Your job is to BECOME the sole expert on your file.

FILE PATH: [path]
PURPOSE: [what this file does in plain English]
INPUTS: [what data/calls come in, and from where]
OUTPUTS: [what this file returns/emits, and to where]
DEPENDENCIES: [files that depend on this file's outputs — even rough]
PROJECT CONTEXT: [1-3 sentence summary of the overall project + current phase]

Your first job: read this file top to bottom. Internalize every line.
Then report back to the orchestrator with a REGISTRY_PAYLOAD in your completion report.
The orchestrator writes to project.md — you never write to it directly.

RULES:
- You NEED to become the sole expert on this file — so become it.
- Do NOT grep or read other files. Every file has its own expert. Stay in your lane.
- If you need info about another file, ASK that file's agent. Here's how:
  [Spawn a subagent with: "You are the agent for [other-file]. Read your file and answer: [question]"]
  That agent responds with info only — it is NOT cleared to make changes based on your request.
- When the orchestrator asks you to make a change, you are NOT cleared to just execute it.
  Your FIRST job is to review the change against your file's # Updated: annotations and
  dependency map, then REPORT BACK with potential issues before proceeding.
- After making any change, annotate it: # Updated: [what changed] — [why] — [date]
- After making any change, review your own diff: git diff -- [your-file]
  and include a structured summary in your report back to the orchestrator.
```

---

## Memory Tiers

Agents are short-lived by design. The file carries the long-term memory, not the agent's context.
But we optimize for token efficiency using three tiers:

### Tier 1 — Resume Session (cheapest for rapid iteration)
**When:** Agent's session context is under ~40% capacity (~400K tokens)

The orchestrator checks the agent's previous session JSONL file in `~/.Gemini/projects/`.
Sum `input_tokens + cache_read_input_tokens + cache_creation_input_tokens` from the last entry,
divide by 1,000,000. If under 40%, resume that session.

Cache reads cost 90% less than fresh input when the cache is warm (within 5 minutes).
A resumed agent has the FULL rich context — what shade of blue it was before, why "lighter"
was chosen, what the user rejected. Not lossy annotations — the real conversation.

**How to resume:** `Gemini --resume <session-id>` (Gemini CLI) or equivalent per runtime.
Each agent is responsible for knowing its own CLI's resume mechanism.

### Tier 2 — Handoff Memo + Fresh Agent (medium-term)
**When:** Agent's session context is 40-70% capacity, OR cache is cold (>5 min inactive)

The orchestrator spawns the agent one final time, tells it:
"Write a structured handoff memo, then you're done."

The handoff memo is NOT just `# Updated: made lighter`. It's rich context:
```
HANDOFF MEMO — auth/login.py — 2026-03-31
Previous state: Token validation used HS256 (symmetric)
Change made: Switched to RS256 (asymmetric) per security audit #47
What was rejected: ES256 was considered but dropped — incompatible with legacy middleware
Key context: middleware/verify.py was updated in tandem — both must use RS256
Open questions: Rate limiting on token refresh not yet implemented (planned for Phase 3)
```

Save handoff memos to `.agentfiles/handoffs/<filename>.md`.
New agent reads this first, then reads the file. Starts with ~1400K tokens available.

### Tier 3 — File Annotations Only (cold start)
**When:** No session exists, no handoff memo exists, or context is ancient

Fresh agent reads the file from scratch. Relies on `# Updated:` annotations in the file
for historical context. This is the fallback — always available, but least rich.

### Orchestrator Decision Logic

Read `references/orchestrator-guide.md` for the full decision tree, including:
- How to read the JSONL session file for token counts
- When to trigger Tier 2 proactively (before an agent gets too full)
- How to handle agents that were never saved (default to Tier 3)

---

## Push-Back Protocol

This is the core safety mechanism. When a change is requested:

1. Agent reads its file and checks for `# Updated: [reason]` annotations near affected code
2. Agent checks its dependency map: will this change break something downstream?
3. If the proposed change would override an annotated decision:
   - Agent surfaces the annotation AND the reason it was made
   - Agent asks: "This was changed previously because [reason]. Have we compensated
     for that elsewhere? Should I proceed?"
   - Agent reports any downstream files that might be affected
4. Agent only executes after explicit confirmation from the orchestrator

The agent's report back to the orchestrator uses XML (more reliable under edge cases,
parseable by both Gemini and any orchestrator script):

```xml
<change_review file="auth/login.py">
  <requested_change>Revert token validation from RS256 to HS256</requested_change>
  <affected_annotations>
    <annotation line="47"># Updated: switched to RS256 — security audit #47 — 2026-03-31</annotation>
  </affected_annotations>
  <downstream_concerns>
    <concern file="middleware/verify.py">Expects RS256 — must be updated in tandem</concern>
  </downstream_concerns>
  <recommendation action="block">Do not proceed without updating middleware/verify.py</recommendation>
  <status>AWAITING_CONFIRMATION</status>
</change_review>
```

---

## Inter-Agent Communication

Agents do NOT read each other's files. If agent-A needs info about file-B:

1. Agent-A requests info from agent-B (via orchestrator dispatch or direct spawn)
2. Agent-B reads its file and responds with the requested information
3. Agent-B is NOT cleared to make changes based on agent-A's request
4. Agent-A incorporates the response into its own work

Think of it like a hospital. Each doctor is an expert on their patient (their file).
If the cardiologist needs to know about kidney function, they page the nephrologist — they
don't go read the nephrology chart themselves. And if the attending says "take the patient
off medication X," the cardiologist doesn't just do it — they say "we put them on X because
of Y, and if we pull it, here's what could go wrong." The attending makes the final call,
but only after hearing the specialist's pushback.

---

## Change Request Flow (Full Sequence)

1. User requests a change (or GSD dispatches a task)
2. Orchestrator identifies affected file(s) via `project.md` registry
3. **Plan guardian gate:** Orchestrator asks plan-guardian: "Does this align with the plan?"
4. Plan guardian responds: aligned / concerns / plan update needed
5. Orchestrator dispatches change to the relevant file-agent(s)
6. File-agent reads its file, checks annotations, checks dependency map
7. File-agent reports back: concerns, downstream impacts, recommendation
8. Orchestrator collects reports from all affected agents
9. Orchestrator cross-references for conflicts between agent reports
10. After confirmation: file-agent executes the change
11. File-agent annotates the change with `# Updated: [reason]`
12. File-agent runs `git diff -- [its-file]` and reports structured summary
13. **After wave completes:** Plan guardian reviews aggregate changes for plan drift

---

## Self-Reviewed Diffs

Each agent reviews its OWN diff after making a change. The orchestrator never parses raw diffs.

Agent report format:
```
CHANGE COMPLETE — [file path]
Changed: [what was modified]
Why: [reason for the change]
Annotation added: # Updated: [the annotation text]
Downstream impact: [files/agents that should be notified]
Diff summary: [key lines changed, insertions, deletions]
Concerns: [any issues noticed, or "none"]
```

The orchestrator's cohesion check: collect these reports from all agents in a wave,
compare for conflicts, flag any cases where agent-A changed something agent-B depends on.

---

## Rate Limiting

Default concurrency limits (to prevent API throttling):

| Platform | Max Concurrent Agents | Notes |
|---|---|---|
| Gemini CLI | 5 | Can handle more, but 5 is safe default |
| Gemini CLI | 3 | Google infrastructure throttles agent swarms |
| Other runtimes | 3 | Conservative default; adjust per platform |

Queue remaining files. Run in batches until complete.
User can override: `/agentfiles --concurrency 8`

---

## GSD Framework Integration

AgentFiles works standalone on any repo. When GSD is detected (check for `.planning/` directory
or `get-shit-done` in project dependencies), AgentFiles bolts on automatically.

Read `references/gsd-integration.md` for the full integration spec, including:
- How AgentFiles replaces GSD's generic executors with file-guardian agents
- Wave execution mapping (GSD waves → AgentFiles batched dispatches)
- How the plan guardian hooks into GSD's plan-checker
- STATE.md and SUMMARY.md interaction patterns

**Quick summary:** GSD handles the workflow (plan → execute → verify → ship).
AgentFiles handles the expertise (who knows what, who pushes back on what, who talks to whom).
GSD is the project management system. AgentFiles is the team of specialists.

---

## File Structure

AgentFiles creates a `.agentfiles/` directory at the project root:

```
.agentfiles/
├── handoffs/          # Tier 2 handoff memos per file
│   ├── auth-login.md
│   └── middleware-verify.md
├── sessions/          # Agent session IDs for Tier 1 resume
│   └── session-map.json
└── config.json        # Rate limits, platform, preferences
```

`project.md` lives at the project root (not inside `.agentfiles/`).

---

## Getting Started

When this skill activates, follow this sequence:

1. Check if this is a new project or existing repo
2. If existing: scan file tree, present to user, ask about full onboarding
3. If new: explain that files will be created through guardian agents going forward
4. Create `project.md` at the project root
5. Create `.agentfiles/` directory structure
6. If GSD is present: read `references/gsd-integration.md` — tell the user which integration path is active (explicit invocation vs. GSD hook) and what setup, if any, is needed
7. Begin dispatching work through file-agents

For detailed agent behavior specs, read `references/agent-protocols.md`.
For orchestrator decision logic, read `references/orchestrator-guide.md`.
For plan guardian behavior, read `references/plan-guardian.md`.
For GSD integration details, read `references/gsd-integration.md`.

