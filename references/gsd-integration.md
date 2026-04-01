# GSD Framework Integration

AgentFiles works standalone on any repo. When the GSD (Get Shit Done) framework is detected,
AgentFiles bolts on as the file expertise layer beneath GSD's project management workflow.

**GSD handles the workflow:** plan → execute → verify → ship
**AgentFiles handles the expertise:** who knows what, who pushes back, who talks to whom

---

## Table of Contents

1. Detecting GSD
2. Integration Architecture
3. Execute Phase Integration (Primary Hook)
4. Plan Phase Integration
5. Verify Phase Integration
6. State File Ownership
7. Wave Execution Mapping
8. SUMMARY.md Interaction
9. Standalone Mode (No GSD)

---

## 1. Detecting GSD and Integration Reality

AgentFiles detects GSD by checking for:
- `.planning/` directory at the project root
- `get-shit-done` in `package.json` dependencies or devDependencies
- `.Gemini/commands/gsd/` directory
- `~/.Gemini/get-shit-done/` global installation

**Important:** Detection is not the same as automatic integration. GSD is an NPX CLI wrapper
that spawns its own agents with hardcoded prompts. Dropping AgentFiles into `.Gemini/skills/`
does not automatically intercept GSD's executor spawn. Two real integration paths exist:

### Path A — Explicit Invocation (works today, no GSD modification needed)
The user runs `/agentfiles` before starting a GSD execute phase. AgentFiles becomes the
execute layer. GSD handles planning and state (`PLAN.md`, `STATE.md`, `ROADMAP.md`);
the user invokes AgentFiles explicitly instead of GSD's generic executor command.
This is the recommended path until Path B is available.

### Path B — GSD Hook (requires GSD-side modification)
GSD's execute scripts are modified to call the AgentFiles orchestrator instead of
spawning generic executors. This is the proper "bolt-on" integration but requires
changes to GSD's CLI that are outside this skill's scope. If you control your GSD
installation, look for the executor spawn point in GSD's execute phase and replace
the generic executor prompt with a call to `/agentfiles` or a direct orchestrator dispatch.

If GSD is detected, AgentFiles informs the user which path is active and what setup is needed.
If none exist, AgentFiles runs standalone (see Section 9).

---

## 2. Integration Architecture

```
┌─────────────────────────────────────────┐
│              USER / GSD                  │
│  (plan → discuss → execute → verify)     │
└────────────────┬────────────────────────┘
                 │
                 │ dispatches tasks
                 ▼
┌─────────────────────────────────────────┐
│         AGENTFILES ORCHESTRATOR          │
│  - Reads project.md registry             │
│  - Selects memory tier per agent         │
│  - Consults plan guardian                │
│  - Dispatches to file-guardian agents    │
│  - Cross-references agent reports        │
└────────────┬──────────┬─────────────────┘
             │          │
     ┌───────┘          └───────┐
     ▼                          ▼
┌──────────┐            ┌──────────┐
│ File     │  ◄─────►   │ File     │
│ Agent A  │  (queries)  │ Agent B  │
│ owns:    │             │ owns:    │
│ login.py │             │ verify.py│
└──────────┘            └──────────┘
```

---

## 3. Execute Phase Integration (Primary Hook)

This is the main integration point. GSD's execute phase normally spawns generic executors
with fresh 200K contexts. AgentFiles replaces this.

### How GSD normally works (without AgentFiles):
1. GSD reads PLAN.md for the current task
2. GSD spawns a generic executor agent
3. Executor reads listed files, executes tasks, commits, writes SUMMARY.md
4. Executor dies

### How it works WITH AgentFiles (Path A — explicit invocation):
When GSD's execute phase would normally begin, the user runs `/agentfiles` instead of
GSD's executor command. The AgentFiles orchestrator takes the plan's task list as input
and handles execution through file-guardian agents.

### How it works WITH AgentFiles (Path B — GSD hook):
1. GSD reads PLAN.md for the current task
2. GSD's modified executor spawn calls AgentFiles orchestrator instead of a generic executor
3. Orchestrator identifies affected files from the plan's `<files_to_read>` and task targets
4. Orchestrator checks memory tier for each file's guardian agent
5. Orchestrator consults plan guardian
6. Orchestrator dispatches to file-guardian agents (not generic executors)
7. File-guardian agents:
   - Already know their files (Tier 1 resume) or quickly get up to speed (Tier 2/3)
   - Review changes against annotations and dependency map
   - Report concerns before executing
   - Execute, annotate, self-review diffs
8. Orchestrator collects reports, checks for conflicts
9. Orchestrator writes SUMMARY.md (using GSD's template) incorporating agent reports
10. Orchestrator makes atomic commits per task (following GSD's commit protocol)

### Key difference:
GSD executors are generic and start fresh every time. AgentFiles guardians are specialists
who either resume with full context or inherit rich handoff memos. The quality of changes
improves because the agent making the change KNOWS the file's history.

### GSD deviation rules still apply:
File-guardian agents follow GSD's deviation rules (auto-fix bugs, auto-add critical
functionality, stop on architectural changes). AgentFiles adds the push-back protocol
ON TOP of these rules — checking annotations before proceeding.

---

## 4. Plan Phase Integration

GSD's plan phase creates task plans with file targets and verification criteria.
AgentFiles can enhance this:

### During planning:
- The plan guardian reviews proposed plans against the existing plan and `project.md`
- File-guardian agents can be queried: "Agent for auth/login.py — the planner wants to
  modify your token validation. Any concerns about the proposed approach?"
- This catches issues BEFORE a plan is finalized, not during execution

### Plan guardian hooks into GSD's plan-checker:
GSD already has a plan validation step. The plan guardian provides an additional layer:
- GSD's plan-checker validates structure, dependencies, and format
- AgentFiles' plan guardian validates against historical decisions and file-level context

---

## 5. Verify Phase Integration

GSD's verify phase runs user acceptance testing. AgentFiles enhances this:

### Instead of generic verification:
Each file-guardian agent verifies its OWN file's integrity:
- Does the file still match its registered purpose?
- Are all annotations consistent with the actual code?
- Does the dependency map still hold? (inputs/outputs match expectations)
- Any new issues introduced?

### Agent-based verification report:
```
VERIFICATION — [file path]
Purpose still valid: [yes/no]
Annotations consistent: [yes/no — list any inconsistencies]
Dependencies intact: [yes/no — list any breaks]
Issues found: [list, or "none"]
```

The orchestrator aggregates these into GSD's verification format.

---

## 6. State File Ownership

GSD maintains several state files. Ownership split:

| File | Owner | Reason |
|---|---|---|
| STATE.md | GSD / Orchestrator | Project-level state, not file-level |
| PLAN.md | Plan Guardian | Plan guardian is the expert on the plan |
| ROADMAP.md | GSD / Orchestrator | Project-level planning |
| REQUIREMENTS.md | GSD / Orchestrator | Requirements are project-level |
| CONTEXT.md | GSD / Orchestrator | Execution context for GSD |
| SUMMARY.md | Orchestrator | Written from agent reports |
| project.md | AgentFiles Orchestrator | Agent registry, file tree, dependency map |

**Rule:** GSD's state files are managed by GSD's workflow. AgentFiles does not modify them
directly. The orchestrator writes to SUMMARY.md (incorporating agent reports) and updates
STATE.md through GSD's gsd-tools commands.

---

## 7. Wave Execution Mapping

GSD groups tasks into sequential waves with parallel execution within waves.
AgentFiles maps directly onto this:

### GSD Wave → AgentFiles Batch:
- Wave 1 tasks → Dispatch to all relevant file-guardian agents (up to concurrency limit)
- Wait for all Wave 1 agents to complete
- Plan guardian post-wave review
- Wave 2 tasks → Dispatch next batch
- Repeat

### Dependency ordering:
GSD's `depends_on` field in plans maps to AgentFiles' dependency map in `project.md`.
Both systems agree on ordering — AgentFiles adds the file-level dependency context
that GSD's plan-level dependencies might miss.

### Sub-batching for rate limits:
If Wave 1 has 10 tasks but the concurrency limit is 5:
- Sub-batch 1: agents 1-5 (parallel)
- Sub-batch 2: agents 6-10 (parallel, after sub-batch 1 completes)
- Both sub-batches are logically Wave 1

---

## 8. SUMMARY.md Interaction

GSD expects a SUMMARY.md after each plan execution. With AgentFiles, the SUMMARY.md
is richer because it incorporates agent reports:

### SUMMARY.md additions (AgentFiles sections):
```markdown
## Agent Reports
| File | Agent | Change | Annotations Added | Downstream Notified |
|---|---|---|---|---|
| auth/login.py | auth-login | Switched to RS256 | # Updated: RS256 per audit #47 | middleware-verify |
| middleware/verify.py | middleware-verify | Updated to expect RS256 | # Updated: RS256 alignment | - |

## Push-Back Log
[Any cases where agents flagged concerns about the changes]
- auth-login flagged: "Previous HS256→RS256 change was deliberate" — resolved by confirming audit requirement

## Inter-Agent Queries
[Any cases where agents needed to consult each other]
- middleware-verify queried auth-login: "What token format do you now emit?" — Response: "RS256 JWT"
```

These sections help GSD's state tracking and provide a richer audit trail.

---

## 9. Standalone Mode (No GSD)

When GSD is not detected, AgentFiles runs independently:

### What changes:
- No PLAN.md / STATE.md / ROADMAP.md to read (plan guardian reads `project.md` only)
- No wave execution from GSD (orchestrator manages its own task batching)
- No SUMMARY.md generation (agent reports go directly to orchestrator)
- No gsd-tools commands for state updates
- Atomic commits still happen (per agent, per change) but without GSD's commit format

### What stays the same:
- File-guardian agents behave identically
- Memory tiers work the same way
- Push-back protocol is unchanged
- Inter-agent communication is unchanged
- `project.md` is still the central registry
- Plan guardian still operates (against `project.md` and any planning docs that exist)
- Rate limiting is unchanged

### Standalone activation:
```
/agentfiles
→ "No GSD framework detected. Running in standalone mode."
→ "Scanning file tree..."
→ "Found [N] files. Would you like a full onboarding?"
→ [user confirms]
→ Begin spawning agents in batches
```

The standalone experience should feel seamless. AgentFiles is a complete system
on its own — GSD integration is a bonus, not a requirement.

