# AgentFiles

**One agent per file. Every file has a guardian. The orchestrator dispatches — it never touches files directly.**

AgentFiles is a Gemini CLI skill that solves context rot in long AI-assisted projects. Instead of one monolithic agent that skims 30 lines of a 480-line file and breaks something that took days to get right, every file gets its own dedicated guardian agent — one that either wrote the file or read the whole thing.

> A dumber agent that sees everything beats a smarter agent that sees a slice.
> And a resumed agent that *wrote* the file beats both.

---

## The Problem It Solves

AI assistants lose track of decisions over long projects. They miss the annotation on line 47 that explains why line 235 is the way it is. They overwrite security fixes when a new feature prompt conflicts. They hallucinate that a change is "minor" when it deleted an import.

AgentFiles fixes this by:
- Assigning every file a **guardian agent** that owns that file's full history
- Requiring agents to **push back** before executing any change that conflicts with a past decision
- Using **three memory tiers** to preserve rich context across sessions without burning tokens
- Making the **orchestrator the sole writer** to the registry — no parallel write conflicts

---

## How It Works

```
User / GSD
    │ dispatches tasks
    ▼
AgentFiles Orchestrator
    │ reads project.md registry
    │ selects memory tier per agent
    │ consults plan guardian
    │ dispatches to file-guardian agents
    ▼
File-Agent A        File-Agent B
owns: login.py  ◄──► owns: verify.py
(queries only)
```

Each file-agent:
1. Reads its entire file — no partial reads
2. Reviews every change against `# Updated:` annotations before executing
3. Pushes back with structured XML if a change conflicts with a past decision
4. Annotates every non-trivial change with what changed, why, and when
5. Submits a registry payload in its completion report — the orchestrator writes the registry

---

## Installation

Copy the skill into Gemini CLI's global skills directory:

**macOS / Linux:**
```bash
cp -r agentfiles ~/.Gemini/skills/agentfiles
```

**Windows:**
```powershell
xcopy /E /I agentfiles "$env:USERPROFILE\.Gemini\skills\agentfiles"
```

Once installed, activate in any Gemini CLI session:
```
/agentfiles
```

### Keeping multiple machines in sync

`~/.Gemini/skills/` is local to each machine. To sync across machines, symlink the skill directory to a folder that's already synced (Dropbox, OneDrive, a git clone):

```bash
# Clone once
git clone https://github.com/Dominic-Shirazi/agentfiles ~/.Gemini/skills/agentfiles

# Pull updates on any machine
cd ~/.Gemini/skills/agentfiles && git pull
```

---

## Usage

### New project
```
/agentfiles
→ Creates project.md and .agentfiles/ structure
→ All new files created through guardian agents going forward
```

### Existing repo onboarding
```
/agentfiles
→ Scans file tree
→ "Found N files. Would you like a full onboarding?"
→ Spawns guardian agents in rate-limited batches
→ Each agent reads its file, builds dependency map, registers
```

### With the GSD framework
AgentFiles works standalone or as the execution layer beneath [GSD (Get Shit Done)](https://github.com/nicholasgasior/get-shit-done). GSD handles the workflow (plan → execute → verify → ship); AgentFiles handles the expertise (who knows what, who pushes back, who talks to whom).

See [`references/gsd-integration.md`](references/gsd-integration.md) for integration paths.

---

## Memory Tiers

Agents are short-lived by design. The file carries the long-term memory.

| Tier | When | Mechanism |
|------|------|-----------|
| **Tier 1 — Resume** | Agent context < 40% (~400K tokens) | `Gemini --resume <session-id>` — full rich context, cache likely warm |
| **Tier 2 — Handoff** | Context 40–70%, or cache cold | Agent writes structured handoff memo → fresh agent reads it first |
| **Tier 3 — Cold start** | No session, no memo | Fresh agent reads file + `# Updated:` annotations from scratch |

The orchestrator checks session token counts from Gemini's JSONL files and picks the tier automatically.

---

## Key Protocols

### Push-Back Protocol
Before executing any change, an agent checks its `# Updated:` annotations and reports back:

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

### No Nested Queries
If Agent-B needs Agent-C to answer Agent-A's question, it fails the query and tells the orchestrator the dependency graph needs reordering. This prevents deadlocks under parallel execution.

### Diff Spot-Check
After every completion report, the orchestrator runs `git diff --stat [file]` and compares insertion/deletion counts against what the agent reported. Catches hallucinated summaries without parsing diff content.

---

## File Structure

```
agentfiles/
├── SKILL.md                     # Gemini CLI skill definition + core spec
├── README.md                    # This file
├── .gitignore
└── references/
    ├── agent-protocols.md       # Detailed file-agent behavior specs
    ├── orchestrator-guide.md    # Orchestrator decision logic and workflow
    ├── plan-guardian.md         # Plan guardian behavior spec
    └── gsd-integration.md      # GSD framework integration
```

When active in a project, AgentFiles also creates:
```
<your-project>/
├── project.md                   # Central registry (owned by orchestrator)
└── .agentfiles/
    ├── handoffs/                # Tier 2 handoff memos per file
    ├── sessions/                # Session map for Tier 1 resumes
    └── config.json              # Rate limits, platform, preferences
```

---

## Contributing

Issues and PRs welcome. If you extend the protocol (new agent types, new report formats, runtime-specific guides), please keep the XML report formats consistent with the existing schema — the orchestrator parses these.

---

## License

MIT

