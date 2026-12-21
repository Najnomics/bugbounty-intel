# Cryptographic Failures

- **Source URL:** https://medium.com/@jpablo13/cryptographic-failures-la-gu%C3%ADa-definitiva-para-hacking-bug-bounty-y-seguridad-web-63a705f8af9f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822073745/https://medium.com/@jpablo13/cryptographic-failures-la-gu%C3%ADa-definitiva-para-hacking-bug-bounty-y-seguridad-web-63a705f8af9f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10182 (id 10182)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **Cryptographic Failures** (OWASP A02): La Guía Definitiva para Hacking, Bug Bounty y Seguridad Web

5 min readJul 11, 2025

En el panorama actual de la ciberseguridad, la protección de datos es primordial. La categoría **A02:2021** de OWASP, conocida como *Cryptographic Failures*, aborda una de las vulnerabilidades más críticas: cuando una aplicación no logra proteger adecuadamente la información sensible, ya sea en tránsito o en reposo.

Esto no se limita únicamente a *fallas en el cifrado*, sino que abarca la ausencia o la implementación defectuosa de cualquier control criptográfico necesario para garantizar la **confidencialidad** y la **integridad** de los datos.

Las causas comunes de estas fallas incluyen:

- **Uso Inadecuado de Cifrado:** No implementar cifrado donde es esencial (por ejemplo, usar HTTP en lugar de HTTPS).
- **Algoritmos Débiles u Obsoletos:** Emplear algoritmos criptográficos que ya no se consideran seguros (como MD5 o SHA1 para contraseñas, o TLS 1.0).
- **Exposición Innecesaria de Datos Sensibles:** Dejar información confidencial visible en logs, respuestas de API, o archivos públicos.
- **Mala Gestión de Claves y Certificados:** Utilizar claves por defecto o “hardcodeadas”, certificados expirados o autofirmados, o almacenar secretos de forma insegura.
