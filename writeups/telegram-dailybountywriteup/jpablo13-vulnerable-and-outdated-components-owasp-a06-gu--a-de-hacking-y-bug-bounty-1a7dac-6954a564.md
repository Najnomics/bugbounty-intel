# Vulnerable and Outdated Components (OWASP A06)

- **Source URL:** https://medium.com/@jpablo13/vulnerable-and-outdated-components-owasp-a06-gu%C3%ADa-de-hacking-y-bug-bounty-1a7daca12822?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821170904/https://medium.com/@jpablo13/vulnerable-and-outdated-components-owasp-a06-gu%C3%ADa-de-hacking-y-bug-bounty-1a7daca12822
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10319 (id 10319)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Vulnerable and Outdated Components (OWASP A06): Guía de Hacking y Bug Bounty

La vulnerabilidad **A06:2021 — Vulnerable and Outdated Components** (Componentes Vulnerables y Obsoletos) ocurre cuando una aplicación utiliza librerías, dependencias, frameworks o servicios con **vulnerabilidades conocidas (CVEs)** que no han sido actualizadas o parchadas.

Esto aplica a una amplia gama de elementos:

- Librerías de frontend o backend.
- Frameworks (como Laravel, Django, Spring, etc.).
- Sistemas operativos y contenedores (Docker).
- APIs o SDKs de terceros.
- Versiones de sistemas de gestión de contenido (CMS) como WordPress, Joomla, etc.

En el mundo del Bug Bounty, este tipo de bugs es rentable si se demuestra la explotación **real**; simplemente reportar que un componente está desactualizado no suele ser suficiente para una retribución económica.

# Impacto en Bug Bounty

El impacto de esta vulnerabilidad puede ser muy grave, dependiendo del CVE explotado:

- RCE (Ejecución Remota de Código).
- XXE (Entidades Externas XML).
- SQLi (Inyección SQL).
- Path Traversal.
- Toma de control del…
