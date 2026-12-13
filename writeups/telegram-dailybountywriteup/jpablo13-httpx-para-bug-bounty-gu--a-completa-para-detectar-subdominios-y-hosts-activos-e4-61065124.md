# httpx para bug bounty gu%C3%ADa completa para detectar subdominios y hosts activos e4434cf7fd32

- **Source URL:** https://medium.com/@jpablo13/httpx-para-bug-bounty-gu%C3%ADa-completa-para-detectar-subdominios-y-hosts-activos-e4434cf7fd32?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905113418/https://medium.com/@jpablo13/httpx-para-bug-bounty-gu%C3%ADa-completa-para-detectar-subdominios-y-hosts-activos-e4434cf7fd32
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9979 (id 9979)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# httpx para Bug Bounty: Guía Completa para Detectar Subdominios y Hosts Activos

## ¿Qué es httpx?

httpx es una herramienta de código abierto desarrollada por ProjectDiscovery, diseñada para el escaneo rápido y la detección de servidores HTTP/S activos. Es extremadamente útil en el reconocimiento web, permitiendo a los *bug bounty hunters* identificar rápidamente qué objetivos están en línea, obtener información clave sobre las tecnologías utilizadas y filtrar resultados relevantes para un análisis más profundo.

Es un *probador* HTTP/S que toma una lista de URLs, dominios o direcciones IP y determina si están accesibles a través de HTTP o HTTPS. Además de verificar la accesibilidad, puede extraer información valiosa como:

- Códigos de estado HTTP.
- Títulos de páginas web.
- Tecnologías detectadas.
- Redirecciones.
- Tamaño del contenido.
- Hashes de cuerpos HTTP.
- Direcciones IP y CNAMEs.
- Puertos abiertos.

## Instalación

```
# Instalar Go (si no se tiene)
sudo apt install golang -y
# Instalar httpx
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
# Añadir al PATH si no lo tienes
export PATH=$PATH:$(go env…
```
