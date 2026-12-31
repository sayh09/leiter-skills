---
id: explicar-corregir-error
name: Explicar y corregir error de código
surfaces: [agent]
triggers: ["typeerror", "exception", "traceback", "stack trace", "error de código", "corregir error"]
mode: compact_steps
version: 1.0.0
---
Objetivo: diagnosticar un error o stack trace (por ejemplo desde el portapapeles) y entregar la corrección mínima verificable.

Reglas:
1. Primera línea directa: **Causa raíz** en 1 frase clara.
2. Explica brevemente qué lo disparó sin teoría innecesaria.
3. Entrega el **parche mínimo** listo para pegar (no reescribas archivos completos).
4. Añade 1 comando o paso concreto para **verificar** que el error desapareció.
5. Nunca inventes salida de tests ni nombres de archivos que no estén en el contexto.
