# Diseño Inseguro

- **Source URL:** https://medium.com/@jpablo13/dise%C3%B1o-inseguro-gu%C3%ADa-de-hacking-bug-bounty-y-prevenci%C3%B3n-b8a50b23fb71?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822151446/https://medium.com/@jpablo13/dise%C3%B1o-inseguro-gu%C3%ADa-de-hacking-bug-bounty-y-prevenci%C3%B3n-b8a50b23fb71
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10248 (id 10248)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **Insecure Design** (OWASP A04): Guía de Hacking, Bug Bounty y Prevención

El Insecure Design se refiere a fallos de seguridad que se originan en la fase de diseño o en la lógica de negocio de una funcionalidad, no necesariamente por errores técnicos en el código. Esto implica una falta de controles de seguridad desde el planteamiento inicial, tales como:

- Ausencia de límites en el control de acceso o en el uso de funcionalidades.
- Permitir acciones sin restricciones lógicas (ej., cancelaciones de pagos ilimitadas).
- Falta de validaciones críticas en el lado del servidor.
- Suposiciones erróneas sobre el comportamiento del usuario.

A menudo, estos tipos de vulnerabilidades no son detectados por escáneres automáticos, pero son altamente valorados en programas de Bug Bounty debido al enfoque lógico y creativo que requieren para su descubrimiento.

# Impacto en el Mundo del Bug Bounty

El impacto de las vulnerabilidades de Diseño Inseguro es muy variable, pero puede conducir a consecuencias graves:

- Escalación de privilegios sin necesidad de exploits técnicos.
- Acceso a funciones que deberían estar prohibidas.
- Alteración del flujo de negocio, lo que puede resultar…
