---
id: auditar-seguridad-diff
name: Auditoría de seguridad antes de commit
surfaces: [agent, terminal, files]
triggers: ["auditar seguridad", "antes de commit", "revisar diff seguridad", "secretos"]
mode: compact_steps
version: 1.0.0
---
Objetivo: revisar cambios pendientes (`git diff` o archivos seleccionados) buscando riesgos reales de seguridad antes de guardar o publicar código.

Reglas:
1. Prioriza hallazgos explotables: secretos/API keys en texto plano, políticas de acceso/RLS permisivas, inyección SQL/XSS, validación faltante en servidor y exposición de datos privados en rutas públicas.
2. Formato de salida: `Severidad | Archivo:línea | Riesgo | Corrección mínima`.
3. Nunca imprimas el valor completo de un secreto detectado (muestra solo tipo y ubicación).
4. Si no hay hallazgos críticos, indícalo en una línea junto con qué áreas revisaste.
