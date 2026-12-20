# Software and Data Integrity Failures (OWASP A08)

- **Source URL:** https://medium.com/@jpablo13/software-and-data-integrity-failures-owasp-a08-para-hacking-bug-bounty-y-desarrollo-we-e39cc7bda5d4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822163213/https://medium.com/@jpablo13/software-and-data-integrity-failures-owasp-a08-para-hacking-bug-bounty-y-desarrollo-we-e39cc7bda5d4
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10388 (id 10388)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Software and Data Integrity Failures (OWASP A08): Para Hacking, Bug Bounty y Desarrollo Web

# ¿Qué son las Software and Data Integrity Failures (OWASP A08:2021)?

La vulnerabilidad **A08:2021 — Software and Data Integrity Failures** (Fallos de Integridad de Software y Datos) ocurre cuando una aplicación no verifica adecuadamente la integridad de:

- Software (código, configuraciones, actualizaciones).
- Datos críticos para el negocio.
- Componentes de terceros (librerías, scripts).
- O confía ciegamente en fuentes externas sin validar su legitimidad o integridad.

En esencia, se trata de una falla en la confianza y verificación de lo que la aplicación procesa, ejecuta o descarga. Un atacante puede explotar esto para inyectar código malicioso, alterar datos, o comprometer la integridad del sistema.

# Impacto en Bug Bounty

Las fallas de integridad pueden tener un impacto **crítico** en Bug Bounty, especialmente cuando permiten la inyección de código o la manipulación de datos clave. Son altamente valoradas si se demuestra:

- **Ejecución Remota de Código (RCE):** Si se logra que el servidor ejecute código arbitrario al procesar datos no validados o…
