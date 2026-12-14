# Guía de Inyección NoSQL

- **Source URL:** https://medium.com/@jpablo13/gu%C3%ADa-de-inyecci%C3%B3n-nosql-fundamentos-tipos-explotaci%C3%B3n-y-mitigaci%C3%B3n-337cfe82f11d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260512215111/https://medium.com/@jpablo13/gu%C3%ADa-de-inyecci%C3%B3n-nosql-fundamentos-tipos-explotaci%C3%B3n-y-mitigaci%C3%B3n-337cfe82f11d
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13544 (id 13544)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Guía de Inyección NoSQL: Fundamentos, Tipos, Explotación y Mitigación

## Aprende los fundamentos de la inyección NoSQL, vectores de ataque en MongoDB y estrategias avanzadas de explotación y defensa.

8 min read21 hours ago

## ¿Qué es la Inyección NoSQL?

La inyección NoSQL es una vulnerabilidad de seguridad web en la que un atacante puede interferir con las consultas que una aplicación realiza a una base de datos NoSQL. El impacto potencial incluye:

- Anular mecanismos de autenticación (Auth Bypass → Account Takeover).
- Extraer datos sensibles carácter por carácter (Blind/Boolean/Time-Based).
- Modificar o eliminar datos masivamente.
- Ejecutar código JavaScript en el servidor de base de datos (RCE limitado vía `$where`).
- Acceder a colecciones internas o metadatos de cloud (SSRF encadenado).
- Causar denegación de servicio (DoS) mediante queries exhaustivas.

A diferencia de las bases de datos SQL, las NoSQL utilizan modelos de datos y lenguajes de consulta propios. Los vectores de ataque varían por motor: lo que funciona en MongoDB raramente funciona directamente en DynamoDB o Firebase.
