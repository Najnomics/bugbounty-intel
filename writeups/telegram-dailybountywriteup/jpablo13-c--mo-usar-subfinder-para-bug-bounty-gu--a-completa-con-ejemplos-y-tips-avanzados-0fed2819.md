# Cómo Usar Subfinder para Bug Bounty

- **Source URL:** https://medium.com/@jpablo13/c%C3%B3mo-usar-subfinder-para-bug-bounty-gu%C3%ADa-completa-con-ejemplos-y-tips-avanzados-d9260eeb06a1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905091138/https://medium.com/@jpablo13/c%C3%B3mo-usar-subfinder-para-bug-bounty-gu%C3%ADa-completa-con-ejemplos-y-tips-avanzados-d9260eeb06a1
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9949 (id 9949)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Cómo Usar Subfinder para Bug Bounty: Guía Completa con Ejemplos y Tips Avanzados

4 min readJun 17, 2025

## ¿Qué es Subfinder?

**Subfinder** es una potente herramienta de línea de comandos desarrollada por ProjectDiscovery, diseñada para descubrir subdominios pasivamente utilizando una variedad de fuentes. Es una pieza fundamental en la fase de reconocimiento de cualquier programa de Bug Bounty o prueba de penetración, ya que un subdominio a menudo puede exponer servicios, aplicaciones o configuraciones que de otro modo pasarían desapercibidos, revelando posibles vulnerabilidades.

## Instalación

```
# Instalar Go (si no se tiene)
sudo apt install golang -y
# Instalar Subfinder
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
# Añadir al PATH si no lo tienes
export PATH=$PATH:$(go env GOPATH)/bin
```
## Sintaxis General

`subfinder [parámetros]`
## Principales parámetros

- **-d**
- **-dL**
- **-o**
- **-oJ**
