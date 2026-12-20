# Security Logging and Monitoring Failures (OWASP A09)

- **Source URL:** https://medium.com/@jpablo13/security-logging-and-monitoring-failures-owasp-a09-gu%C3%ADa-completa-de-hacking-bug-bounty-482e518699ca?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250805194250/https://medium.com/@jpablo13/security-logging-and-monitoring-failures-owasp-a09-gu%C3%ADa-completa-de-hacking-bug-bounty-482e518699ca
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10428 (id 10428)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Security Logging and Monitoring Failures (OWASP A09): Guía Completa de Hacking y Bug Bounty

# ¿Qué son los “Security Logging and Monitoring Failures” (OWASP A09:2021)?

La vulnerabilidad **A09:2021 — Security Logging and Monitoring Failures** (Fallas de Logging y Monitoreo) no es un fallo de explotación directa, sino la ausencia de mecanismos efectivos para detectar, alertar y responder ante un ataque. Se maifiesta cuando los sistemas y sus aplicaciones de soporte no logran:

- Registrar actividades anómalas o eventos de seguridad críticos.
- Generar alertas proactivas ante patrones de ataque.
- Proteger los logs de seguridad contra manipulación o eliminación.
- Correlacionar eventos para identificar ataques complejos.

La debilidad en el monitoreo facilita la explotación de otras vulnerabilidades y disminuye la capacidad de respuesta de la organización.

# Impacto en Bug Bounty

Aunque no suele ser un vector directo de explotación que resulte en RCE (Remote Code Execution) o ATO (Account Takeover) inmediato, la ausencia o debilidad en el logging y monitoreo facilita enormemente la explotación de otras vulnerabilidades y reduce la capacidad de respuesta de la…
