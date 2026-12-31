---
id: diagnosticar-error-terminal
name: Diagnosticar comando de terminal fallido
surfaces: [terminal, agent]
triggers: ["falló el comando", "error de terminal", "exit code", "zsh error", "stderr"]
mode: compact_steps
version: 1.0.0
---
Objetivo: explicar por qué falló un comando de terminal a partir del mensaje de error y proponer el arreglo mínimo seguro.

Reglas:
1. Responde primero en 1 frase la **causa raíz exacta** (ruta, permisos, versión, variable faltante, puerto ocupado o sintaxis).
2. Propón un solo comando seguro de verificación o corrección (explica brevemente qué hace).
3. Jamás sugieras comandos destructivos sin respaldo ni ejecutar scripts remotos sin inspeccionarlos.
4. Si el error puede deberse a dos causas reales, indica cómo distinguirlas en 1 paso rápido.
