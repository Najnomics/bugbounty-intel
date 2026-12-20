# Guía de Assetfinder

- **Source URL:** https://medium.com/@jpablo13/gu%C3%ADa-de-assetfinder-descubre-subdominios-r%C3%A1pidamente-para-bug-bounty-y-red-team-c571f108e67a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250829035308/https://medium.com/@jpablo13/gu%C3%ADa-de-assetfinder-descubre-subdominios-r%C3%A1pidamente-para-bug-bounty-y-red-team-c571f108e67a
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10927 (id 10927)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Guía de Assetfinder: Descubre subdominios rápidamente para Bug Bounty y Red Team

## 1. Introducción

**Assetfinder** es una herramienta desarrollada en **Go** por Tomnomnom, diseñada para el descubrimiento de subdominios. Esta tarea es fundamental en la fase de reconocimiento (recon) de un programa de bug bounty.

Al automatizar consultas en diversas fuentes públicas, Assetfinder ayuda a expandir la superficie de ataque y aumenta las probabilidades de encontrar vulnerabilidades.

## 2. Instalación

Assetfinder está escrito en Go, por lo que es necesario tener Go instalado previamente. Puedes descargar el instalador oficial desde la [página de descargas de Go](https://go.dev/dl/).

Una vez que Go esté instalado, puedes seguir estos pasos:

```
# Instalar Assetfinder
go install github.com/tomnomnom/assetfinder@latest
# Añadir el binario al PATH
export PATH=$PATH:~/go/bin
# Verificar instalación
assetfinder -h
```
## 3. Uso básico y opciones clave

El uso de Assetfinder es sencillo y directo. El comando básico para buscar subdominios es `assetfinder [dominio]`.

### 3.1 Uso básico

`assetfinder ejemplo.com`
