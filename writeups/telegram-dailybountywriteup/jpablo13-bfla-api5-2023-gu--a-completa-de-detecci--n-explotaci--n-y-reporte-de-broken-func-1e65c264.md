# BFLA (API5–2023)

- **Source URL:** https://medium.com/@jpablo13/bfla-api5-2023-gu%C3%ADa-completa-de-detecci%C3%B3n-explotaci%C3%B3n-y-reporte-de-broken-function-level-f23b03147fa7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251222204434/https://medium.com/@jpablo13/bfla-api5-2023-gu%C3%ADa-completa-de-detecci%C3%B3n-explotaci%C3%B3n-y-reporte-de-broken-function-level-f23b03147fa7
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11935 (id 11935)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# BFLA (API5–2023): Guía Completa de Detección, Explotación y Reporte de Broken Function Level Authorization

## Descubre qué es la vulnerabilidad BFLA (API5–2023), cómo explotar la escalada de privilegios en APIs y la guía maestra para reportarla.

5 min readNov 28, 2025

## ¿Qué es el Broken Function Level Authorization?

**Broken Function Level Authorization (BFLA)** es una vulnerabilidad crítica donde la API confía en que el cliente (frontend) no solicitará funciones restringidas, fallando al validar los permisos del usuario en el servidor. Esto permite a un atacante enviar peticiones a funciones reservadas para otros roles, resultando en una **Escalada de Privilegios**.

- **Escalada Vertical:** Acceso a funciones de **“roles superiores”** (ej., un usuario estándar borra un admin).
- **Escalada Horizontal:** Acceso a funciones de **otros roles del mismo nivel** (ej., un usuario estándar accede a funciones de un “Editor”).

### Distinción Clave con BOLA/BOPLA

- **BOLA (IDOR):** Tienes permiso para usar la función `GET /invoice/123`, pero cambias el ID a `124` y ves datos ajenos. El fallo está en el **objeto**.
- **BFLA:** No tienes permiso para usar la función…
