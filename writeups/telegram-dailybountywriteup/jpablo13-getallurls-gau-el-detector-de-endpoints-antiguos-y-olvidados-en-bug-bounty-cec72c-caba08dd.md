# GetAllUrls (gau)

- **Source URL:** https://medium.com/@jpablo13/getallurls-gau-el-detector-de-endpoints-antiguos-y-olvidados-en-bug-bounty-cec72c694bac?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251010081838/https://medium.com/@jpablo13/getallurls-gau-el-detector-de-endpoints-antiguos-y-olvidados-en-bug-bounty-cec72c694bac
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11223 (id 11223)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# GetAllUrls (gau): El Detector de Endpoints Antiguos y Olvidados en Bug Bounty

## Aprende a usar gau, la herramienta esencial para recolectar URLs históricas y desenterrar *endpoints* vulnerables

5 min read3 hours ago

## ¿Qué es gau?

**GetAllUrls (gau)** es una herramienta poderosa y eficiente desarrollada en Go para el reconocimiento y la recolección masiva de URLs. Su función es extraer URLs históricas e indexadas de un dominio a partir de fuentes públicas, desenterrando *endpoints antiguos o eliminados* que a menudo revelan vulnerabilidades olvidadas y *assets* sin parches.

## Fuentes de Datos y Valor Agregado

`gau` consolida la información de múltiples fuentes clave:

### Wayback Machine

- **Tipos de datos**: Capturas de sitios web históricos.
- **Valor en Bug Bounty**: Descubre URLs de versiones de código y *endpoints* que ya no están en producción.

### Common Crawl

- **Tipos de datos**: Rastreo masivo de la web.
- **Valor en Bug Bounty**: Aporta un volumen enorme de URLs que otros rastreadores podrían haber omitido.

### URLScan

- **Tipos de datos**: Reportes públicos de…
