# 🧠 project-tracker — Claude Code Skill

Una skill para Claude Code que convierte tu sesión de desarrollo en memoria persistente. Cada vez que trabajas en un proyecto, Claude recuerda qué hiciste, qué quedó pendiente y por qué tomaste ciertas decisiones.

Si alguna vez has tenido que empezar una sesión explicándole a Claude el contexto del proyecto desde cero, esto es para ti.

---

## ¿Qué problema resuelve?

Claude no recuerda nada entre sesiones. Cada vez que abres una conversación nueva es como si nunca hubiera trabajado contigo.

Esta skill usa **Neo4j como memoria del proyecto** y **Graphify como mapa del código**. Claude los consulta automáticamente al arrancar, así que sabe exactamente dónde lo dejaste.

---

## Cómo funciona

### Primera vez en un proyecto nuevo

Escribes `/project-tracker` y Claude te pregunta 4 cosas:

1. Nombre del proyecto
2. Nombre del contenedor Neo4j
3. Puerto bolt
4. Contraseña

Con eso crea el archivo de configuración, inicializa el schema en Neo4j y mapea todo el código del directorio con Graphify automáticamente.

### Cada sesión siguiente

Claude arranca y sin que le digas nada te muestra:

```
📋 [mi-proyecto] — Session 20260606_001
Última sesión: 2026-06-05 — Implementé el sistema de autenticación y arreglé el bug de CORS

Pendiente (3):
  🔴 fix_payment_gateway
  🟠 add_unit_tests_auth
  🟡 update_docs

Fase actual: Backend API
Graphify: ✓ listo
```

### Durante la sesión (automático)

Mientras trabajas, Claude va guardando en Neo4j sin que se lo pidas:

- **Terminas algo** → lo marca como done con fecha
- **Encuentras un bug** → crea un nodo Finding con causa raíz
- **Tomas una decisión técnica** → guarda el por qué y qué alternativas descartaste
- **Corres tests** → guarda los resultados y los problemas encontrados

### Al terminar

Claude guarda un resumen de la sesión. Dos frases, orientadas a que la próxima vez entiendas rápido dónde lo dejaste.

---

## Qué se guarda en Neo4j

| Tipo | Para qué |
|------|----------|
| **Phase** | Fases de desarrollo del proyecto |
| **Component** | Ficheros o módulos implementados |
| **Task** | Tareas con prioridad y estado |
| **Finding** | Bugs o problemas encontrados |
| **Decision** | Decisiones técnicas + por qué |
| **TestRun** | Resultados de tests con métricas |
| **Session** | Resumen de cada sesión de trabajo |

Todo conectado entre sí: un bug genera una tarea, una tarea cierra el bug, cada sesión sabe exactamente qué completó.

---

## Qué hace Graphify

Mapea todo el código del proyecto en un grafo navegable. Claude lo usa para responder preguntas como:

- "¿Dónde está la función que gestiona los pagos?"
- "¿Qué módulos dependen de este servicio?"
- "¿Qué se rompe si cambio este modelo?"

Sin Graphify, Claude lee ficheros uno a uno. Con Graphify, sabe dónde mirar antes de abrir nada — mucho más rápido en proyectos grandes.

---

## Requisitos

- [Claude Code](https://claude.ai/code) instalado
- Docker corriendo con un contenedor Neo4j para el proyecto
- [Graphify](https://github.com/safishamsi/graphify) instalado (`uv tool install graphifyy`)

---

## Instalación

```bash
git clone https://github.com/mangl93/project-tracker ~/.claude/skills/project-tracker
```

O copia la carpeta manualmente a `~/.claude/skills/project-tracker/`.

---

## Uso

```bash
# Navega a tu proyecto
cd mi-proyecto

# Abre Claude Code
claude

# Lanza la skill
/project-tracker
```

Primera vez: te pregunta los datos de conexión y lo configura todo.  
Siguientes veces: carga el contexto automáticamente sin preguntar nada.

---

## Estructura

```
project-tracker/
├── SKILL.md                    # Instrucciones para Claude
└── references/
    ├── schema.md               # Cypher para inicializar Neo4j
    └── queries.md              # Queries de consulta frecuente
```

---

## Licencia

MIT — úsala, modifícala, compártela.
