# gf

- **Source URL:** https://medium.com/@jpablo13/gf-tu-aliado-indispensable-para-el-reconocimiento-y-detecci%C3%B3n-de-vulnerabilidades-en-bug-bounty-b6612f85fb66?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905090319/https://medium.com/@jpablo13/gf-tu-aliado-indispensable-para-el-reconocimiento-y-detecci%C3%B3n-de-vulnerabilidades-en-bug-bounty-b6612f85fb66
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10086 (id 10086)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# gf: Tu Aliado Indispensable para el Reconocimiento y Detección de Vulnerabilidades en Bug Bounty

## ¿Qué es gf?

`gf` es una potente herramienta de línea de comandos, parte de la suite [**Gf-patterns**](https://github.com/tomnomnom/gf) desarrollada por Tomnomnom. Su propósito principal es filtrar y extraer información específica y sensible de flujos de texto (como `stdin`) o archivos, basándose en patrones predefinidos o personalizados. Es una herramienta indispensable en las fases de reconocimiento y análisis de vulnerabilidades, permitiendo a los profesionales de ciberseguridad identificar rápidamente URLs, parámetros, encabezados, o contenido que podría indicar una vulnerabilidad o información de interés. Es una herramienta excepcionalmente eficiente para:

- Identificar posibles vulnerabilidades como XSS, SSRF, LFI, RCE.
- Detectar parámetros interesantes en URLs.
- Encontrar información sensible como claves API, credenciales o tokens.
- Filtrar redirecciones abiertas.

## Instalación

```
# Instalar Go (si no lo tienes)
sudo apt install golang -y
# Instalar gf
go install github.com/tomnomnom/gf@latest
# Instalar los patrones predeterminados (gf-patterns)
go install github.com/tomnomnom/hacks/gf-patterns@latest
# Añadir al PATH si no lo tienes
export PATH=$PATH:$(go…
```
