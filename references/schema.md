# Project Tracker — Schema Init

Run once on new project. All statements use MERGE — safe to re-run.

```cypher
// Project singleton
MERGE (p:Project {id: '{project_id}'})
SET p.name = '{name}', p.created_at = '{YYYY-MM-DD}',
    p.stack = '{tech stack}', p.repo = '', p.purpose = ''

// Phases — add as many as needed
MERGE (ph:Phase {id: 'phase_01'})
SET ph.number = 1, ph.name = '{name}', ph.status = 'pending', ph.summary = ''
MERGE (p)-[:HAS_PHASE]->(ph)

// Components per phase
MERGE (c:Component {id: '{snake_case_id}'})
SET c.name = '{name}', c.path = '{file or dir}',
    c.status = 'pending', c.description = '', c.notes = ''
MERGE (ph)-[:DELIVERS]->(c)

// Services
MERGE (s:Service {id: 'service_{name}'})
SET s.name = '{name}', s.port = {N}, s.status = 'stopped', s.notes = ''
MERGE (p)-[:USES]->(s)
```

## Example — minimal project init

```cypher
MERGE (p:Project {id: 'my-project'})
SET p.name = 'My Project', p.created_at = '2026-06-06', p.purpose = '...'

MERGE (ph1:Phase {id: 'phase_01'})
SET ph1.number = 1, ph1.name = 'Foundation', ph1.status = 'in_progress'
MERGE (p)-[:HAS_PHASE]->(ph1)
```

## Adding phases later

```cypher
MATCH (p:Project {id: '{project_id}'})
MERGE (ph:Phase {id: 'phase_{NN}'})
SET ph.number = {N}, ph.name = '{name}', ph.status = 'pending'
MERGE (p)-[:HAS_PHASE]->(ph)
```

## Adding a task

```cypher
MERGE (t:Task {id: '{snake_case_id}'})
SET t.title = '{title}', t.description = '{detail}',
    t.priority = 'critical|high|medium|low',
    t.status = 'pending', t.type = 'bug|feature|refactor|chore',
    t.created_at = '{YYYY-MM-DD}'
```

## Linking task to phase or finding

```cypher
// Task belongs to phase
MATCH (ph:Phase {id: '{phase_id}'}), (t:Task {id: '{task_id}'})
MERGE (ph)-[:HAS_TASK]->(t)

// Task fixes finding
MATCH (t:Task {id: '{task_id}'}), (f:Finding {id: '{finding_id}'})
MERGE (t)-[:FIXES]->(f)
```
