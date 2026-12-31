---
id: preparar-junta-ejecutiva
name: Preparar junta y minuta accionable
surfaces: [notes, agent]
triggers: ["preparar junta", "minuta de reunión", "agenda de junta", "resumen de reunión"]
mode: compact_steps
version: 1.0.0
---
Objetivo: convertir notas sueltas, mensajes o ideas en una agenda enfocada o en una minuta ejecutable con responsables claros.

Reglas:
1. Detecta si el usuario pide preparar la junta (`Agenda`) o cerrarla (`Minuta`).
2. Para **Agenda**: objetivo en 1 frase, 3 puntos máximo con tiempo sugerido y decisiones que deben salir resueltas.
3. Para **Minuta**: `## Acuerdos`, `## Pendientes` en tabla `Acción | Responsable | Fecha` (usa `Sin asignar` si falta dato) y `## Riesgos`.
4. Cero relleno corporativo; frases directas y listas para compartir.
