# Identification and Authentication Failures (OWASP A07)

- **Source URL:** https://medium.com/@jpablo13/identification-and-authentication-failures-owasp-a07-hacking-y-bug-bounty-2846761ebcb9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250901115837/https://medium.com/@jpablo13/identification-and-authentication-failures-owasp-a07-hacking-y-bug-bounty-2846761ebcb9?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10357 (id 10357)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Identification and Authentication Failures (OWASP A07): Hacking y Bug Bounty

3 min readJul 29, 2025

En la categoría de Fallos de Identificación y Autenticación (OWASP A07), se agrupan las fallas en los mecanismosican la identidad de usuarios, incluyendo:

- Bypass de login.
- Validaciones incorrectas de tokens o sesiones.
- Fallos en el control de contraseñas.
- Implementaciones débiles de MFA (autenticación multifactor).
- Sesiones inseguras (session fixation, ID predictibles).
- Uso de tokens JWT mal validados.

Este tipo de bug puede llevar al acceso no autorizado a cuentas y es muy crítico en aplicaciones con usuarios autenticados.

## Impacto en Bug Bounty

Las fallas de identificación y autenticación son altamente valoradas en programas de Bug Bounty. Las recompensas son altas si se demuestra:

- Toma de control de cuentas (Account Takeover — ATO).
- Escalada de privilegios.
- Persistencia a través de tokens mal firmados.
- Bypass de autenticación o MFA.
- Exposición de sesiones activas.
