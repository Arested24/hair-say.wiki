# Comunicación y Scrum

## Dónde está cada cosa

| Herramienta | Para qué |
|---|---|
| **Discord** | Comunicación diaria y reuniones por voz |
| **GitHub (repo)** | Código del juego (Unity) |
| **GitHub Projects** | Backlog y tablero del sprint: [Hair Say – Backlog](https://github.com/users/Arested24/projects/2) |
| **Wiki del repo** | Toda la documentación (esta wiki) |
| **Drive** | Documentos firmados |

**Canales de Discord:** #general, #daily, #programación, #arte, #diseño, #producción, #feedback y un canal de voz para las reuniones.

## Reuniones (sprints de 2 semanas)

| Reunión | Cuándo | Duración |
|---|---|---|
| Sprint Planning | Lunes de inicio de sprint | 1 h |
| Daily | Lunes a viernes | 10 min como máximo |
| Backlog Refinement | Miércoles de la segunda semana | 30 min |
| Sprint Review | Viernes de la segunda semana | 45 min |
| Sprint Retrospective | Viernes, después de la Review | 30 min |

**Daily:** cada uno responde tres cosas: qué hice, qué voy a hacer y si tengo algún bloqueo. Si hay un bloqueo, se resuelve después, con quien haga falta.

## El tablero

Cada tarea pasa por estas columnas:

**Backlog → Ready → In Progress → In Review → Done**

- **Backlog:** todo lo pendiente, priorizado.
- **Ready:** lo que entra en el sprint actual (se elige en el Sprint Planning).
- **In Progress:** lo que alguien está haciendo ahora.
- **In Review:** terminado y esperando revisión de otra persona.
- **Done:** revisado y cumple la Definition of Done.

**Campos de cada tarea:**

- **Área:** Programación, Arte, Diseño o Producción.
- **Prioridad:** P0 (imprescindible), P1 (necesario para el lanzamiento), P2 (deseable; es lo primero que se recorta).
- **Estimación:** story points en Fibonacci (1, 2, 3, 5, 8, 13). Cada lead estima lo suyo; las tareas de 13 se dividen en el Refinement.
- **Responsable**, **Sprint** y **Épica** (M1 Prototipo, M2 Vertical Slice, M3 Demo Next Fest, M4 Beta, M5 Lanzamiento).

**Regla de revisión:** todo pull request lo revisa otra persona antes de entrar a la rama `develop`.
