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

📥 **[Descargar la organización de reuniones y el calendario completo (Excel)](https://raw.githubusercontent.com/wiki/Arested24/hair-say/Planificacion_Hair_Say.xlsx)**: hojas *Reuniones* y *Calendario reuniones*, con la fecha de cada reunión de los 26 sprints.

| Reunión | Cuándo | Horario | Duración | Quiénes | Sale con |
|---|---|---|---|---|---|
| Daily | Lunes a viernes | 10:00 | 10 min | Todo el equipo | Cada bloqueo con un responsable |
| Sprint Planning | Lunes de la semana 1 (reemplaza la Daily) | 10:00 | 1 h | Todo el equipo | Objetivo del sprint y tareas en Ready |
| Backlog Refinement | Miércoles de la semana 2 | 18:00 | 30 min | Productor y los cuatro leads | Tareas del próximo sprint estimadas (8 pts o menos) |
| Sprint Review | Viernes de la semana 2 | 17:00 | 45 min | Todo el equipo (y Whitethorn al cierre de cada hito) | Feedback cargado al backlog y riesgos revisados |
| Sprint Retrospective | Viernes, después de la Review | 17:45 | 30 min | Todo el equipo | 1 o 2 acciones de mejora con responsable |

Facilita todas el Productor. Son unas **4,4 horas por persona por sprint** (alrededor del 5,5% del tiempo de trabajo). Los horarios son una propuesta y se ajustan en equipo.

**Daily:** cada uno responde tres cosas: qué hice, qué voy a hacer y si tengo algún bloqueo. Si hay un bloqueo, se resuelve después, con quien haga falta. Quien no puede asistir deja su update por escrito en #daily antes de las 10:00.

**Revisión de hito con Whitethorn:** al cerrar cada épica (sprints 4, 10, 17, 21 y 26), la Sprint Review se hace con el publisher para validar el hito.

**Reglas:**

1. Empiezan y terminan a horario; si una se pasa, se corta y se sigue por chat.
2. Las decisiones de cada reunión quedan escritas en #producción el mismo día.
3. La Retrospective es un espacio seguro: se critica el proceso, nunca a las personas.
4. Si una reunión cae en feriado, se pasa al día hábil anterior o siguiente.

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
