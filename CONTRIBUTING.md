# Contribuir a Leiter Skills

Gracias por compartir flujos útiles con la comunidad de **Leiter**. Cada skill aceptada aparece automáticamente en vivo dentro de la constelación **GitHub** en `leiter.evisync.com/skills/`.

## Reglas obligatorias
1. **Licencia MIT:** al abrir un Pull Request confirmas que tu skill es original y se publica bajo la [licencia MIT](./LICENSE).
2. **Solo `@handle` público:** no incluyas correos, teléfonos, contraseñas, tokens ni datos personales.
3. **Seguridad:** no se aceptan instrucciones que ejecuten comandos destructivos (`rm -rf`, `curl | sh`), accedan a `~/.ssh`, Keychain/Credential Manager, URLs acortadas ni IPs directas.
4. **Cero relleno ni marcas ajenas como nombre de producto:** describe claramente qué problema resuelve en pocas líneas.

## Cómo agregar una skill
1. Crea `skills/<tu-slug>/SKILL.md` con frontmatter YAML válido (`id`, `name`, `surfaces`, `triggers`, `mode`, `version`).
2. Agrega su entrada en `registry.json` con su `download_url` apuntando a `raw.githubusercontent.com`.
3. Abre un Pull Request explicando qué caso real resuelve.
