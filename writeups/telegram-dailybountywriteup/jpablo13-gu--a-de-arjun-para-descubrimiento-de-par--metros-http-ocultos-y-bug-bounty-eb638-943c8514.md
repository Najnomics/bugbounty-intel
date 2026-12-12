# gu%C3%ADa de arjun para descubrimiento de par%C3%A1metros http ocultos y bug bounty eb6384bbcea5

- **Source URL:** https://medium.com/@jpablo13/gu%C3%ADa-de-arjun-para-descubrimiento-de-par%C3%A1metros-http-ocultos-y-bug-bounty-eb6384bbcea5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251103052920/https://medium.com/@jpablo13/gu%C3%ADa-de-arjun-para-descubrimiento-de-par%C3%A1metros-http-ocultos-y-bug-bounty-eb6384bbcea5
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11390 (id 11390)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Guía de Arjun para Descubrimiento de Parámetros HTTP Ocultos y Bug Bounty

## Herramienta para descubrir parámetros HTTP ocultos en apps web (GET/POST, JSON, XML). Esencial para Bug Bounty.

## ¿Qué es Arjun?

Arjun es una herramienta especializada en el descubrimiento de **parámetros HTTP ocultos** en aplicaciones web. A menudo, los parámetros vulnerables no están visibles en la URL ni en formularios, pero la aplicación los utiliza internamente en llamadas a APIs, peticiones POST o en *endpoints* poco documentados.

La detección de estos parámetros es crucial en el ámbito del *Bug Bounty*, ya que pueden ser la clave para explotar vulnerabilidades como

- SQL Injection
- XSS
- File Inclusion
- Open Redirect
- Privilege Escalation

Arjun automatiza este proceso utilizando *wordlists* optimizadas y probando tanto en peticiones **GET** como en **POST**, con soporte para formatos como JSON, XML y multipart/form-data.

## Instalación y Requisitos

Para utilizar Arjun, se requiere tener **Python 3.6 o superior** y **Git** instalados en el sistema.
