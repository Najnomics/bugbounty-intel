# Injection

- **Source URL:** https://medium.com/@jpablo13/injection-gu%C3%ADa-completa-de-hacking-bug-bounty-y-prevenci%C3%B3n-a5748ca723c6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905130216/https://medium.com/@jpablo13/injection-gu%C3%ADa-completa-de-hacking-bug-bounty-y-prevenci%C3%B3n-a5748ca723c6?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10222 (id 10222)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **Injection** (OWASP A03): Guía Completa de Hacking, Bug Bounty y Prevención

4 min readJul 15, 2025

Las **Inyecciones** (OWASP A03:2021) son una de las vulnerabilidades más críticas y antiguas en el mundo de la ciberseguridad. Ocurren cuando datos controlados por el usuario se insertan en una consulta o comando sin la validación o sanitización adecuada, permitiendo a un atacante manipular la lógica de ejecución o extraer información sensible.

Este tipo de vulnerabilidad puede afectar diversas áreas de una aplicación:

- **Bases de datos:** SQL Injection (SQLi)
- **Intérpretes de comandos del sistema operativo:** Command Injection (CMDi)
- **Navegadores web:** Cross-Site Scripting (XSS)
- **Servicios de directorio:** LDAP Injection
- **Procesadores de XML:** XML Injection / XXE

## Impacto en el Mundo del Bug Bounty

Para los Bug Bounty Hunters, las vulnerabilidades de inyección son de **altísimo impacto**. Se valoran por el nivel de acceso logrado, que puede incluir:

- Lectura de datos sensibles
- Bypass de autenticación (login)
- Ejecución remota de comandos (RCE)
- Escalación de privilegios
