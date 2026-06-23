# Lista de Tareas — Demo de Spec-Driven Development (SDD)

Repositorio de ejemplo para la charla **"La importancia de la ingeniería de software en la era de IA"**.

Muestra el flujo de **desarrollo guiado por especificaciones (SDD)** con [GitHub Spec Kit](https://github.com/github/spec-kit): primero se escribe la especificación, y el código sale de ahí.

> El proyecto está a propósito **antes de la fase de implementación**. No hay carpeta `src/` todavía: ese código lo genera `/speckit.implement` a partir de las tareas. Ese es justo el punto de SDD — la especificación es el artefacto; el código es el resultado.

## El flujo en cuatro fases

| Fase | Comando | Artefacto en este repo |
|------|---------|------------------------|
| Principios | `/speckit.constitution` | [`.specify/memory/constitution.md`](.specify/memory/constitution.md) |
| Especificar (qué y porqué) | `/speckit.specify` | [`specs/001-lista-tareas/spec.md`](specs/001-lista-tareas/spec.md) |
| Planear (el cómo técnico) | `/speckit.plan` | [`specs/001-lista-tareas/plan.md`](specs/001-lista-tareas/plan.md) |
| Tareas (desglose ordenado) | `/speckit.tasks` | [`specs/001-lista-tareas/tasks.md`](specs/001-lista-tareas/tasks.md) |
| Implementar (genera código) | `/speckit.implement` | *(se genera al ejecutarlo)* |

En cada fase hay un punto de control humano: la IA propone, tú apruebas antes de avanzar.

## Estructura

```
lista-tareas-sdd/
├── .specify/
│   └── memory/
│       └── constitution.md        # Principios no negociables
├── specs/
│   └── 001-lista-tareas/
│       ├── spec.md                # Qué y por qué
│       ├── plan.md                # Stack, arquitectura, endpoints
│       └── tasks.md               # Tareas ordenadas por dependencias
├── .gitignore
└── README.md
```

## Cómo reproducirlo con Spec Kit

Spec Kit es gratis, de código abierto y agnóstico al modelo (funciona con Claude, Copilot, Gemini, etc.).

```bash
# Inicializa Spec Kit en este proyecto (no instala nada permanente)
uvx --from git+https://github.com/github/spec-kit.git specify init . --integration claude

# Verifica que todo quedó listo
specify check
```

Después, dentro de tu agente de código, corre los comandos `/speckit.*` en orden:

```
/speckit.constitution   → define los principios
/speckit.specify        → describe el qué y el porqué
/speckit.plan           → elige el stack y genera el plan
/speckit.tasks          → desglosa en tareas
/speckit.implement      → construye el código
```

> En Claude Code y Codex, Spec Kit se instala en *modo skills*: agrega `--integration-options="--skills"` al `init`.

## La idea de fondo

Cuando generar código se vuelve barato, lo valioso es saber **qué** construir y **cómo** especificarlo bien. La `constitution` es donde el ingeniero pone su criterio: la herramienta automatiza el tecleo, pero los principios los pones tú.
