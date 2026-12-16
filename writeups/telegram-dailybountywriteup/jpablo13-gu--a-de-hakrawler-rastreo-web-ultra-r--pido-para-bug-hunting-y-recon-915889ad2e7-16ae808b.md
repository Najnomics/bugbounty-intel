# Guía de Hakrawler

- **Source URL:** https://medium.com/@jpablo13/gu%C3%ADa-de-hakrawler-rastreo-web-ultra-r%C3%A1pido-para-bug-hunting-y-recon-915889ad2e77?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260228131410/https://medium.com/@jpablo13/gu%C3%ADa-de-hakrawler-rastreo-web-ultra-r%C3%A1pido-para-bug-hunting-y-recon-915889ad2e77
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12733 (id 12733)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Guía de Hakrawler: Rastreo Web Ultra Rápido para Bug Hunting y Recon

## Domina Hakrawler: el crawler en Go para descubrir endpoints, archivos JS y rutas ocultas en tus auditorías de ciberseguridad.

4 min read4 days ago

## ¿Qué es Hakrawler?

Es un rastreador web (crawler) ultra veloz escrito en Go. A diferencia de los navegadores pesados, Hakrawler analiza el HTML y los archivos JavaScript en busca de enlaces, formularios y endpoints sin la sobrecarga de renderizar la página completa.

**¿Por qué un Bug Hunter debe usarla?**

- **Velocidad:** Es ideal para escaneos iniciales masivos.
- **Descubrimiento de Endpoints:** Encuentra rutas ocultas en archivos JS que no aparecen en el rastreo normal.
- **Minimalismo:** Su salida está diseñada para ser procesada por otras herramientas (Unix-way).

## Instalación y Configuración

### Usando Go (Recomendado)

Asegúrate de tener Go instalado y configurado en tu `$PATH`.

`go install github.com/hakluke/hakrawler@latest`
### En Kali Linux

Puedes instalarlo directamente desde los repositorios oficiales, aunque suele…
