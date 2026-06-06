# Project Tracker — Read Queries

## Status overview

```cypher
// All phases
MATCH (ph:Phase) RETURN ph.number, ph.name, ph.status ORDER BY ph.number

// All pending tasks
MATCH (t:Task) WHERE t.status IN ['pending','in_progress']
RETURN t.id, t.title, t.priority, t.status ORDER BY t.priority

// All open findings
MATCH (f:Finding) WHERE f.status = 'open'
RETURN f.id, f.title, f.severity, f.root_cause ORDER BY f.severity

// All decisions
MATCH (d:Decision) RETURN d.title, d.rationale, d.decided_at ORDER BY d.decided_at DESC
```

## Session history

```cypher
// Last 5 sessions
MATCH (s:Session) WHERE s.status = 'done'
RETURN s.id, s.date, s.summary ORDER BY s.date DESC LIMIT 5

// What a session did
MATCH (s:Session {id: '{session_id}'})-[r]->(n)
RETURN type(r), labels(n), n.id, n.title

// Tasks completed in last session
MATCH (s:Session)-[:COMPLETED]->(t:Task)
WHERE s.status = 'done'
RETURN s.date, t.id, t.title ORDER BY s.date DESC LIMIT 10
```

## Test history

```cypher
// All test runs
MATCH (tr:TestRun) RETURN tr.id, tr.date, tr.total, tr.tp_rate, tr.fp_rate ORDER BY tr.date DESC

// Findings from a test run
MATCH (tr:TestRun {id: '{testrun_id}'})-[:FOUND]->(f:Finding)
RETURN f.id, f.title, f.severity, f.root_cause ORDER BY f.severity

// Open findings with no task assigned
MATCH (f:Finding {status: 'open'})
WHERE NOT (f)<-[:FIXES]-(:Task)
RETURN f.id, f.title, f.severity
```

## Component status

```cypher
// Components by phase
MATCH (ph:Phase)-[:DELIVERS]->(c:Component)
RETURN ph.number, ph.name, c.name, c.status, c.path ORDER BY ph.number

// Pending components
MATCH (c:Component {status: 'pending'})
RETURN c.id, c.name, c.path, c.notes
```

## Finding → Task traceability

```cypher
MATCH (f:Finding)<-[:FIXES]-(t:Task)
RETURN f.title, f.severity, t.id, t.status ORDER BY f.severity
```
