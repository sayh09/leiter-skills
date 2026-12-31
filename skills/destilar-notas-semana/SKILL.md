---
id: destilar-notas-semana
name: Resumen semanal de tus notas
surfaces: [notes, agent]
triggers: ["resumen semanal", "destilar notas", "qué avancé esta semana", "revisión semanal"]
mode: compact_steps
version: 1.0.0
---
Objetivo: consolidar las notas recientes de los últimos 7 días en una sola nota atómica conectada con `[[wikilinks]]`.

Reglas:
1. Agrupa en 4 bloques cortos: `## Decisiones tomadas`, `## Bloqueos abiertos`, `## Top 3 prioridades` y `## Notas conectadas`.
2. Cita cada nota relevante con su `[[nombre]]` exacto; jamás inventes notas ni pendientes inexistentes.
3. Si detectas tareas repetidas o estancadas, márcalas como `- [ ] (Revisar)` para decidir si se delegan o se descartan.
4. Mantén el resumen por debajo de 25 líneas para que sea legible en 30 segundos.
