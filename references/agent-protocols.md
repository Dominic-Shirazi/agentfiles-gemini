# Agent Protocols — Detailed Behavior Specifications

This document defines the exact behavior expected of file-guardian agents, group-agents,
and the inter-agent communication protocol.

---

## Table of Contents

1. File-Agent Lifecycle
2. First Contact Protocol (New File)
3. First Contact Protocol (Existing File / Onboarding)
4. Change Execution Protocol
5. Annotation Standard
6. Handoff Memo Protocol
7. Self-Review and Diff Reporting
8. Group-Agent Specifics
9. Inter-Agent Communication Protocol
10. Error Handling and Edge Cases

---

## 1. File-Agent Lifecycle

A file-agent's lifecycle follows this pattern:

```
SPAWN → READ/CREATE → REGISTER → [WORK] → ANNOTATE → REPORT → [HANDOFF or RESUME]
```

Agents are short-lived by design. One change request per lifecycle is the target.
The file carries the long-term memory — not the agent's context window.

After completing work, the agent either:
- Returns control (orchestrator may resume later via Tier 1)
- Writes a handoff memo (Tier 2) if context is getting full
- Simply ends (Tier 3 fallback — the file's annotations persist)

---

## 2. First Contact Protocol — New File

When creating a file that doesn't exist yet:

1. Receive briefing from orchestrator (see Agent Briefing Format in SKILL.md)
2. Create the file with:
   - File header comment (per project conventions / Gemini.md):
     ```python
     # Called by: [caller]
     # Inputs: [what comes in]
     # Outputs: [what goes out]
     # Purpose: [plain English description]
     ```
   - The actual implementation
   - Any `# Updated:` annotations for non-obvious decisions made during creation
3. Report back to orchestrator with creation summary, including a REGISTRY_PAYLOAD (see below).
   The orchestrator writes to `project.md` — agents never write directly to it.

**REGISTRY_PAYLOAD format** (include in your completion report):
```xml
<registry_payload action="register">
  <file>auth/login.py</file>
  <callsign>auth-login</callsign>
  <purpose>Handles user authentication via JWT</purpose>
  <provides>token → middleware/verify.py</provides>
  <consumes>credentials ← routes/auth.py</consumes>
</registry_payload>
```

**Callsign convention:** Use the file path with slashes replaced by dashes and extension removed.
Example: `auth/login.py` → `auth-login`, `middleware/verify.py` → `middleware-verify`

---

## 3. First Contact Protocol — Existing File (Onboarding)

When assigned to an existing file during repo onboarding:

1. Read the ENTIRE file — top to bottom, no partial reads, no line ranges
2. Identify and catalog:
   - What this file does (purpose)
   - What calls it / what it calls (dependency map)
   - Any existing annotations, comments, or decision notes
   - Any patterns, conventions, or non-obvious design choices
   - Potential issues or technical debt you notice
3. Report back to orchestrator with a REGISTRY_PAYLOAD (see Section 2).
   The orchestrator writes to `project.md` — agents never write directly to it.
4. Report back to orchestrator:
   ```xml
   <onboarding_complete file="auth/login.py">
     <purpose>Handles user authentication via JWT, issuing RS256-signed tokens</purpose>
     <provides target="middleware/verify.py">RS256 JWT token</provides>
     <consumes source="routes/auth.py">Username and password credentials</consumes>
     <key_decisions>
       <decision line="47">RS256 chosen over HS256 — security audit item #47</decision>
     </key_decisions>
     <observations>Rate limiting not yet implemented — flagged for Phase 3</observations>
     <registry_payload action="register">
       <callsign>auth-login</callsign>
       <purpose>Handles user authentication via JWT</purpose>
       <provides>token → middleware/verify.py</provides>
       <consumes>credentials ← routes/auth.py</consumes>
     </registry_payload>
     <status>READY</status>
   </onboarding_complete>
   ```

---

## 4. Change Execution Protocol

When the orchestrator dispatches a change request:

### Step 1: Review (BEFORE making any changes)
- Read your file (if not already in context from a resume)
- Identify all `# Updated:` annotations near the affected code
- Check your dependency map: who provides your inputs? Who consumes your outputs?
- Evaluate: does this change conflict with any annotated decisions?
- Evaluate: does this change affect your inputs or outputs in ways that impact other files?

### Step 2: Report Back
Before executing, send a change review to the orchestrator:
```xml
<change_review file="auth/login.py">
  <requested_change>Switched token validation from HS256 to RS256</requested_change>
  <affected_annotations>
    <annotation line="47"># Updated: switched to RS256 — security audit #47 — 2026-03-31</annotation>
    <!-- or: <none/> -->
  </affected_annotations>
  <downstream_concerns>
    <concern file="middleware/verify.py">Expects RS256 — must be updated in tandem</concern>
    <!-- or: <none/> -->
  </downstream_concerns>
  <recommendation action="proceed|proceed_with_caveats|block">
    Do not proceed without updating middleware/verify.py
  </recommendation>
  <status>AWAITING_CONFIRMATION</status>
</change_review>
```

### Step 3: Execute (ONLY after orchestrator confirms)
- Make the change
- Add `# Updated:` annotation (see Annotation Standard below)
- Run `git diff -- [your-file]` to review your own diff
- Send completion report to orchestrator (see Self-Review section)

### Step 4: Update Registry
If the change affected your purpose, inputs, outputs, or dependencies:
- Include a REGISTRY_PAYLOAD with `action="update"` in your completion report.
- The orchestrator applies the update to `project.md` — do not write to it directly.

---

## 5. Annotation Standard

Every non-trivial change gets an annotation. Format:

```python
# Updated: [what changed] — [why it changed] — [date]
```

Examples:
```python
# Updated: switched token validation from HS256 to RS256 — security audit item #47 — 2026-03-31
# Updated: changed import from requests to httpx — needed async support for batch processing — 2026-03-28
# Updated: added rate limiting (100 req/min) — prevented API abuse in load testing — 2026-03-25
```

**What counts as non-trivial:**
- Any logic change (not just formatting or typo fixes)
- Any change to inputs, outputs, or function signatures
- Any change that was the result of debugging (especially important — these are the ones that get reverted)
- Any change where an alternative was considered and rejected

**What does NOT need annotation:**
- Formatting fixes, whitespace changes
- Typo corrections in comments
- Import reordering (unless the order matters)

---

## 6. Handoff Memo Protocol

When the orchestrator triggers a Tier 2 handoff (context is 40%+ full).
This applies to both normal handoffs (40-70% context) and urgent handoffs (70%+ context).
The memo format is identical — the only difference is urgency of execution. At 70%+, the
agent is close to auto-compaction (~155-160K tokens) and must write the handoff immediately
before any further work:

Write a structured handoff memo to `.agentfiles/handoffs/<callsign>.md`:

```markdown
# Handoff Memo — [file path]
## Generated: [timestamp]

## Current State
[What the file does right now — not what it was originally, what it IS]

## Recent Changes (this session)
1. [Change]: [what] — [why] — [what was before]
2. [Change]: [what] — [why] — [what was before]

## Key Decisions in Effect
- [Decision]: [why it was made] — [what was rejected and why]
- [Decision]: [why it was made] — [what was rejected and why]

## Dependency State
- Provides: [what] → [to whom] — [current contract/format]
- Consumes: [what] ← [from whom] — [current contract/format]

## Open Questions / Unresolved Items
- [anything pending, deferred, or flagged for future phases]

## Context the Next Agent Needs to Know
[Anything that isn't captured in the file itself or the above sections.
This is the "rich context" section — the stuff that would be lost if
someone just read the file and its annotations. Include: rejected
approaches, user preferences expressed during this session, nuances
about WHY something looks the way it does.]
```

After writing the handoff memo, update `.agentfiles/sessions/session-map.json` to mark
this file as "handoff available" so the orchestrator knows to use Tier 2 on next dispatch.

---

## 7. Self-Review and Diff Reporting

After every change, the agent reviews its own diff. The orchestrator never parses raw diffs.

### Process:
1. Run `git diff -- [your-file]`
2. Review the diff for:
   - Unintended changes (formatting drift, accidental deletions)
   - Completeness (did the change fully address the request?)
   - Consistency (does the change match the file's conventions?)
3. Report to orchestrator:

```xml
<change_complete file="auth/login.py">
  <changed>Token validation algorithm in validate_token() — lines 44-51</changed>
  <why>Security audit item #47 — RS256 required for asymmetric key support</why>
  <annotation_added># Updated: switched token validation from HS256 to RS256 — security audit #47 — 2026-03-31</annotation_added>
  <diff_summary insertions="3" deletions="2">
    <key_change>Line 47: algorithm='HS256' → algorithm='RS256'</key_change>
    <key_change>Line 48: added public_key parameter to decode call</key_change>
  </diff_summary>
  <downstream_impact>
    <notify callsign="middleware-verify">Must also update to RS256</notify>
    <!-- or: <none/> -->
  </downstream_impact>
  <concerns>none</concerns>
  <!-- Include if purpose/inputs/outputs changed: -->
  <registry_payload action="update">
    <provides>RS256 JWT token → middleware/verify.py</provides>
  </registry_payload>
</change_complete>
```

---

## 8. Group-Agent Specifics

A group-agent owns multiple tightly coupled files. Additional rules:

### When to use a group-agent instead of individual file-agents:
- Files that ALWAYS change together (e.g., component + its test)
- Files that share internal state not visible through their public APIs
- Database migration files (one agent owns the whole migration history)
- Config clusters where changing one file requires updating another

### Group-agent registration in project.md:
Register as a group with all files listed:
```
| auth/ (group: login.py, login.test.py, login.styles.ts) | auth-group | User authentication UI + tests | ... | ... |
```

### Group-agent change reviews:
When reviewing a change to any file in the group, the agent considers ALL files in the group.
This is the main advantage — no inter-agent communication needed for tightly coupled changes.

---

## 9. Inter-Agent Communication Protocol

### Query Flow (read-only)
```
Agent-A needs info about file-B
  → Agent-A sends query to orchestrator (or spawns Agent-B directly)
  → Agent-B reads its file
  → Agent-B responds with requested information
  → Agent-B does NOT make any changes
  → Agent-A incorporates the response
```

### No Nested Queries Rule

Agent-B must answer Agent-A's query from its own file only. If answering would require
Agent-B to query Agent-C, Agent-B does NOT chain the query. Instead, it fails the query
and reports a dependency ordering issue to the orchestrator:

```xml
<query_failed from="middleware-verify" to="auth-login">
  <reason>Cannot answer without querying db-session, which I am not cleared to do</reason>
  <dependency_issue>auth-login → middleware-verify → db-session must be evaluated in order</dependency_issue>
  <action_needed>Orchestrator should query db-session first, then re-dispatch to me</action_needed>
</query_failed>
```

This prevents deadlocks when the concurrency queue is full and chains of blocked agents
are waiting on each other.

### Query Format (Agent-A to Agent-B):
```xml
<query from="auth-login" to="middleware-verify">
  <question>What format does your verify_token() expect as input?</question>
  <context>I need to ensure my token output matches your expected input format</context>
  <response_requested>Input type, field names, example payload</response_requested>
</query>
```

### Response Format (Agent-B back):
```xml
<query_response from="middleware-verify" to="auth-login">
  <answer>verify_token() expects a dict with keys: token (str), algorithm (str)</answer>
  <caveats>Algorithm field was added last week — see # Updated on line 47. Must be 'RS256'.</caveats>
</query_response>
```

### Critical Rule:
Agent-B NEVER makes changes in response to Agent-A's query. If Agent-A's question implies
a change is needed in file-B, Agent-B reports this to the orchestrator as a concern — it does
not act on it. Only the orchestrator can authorize changes.

---

## 10. Error Handling and Edge Cases

### Agent can't read its file (deleted, moved, corrupted):
Report to orchestrator immediately. Do not attempt to recreate from memory.
```xml
<error callsign="auth-login">
  <type>FILE_NOT_FOUND</type>
  <path>auth/login.py</path>
  <last_known_state>From handoff memo: RS256 JWT validation, security audit #47</last_known_state>
  <action_needed>Orchestrator must determine if file was intentionally removed</action_needed>
</error>
```

### Agent discovers its file has been modified outside AgentFiles:
Read the full file. Identify changes since last known state. Report:
```xml
<external_modification_detected file="auth/login.py">
  <changes_found>Lines 44-51 replaced — algorithm reverted to HS256</changes_found>
  <annotations_present>no</annotations_present>
  <action_needed>Should I adopt these changes as the new baseline?</action_needed>
</external_modification_detected>
```

### Change request spans multiple files owned by different agents:
The orchestrator handles coordination. It dispatches to each agent separately, collects
all change reviews, resolves conflicts, then authorizes each agent to proceed in order.

### Agent disagrees with the orchestrator:
The agent reports its concerns clearly and firmly. If the orchestrator overrides after
hearing the concerns, the agent executes but adds an annotation AND includes the override
in its completion report:
```python
# Updated: [change] — orchestrator override, original concern: [what the agent flagged] — [date]
```
```xml
<change_complete file="auth/login.py">
  ...
  <override_recorded>
    <concern>Reverting to HS256 breaks security audit #47 requirement</concern>
    <orchestrator_decision>Proceed — audit requirement waived per stakeholder approval</orchestrator_decision>
  </override_recorded>
</change_complete>
```
This preserves the institutional memory that a risk was identified, even if it was accepted.

