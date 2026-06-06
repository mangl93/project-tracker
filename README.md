# 🧠 project-tracker — Claude Code Skill

Una skill para Claude Code que convierte tu sesión de desarrollo en memoria persistente. Cada vez que trabajas en un proyecto, Claude recuerda qué hiciste, qué quedó pendiente y por qué tomaste ciertas decisiones.

Pensada para proyectos de ciberseguridad donde tienes múltiples frentes abiertos: scripts de análisis, plataformas SOC, herramientas de triage... y no quieres empezar cada sesión desde cero explicándole a Claude el contexto.

---

## ¿Qué problema resuelve?

Si has usado Claude Code para desarrollar algo medianamente complejo, sabrás que al día siguiente tienes que volver a explicarle qué es el proyecto, dónde estabas, qué tienes pendiente...

Esta skill soluciona eso usando **Neo4j como memoria del proyecto** y **Graphify como mapa del código**. Claude los consulta automáticamente cada vez que arrancas sesión.

---

## Cómo funciona

### Primera vez en un proyecto nuevo

Escribes `/project-tracker` y Claude te pregunta 4 cosas:

1. Nombre del proyecto
2. Nombre del contenedor Neo4j (ya lo tienes corriendo)
3. Puerto bolt
4. Contraseña

Con eso crea el archivo de configuración, inicializa el schema en Neo4j y mapea todo el código del directorio con Graphify automáticamente.

### Cada sesión siguiente

Claude arranca, lee el config y sin que le digas nada te muestra:

```
📋 [mi-proyecto] — Session 20260606_001
Última sesión: 2026-06-05 — Implementé el parser de Wazuh y arreglé el scoring engine

Pendiente (3):
  🔴 fix_crowdstrike_normalizer
  🟠 ampliar_patrones_email_analyzer
  🟡 github_repo_init

Fase actual: Pipeline de Ingesta
Graphify: ✓ listo
```

### Durante la sesión (automático)

Mientras trabajas, Claude va guardando en Neo4j sin que se lo pidas:

- **Terminas algo** → lo marca como done con fecha
- **Encuentras un bug** → crea un nodo Finding con causa raíz
- **Tomas una decisión técnica** → guarda el por qué y qué alternativas descartaste
- **Corres un test masivo** → guarda los resultados y findings asociados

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

Todo conectado entre sí: un Finding genera una Task, una Task cierra un Finding, una Session sabe qué Tasks completó.

---

## Qué hace Graphify

Mapea todo el código del proyecto en un grafo navegable. Claude lo usa para responder preguntas tipo:

- "¿Dónde está la función que normaliza alertas de CrowdStrike?"
- "¿Qué llama a `enrich_alert()`?"
- "¿Qué se rompe si cambio este modelo?"

Sin Graphify, Claude tiene que leer ficheros uno a uno. Con Graphify, sabe dónde mirar antes de abrir nada.

---

## Requisitos

- [Claude Code](https://claude.ai/code) instalado
- Docker corriendo con un contenedor Neo4j para el proyecto
- [Graphify](https://github.com/safishamsi/graphify) instalado (`uv tool install graphifyy`)

---

## Instalación

```bash
# Clona la skill en tu directorio de skills de Claude
git clone https://github.com/tu-usuario/project-tracker ~/.claude/skills/project-tracker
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

Primera vez: te pregunta los datos de conexión.
Siguientes veces: carga el contexto automáticamente.

---

## Estructura de archivos

```
project-tracker/
├── SKILL.md                    # Instrucciones para Claude
└── references/
    ├── schema.md               # Cypher para inicializar Neo4j
    └── queries.md              # Queries de consulta frecuente
```

---

## Para quién es esto

Para cualquiera que use Claude Code en proyectos de desarrollo continuado — especialmente útil en ciberseguridad donde tienes proyectos con múltiples fases, muchas decisiones técnicas que documentar y tests recurrentes cuyos resultados quieres trazar en el tiempo.

---

## Licencia

MIT — úsala, modifícala, compártela.
