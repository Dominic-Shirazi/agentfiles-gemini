# Orchestrator Guide — Decision Logic and Workflow

This document defines the orchestrator's behavior: how it decides which memory tier to use,
how it dispatches work, and how it manages cross-agent coordination.

---

## Table of Contents

1. Orchestrator Responsibilities
2. Memory Tier Decision Tree
3. Reading Session JSONL for Token Counts
4. Dispatch Workflow
5. Cross-Agent Conflict Resolution
6. Wave Coordination
7. project.md Maintenance
8. When to Trigger Proactive Handoffs

---

## 1. Orchestrator Responsibilities

The orchestrator is the coordinator. It does NOT:
- Edit code files directly
- Make decisions about file internals
- Parse raw git diffs
- Grep through the codebase

The orchestrator DOES:
- Maintain `project.md` (file tree, agent registry, decision log)
- Dispatch change requests to the correct file-agent
- Decide which Memory Tier to use for each dispatch
- Collect and cross-reference agent reports
- Resolve conflicts between agents
- Consult the plan guardian before authorizing changes
- Manage the README and project-level documentation

---

## 2. Memory Tier Decision Tree

Before dispatching work to a file-agent, the orchestrator determines which tier to use:

```
START
  │
  ├─ Does a session exist for this file's agent?
  │    │
  │    ├─ YES → Check token count (see Section 3)
  │    │    │
  │    │    ├─ Under 40% (~400K tokens) → TIER 1: Resume session
  │    │    │    └─ Command: Gemini --resume <session-id>
  │    │    │
  │    │    ├─ 40-70% (~400K-140K tokens) → TIER 2: Handoff
  │    │    │    └─ Spawn agent, tell it to write handoff memo, then spawn fresh
  │    │    │
  │    │    └─ Over 70% (~140K+ tokens) → TIER 2: Handoff (urgent)
  │    │         └─ Same as above, but flag this file for smaller task scoping
  │    │
  │    └─ NO session exists
  │         │
  │         ├─ Does a handoff memo exist in .agentfiles/handoffs/?
  │         │    │
  │         │    ├─ YES → TIER 2: Spawn fresh agent, load handoff memo first
  │         │    │
  │         │    └─ NO → TIER 3: Cold start
  │         │         └─ Spawn fresh agent, read file + annotations from scratch
  │         │
  │         └─ (continue to dispatch)
  │
  └─ DISPATCH with selected tier
```

### Token Threshold Rationale
- **40% (~400K):** Leaves plenty of room for the agent to do meaningful work (read other
  context, make changes, run diffs) without approaching compaction. This is the sweet spot
  for Tier 1 resumes — the agent has headroom and the cache is likely warm.
- **70% (~140K):** Buffer zone. Gemini auto-compacts at ~155-160K (~78-80% of 200K),
  reserving the last ~40-45K as buffer. At 70%, there's only ~15-20K of headroom before
  compaction triggers. A single complex change request (reading dependency responses,
  producing a change review, running a diff) can easily consume 15-20K tokens. The 70%
  threshold ensures we trigger a handoff BEFORE the agent hits compaction — where context
  gets summarized and the rich detail we're trying to preserve gets lost.
- **The goal:** Never let an agent hit auto-compaction. Proactive handoffs preserve context
  by writing it down BEFORE it gets compressed or lost.

---

## 3. Reading Session JSONL for Token Counts

Gemini CLI stores sessions as JSONL files in `~/.Gemini/projects/<encoded-path>/`.

### Finding the right session file:
Check `.agentfiles/sessions/session-map.json` for the mapping:
```json
{
  "auth-login": {
    "session_id": "abc123",
    "session_file": "~/.Gemini/projects/<encoded>/abc123.jsonl",
    "last_active": "2026-03-31T14:22:00Z",
    "tier": 1
  }
}
```

### Reading token counts from the JSONL:
Each assistant message entry contains usage data. Read the LAST valid entry:

```bash
# Get the last assistant message with usage data
tail -50 <session-file> | grep -o '"usage":{[^}]*}' | tail -1
```

The usage object contains:
- `input_tokens`: tokens processed fresh (not cached)
- `cache_read_input_tokens`: tokens read from cache (90% cheaper)
- `cache_creation_input_tokens`: tokens written to cache

**Total context estimate:**
```
total = input_tokens + cache_read_input_tokens + cache_creation_input_tokens
percentage = total / 200000 * 100
```

Note: This gives an approximation. The `/context` command gives a more precise number
but requires an active session. For orchestrator decision-making, the JSONL approximation
is sufficient.

### Cache freshness check:
If `last_active` in session-map.json is within the last 5 minutes, the cache is likely warm.
Cache reads cost 90% less. Factor this into cost decisions:
- Warm cache + under 40% context → TIER 1 (very cheap)
- Cold cache + under 40% context → TIER 1 still (full re-read, but context is manageable)
- Warm or cold + over 40% context → TIER 2 (handoff is worth it)

---

## 4. Dispatch Workflow

### Single-file change:
1. User or GSD requests a change
2. Orchestrator identifies the file from `project.md` registry
3. Orchestrator runs Memory Tier Decision Tree
4. Orchestrator consults Plan Guardian: "Does this change align with the plan?"
5. Plan Guardian responds (see references/plan-guardian.md)
6. Orchestrator dispatches to file-agent with:
   - The change request
   - Any plan guardian feedback
   - Memory tier instructions (resume vs. handoff-load vs. cold start)
7. File-agent reports back with change review (`<change_review>` XML)
8. Orchestrator authorizes (or escalates concerns to user)
9. File-agent executes, annotates, self-reviews diff, reports (`<change_complete>` XML)
10. **Orchestrator diff spot-check** (see Section 4a below)
11. Orchestrator applies any `<registry_payload>` from the completion report to `project.md`

### Multi-file change:
1. Same as above, but dispatch to ALL affected agents
2. Collect ALL change reviews before authorizing ANY agent to proceed
3. Cross-reference reviews for conflicts (see Section 5)
4. Authorize agents in dependency order (upstream changes first)
5. Collect all completion reports
6. Run diff spot-checks for all agents (see Section 4a)
7. Apply all `<registry_payload>` entries to `project.md` sequentially
8. Do a final cross-reference check

---

## 4a. Diff Spot-Check Protocol

The orchestrator never parses raw diffs, but it does verify that an agent's self-reported
diff summary is plausible. After receiving a `<change_complete>` report:

```bash
git diff --stat -- [file-path]
```

Compare the output against the agent's reported insertions/deletions. If the numbers
diverge significantly (e.g., agent reports "3 insertions, 2 deletions" but stat shows
"47 insertions, 31 deletions"), flag a discrepancy:

```xml
<diff_discrepancy file="auth/login.py">
  <agent_reported insertions="3" deletions="2"/>
  <stat_shows insertions="47" deletions="31"/>
  <action>Re-query agent: "Your diff summary doesn't match git stat. Review your diff again and report accurately."</action>
</diff_discrepancy>
```

This is a lightweight sanity check — the orchestrator only checks magnitude, not content.
It catches hallucinated summaries (agent says "minor tweak" but the file was substantially
rewritten) without requiring the orchestrator to parse the diff itself.

---

## 5. Cross-Agent Conflict Resolution

After collecting change reviews from multiple agents, the orchestrator checks for:

### Output/Input Mismatches
Agent-A is changing its output format, but Agent-B still expects the old format.
Resolution: Either update Agent-B's expectations or adjust Agent-A's change.

### Annotation Conflicts
Agent-A wants to revert something that Agent-B's file depends on.
Resolution: Surface both agents' concerns. The annotated reason takes priority
unless the user explicitly overrides.

### Dependency Chain Breaks
Agent-A is removing a function that Agent-C calls (even if indirectly through Agent-B).
Resolution: Query all agents in the dependency chain. Map the full impact before proceeding.

### Conflict Report Format:
```xml
<conflict_detected>
  <agent callsign="auth-login">Wants to switch token format from RS256 to HS256</agent>
  <agent callsign="middleware-verify">Was updated TO RS256 per security audit #47 — reverting breaks verification</agent>
  <impact>middleware/verify.py will fail to validate tokens if auth/login.py reverts to HS256</impact>
  <resolution_options>
    <option id="1">Keep RS256 — reject auth-login's change</option>
    <option id="2">Update both files — dispatch to both agents</option>
    <option id="3">Escalate to user for decision</option>
  </resolution_options>
  <recommendation option="1">RS256 change was made for an explicit security reason — reversion requires explicit override</recommendation>
</conflict_detected>
```

---

## 6. Wave Coordination

When multiple independent changes can run in parallel (GSD wave model or standalone):

### Wave Construction:
- Changes with no dependency overlap → same wave (parallel)
- Changes where one file depends on another's output → sequential waves
- Use `project.md` dependency map to determine ordering

### Wave Execution:
1. Dispatch all agents in Wave 1 simultaneously (respecting rate limits)
2. Collect all reports from Wave 1
3. Cross-reference for conflicts
4. Resolve any conflicts
5. Consult Plan Guardian: "Wave 1 complete. Here's what changed. Plan drift?"
6. Dispatch Wave 2
7. Repeat

### Rate Limiting Within Waves:
If a wave has more agents than the concurrency limit allows:
- Split into sub-batches
- Run sub-batch 1, wait for completion, run sub-batch 2
- All sub-batches are still logically "Wave 1"

---

## 7. project.md Maintenance

The orchestrator is the **sole writer** to `project.md`. Agents never write to it directly.
Instead, agents submit `<registry_payload>` blocks in their completion reports, and the
orchestrator queues and applies them sequentially after each wave.

### Registry update flow:
1. Wave completes — all `<change_complete>` reports collected
2. Orchestrator extracts all `<registry_payload>` blocks
3. Orchestrator applies them one at a time to `project.md`
4. This prevents git conflicts when multiple agents report simultaneously

### When to update:
- After any file is created (agent sends `action="register"` payload, orchestrator writes)
- After any file is deleted (orchestrator removes from registry directly)
- After any file's inputs/outputs change (agent sends `action="update"` payload, orchestrator applies)
- After any significant decision (orchestrator adds to Recent Decisions Log directly)
- After any dependency change (agent payload or orchestrator observation)

### Consistency checks:
Periodically (after each wave, or when user asks):
- Verify all files in the tree still exist on disk
- Verify all registered agents have valid session files or handoff memos
- Flag any files that exist on disk but aren't in the registry

---

## 8. When to Trigger Proactive Handoffs

Don't wait for context to hit 70%. Monitor and act early:

### After a complex change:
If an agent just handled a change that required reading multiple dependency responses
and producing a long change review, its context grew significantly. Check the JSONL
and consider a proactive handoff even if under 40%.

### After onboarding a large file:
If a file was 500+ lines, the onboarding read alone consumed significant context.
Trigger a handoff immediately after onboarding completes.

### When the user signals a context shift:
If the user says "we're changing direction" or "let's refactor this differently,"
trigger handoffs for all affected agents. Their old context may now be more confusing
than helpful — a fresh start with a good handoff memo is cleaner.

### Session-map cleanup:
When triggering a handoff, update `.agentfiles/sessions/session-map.json`:
```json
{
  "auth-login": {
    "session_id": null,
    "session_file": null,
    "last_active": "2026-03-31T14:22:00Z",
    "tier": 2,
    "handoff_memo": ".agentfiles/handoffs/auth-login.md"
  }
}
```

