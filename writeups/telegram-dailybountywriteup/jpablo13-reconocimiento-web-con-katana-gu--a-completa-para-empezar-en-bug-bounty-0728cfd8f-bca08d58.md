# Reconocimiento Web con Katana

- **Source URL:** https://medium.com/@jpablo13/reconocimiento-web-con-katana-gu%C3%ADa-completa-para-empezar-en-bug-bounty-0728cfd8f7f4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905104645/https://medium.com/@jpablo13/reconocimiento-web-con-katana-gu%C3%ADa-completa-para-empezar-en-bug-bounty-0728cfd8f7f4
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9804 (id 9804)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Reconocimiento Web con Katana: Guía Completa para Empezar en Bug Bounty

3 min readJun 2, 2025

## ¿Qué es Katana?

**Katana** es un crawler (rastreador web) desarrollado por ProjectDiscovery que permite descubrir rutas, parámetros y endpoints ocultos en aplicaciones web. Es rápido, modular y soporta múltiples técnicas de crawling, lo que lo hace ideal para reconocimiento en Bug Bounty.

## Instalación

```
# Instalar Go (si no se tiene)
sudo apt install golang -y
# Instalar Katana
go install github.com/projectdiscovery/katana/cmd/katana@latest
# Añadir al PATH si no lo tienes
export PATH=$PATH:$(go env GOPATH)/bin
```
## Sintaxis General

`katana [parámetros]`
## Principales parámetros

- **-u**
- **-list**
- **-d**
- **-silent**
- **-o**
- **-json**
