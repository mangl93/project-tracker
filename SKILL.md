---
name: project-tracker
description: Use when starting any dev session on a project — loads Neo4j context, pending tasks, and graphify graph automatically. Also triggers mid-session when completing tasks, finding bugs, making architecture decisions, or running tests.
---

# Project Tracker

Track development context across sessions using Neo4j (project state) + Graphify (code structure).

---

## FIRST RUN — No .project-tracker.json exists

If `.project-tracker.json` does NOT exist in the working directory, ask:

```
Project Tracker — First setup

1. Project ID (snake_case, e.g. "my-project"):
2. Neo4j Docker container name (e.g. "my-project-neo4j"):
3. Neo4j bolt port (default 7687, or custom e.g. 7688):
4. Neo4j password:
```

Create `.project-tracker.json` at project root:

```json
{
  "project_id": "{1}",
  "neo4j_container": "{2}",
  "neo4j_bolt": "bolt://localhost:{3}",
  "neo4j_password": "{4}"
}
```

Then immediately, without asking:

**Initialize Neo4j schema** — run from `references/schema.md`.

**Build graphify graph** — run the full graphify pipeline on the working directory:
```powershell
$env:PATH = "C:\Users\Manuel\.local\bin;$env:PATH"
Set-Location {working_directory}
graphify .
```
Follow the graphify skill steps exactly (detect → AST → semantic subagents → build → label → HTML).
This creates `graphify-out/graph.json` and `graphify-out/graph.html` local to the project.

---

## SESSION START — .project-tracker.json exists

Read config silently. Then:

**1. Create Session node:**
```cypher
MERGE (s:Session {id: 'session_{YYYYMMDD}_{NNN}'})
SET s.date = '{YYYY-MM-DD}', s.status = 'active'
```

**2. Query and show context:**
```cypher
// Pending tasks
MATCH (t:Task) WHERE t.status IN ['pending','in_progress']
RETURN t.id, t.title, t.priority, t.status ORDER BY t.priority

// Phase in progress
MATCH (ph:Phase) WHERE ph.status = 'in_progress'
RETURN ph.number, ph.name

// Last session
MATCH (s:Session) WHERE s.status = 'done'
RETURN s.date, s.summary ORDER BY s.date DESC LIMIT 1
```

**3. Check graphify:** if `graphify-out/graph.json` exists → available for code queries.
If it does NOT exist → rebuild silently with `graphify .`.

Show to user:
```
📋 [{project_id}] — Session {id}
Last session: {date} — {summary}

Pending ({N}):
  🔴 {critical}
  🟠 {high}
  🟡 {medium}

Phase: {name}
Graphify: ✓ ready
```

---

## MID-SESSION AUTO-SAVE

Run Cypher silently after each trigger. No need for user to ask.

### Task completed
**Trigger:** You finish implementing or fixing something.
```cypher
MERGE (t:Task {id: '{snake_case_id}'})
SET t.title = '{title}', t.status = 'done',
    t.completed_at = '{YYYY-MM-DD}', t.type = 'bug|feature|refactor|chore'
WITH t MATCH (s:Session {id: '{session_id}'})
MERGE (s)-[:COMPLETED]->(t)
```

### Bug / issue found
**Trigger:** You discover unexpected behavior or a problem.
```cypher
MERGE (f:Finding {id: '{snake_case_id}'})
SET f.title = '{title}', f.severity = 'critical|high|medium|low',
    f.category = 'bug|false_negative|false_positive|pipeline_failure',
    f.root_cause = '{cause}', f.status = 'open',
    f.discovered_at = '{YYYY-MM-DD}'
WITH f MATCH (s:Session {id: '{session_id}'})
MERGE (s)-[:DISCOVERED]->(f)
```

### Architecture decision made
**Trigger:** You choose one approach over another for a non-trivial reason.
```cypher
MERGE (d:Decision {id: '{snake_case_id}'})
SET d.title = '{title}', d.rationale = '{why}',
    d.alternatives = '{discarded options}', d.decided_at = '{YYYY-MM-DD}'
WITH d MATCH (s:Session {id: '{session_id}'})
MERGE (s)-[:MADE]->(d)
```

### Test run executed
**Trigger:** You run tests with measurable results.
```cypher
MERGE (tr:TestRun {id: 'testrun_{YYYYMMDD}_{NNN}'})
SET tr.date = '{YYYY-MM-DD}', tr.total = {N},
    tr.tp_rate = {0.0}, tr.fp_rate = {0.0},
    tr.script = '{path}', tr.notes = '{summary}'
WITH tr MATCH (s:Session {id: '{session_id}'})
MERGE (tr)-[:RAN_IN]->(s)
```
Save each finding: `MERGE (f:Finding {...})` → `MERGE (tr)-[:FOUND]->(f)`.

### Phase / component done
**Trigger:** Implementation of a phase or component is complete.
```cypher
MATCH (ph:Phase {number: {N}}) SET ph.status = 'done', ph.completed_at = '{YYYY-MM-DD}'
MATCH (c:Component {id: '{id}'}) SET c.status = 'done'
```

### Task fixes a finding
```cypher
MATCH (t:Task {id: '{tid}'}), (f:Finding {id: '{fid}'})
MERGE (t)-[:FIXES]->(f) SET f.status = 'fixed'
```

---

## SESSION END

Before stopping, always save:
```cypher
MATCH (s:Session {id: '{session_id}'})
SET s.status = 'done',
    s.summary = '{what was built/fixed — 1-2 sentences for next session}',
    s.duration_min = {N}
```

---

## GRAPHIFY — When to use

| Need | Action |
|------|--------|
| Where is function X? | `graphify explain "X"` |
| What calls Y? | `graphify query "..."` |
| Path A → B | `graphify path "A" "B"` |
| After major refactor | `graphify . --update` |
| Pending tasks / decisions | Neo4j |
| Test history | Neo4j |

---

## Rules (never break)

- Node IDs: `snake_case`, never NULL, never duplicated
- Relationships: always `MERGE`, never `CREATE`
- Task status: `pending | in_progress | done | cancelled`
- Finding status: `open | fixed | wont_fix`
- Phase status: `pending | in_progress | done`
- Session summary: 1-2 sentences, written for next-session context

## References

- `references/schema.md` — Cypher to init full schema on new project
- `references/queries.md` — read queries for status, history, decisions
