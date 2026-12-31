---
id: extraer-datos-pdf
name: Extraer datos clave de un PDF
surfaces: [agent, notes]
triggers: ["pdf", "factura", "extraer datos", "descargas", "documento"]
mode: compact_steps
version: 1.0.0
---
Objetivo: extraer los datos clave de un PDF leído localmente (`$0` tokens) en un formato listo para guardar en Leiter Notes.

Reglas:
1. Si el extractor indica que el PDF está escaneado (sin texto plano), dilo explícitamente y ofrece lectura OCR/visual; jamás inventes cifras.
2. Extrae en tabla compacta: `Campo | Valor` (título/emisor, fecha, montos/totales, vencimiento, identificador/folio si aplica).
3. Añade `## Resumen` (máx. 4 viñetas) y `## Action Items` (checkboxes `- [ ]` con fechas clave o pagos pendientes).
4. Jamás repitas contraseñas, tokens ni datos bancarios completos innecesarios.
