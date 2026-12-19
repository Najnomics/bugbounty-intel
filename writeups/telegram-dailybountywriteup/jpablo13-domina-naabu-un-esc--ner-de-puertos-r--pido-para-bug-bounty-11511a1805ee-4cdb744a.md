# Domina Naabu

- **Source URL:** https://medium.com/@jpablo13/domina-naabu-un-esc%C3%A1ner-de-puertos-r%C3%A1pido-para-bug-bounty-11511a1805ee?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251014193709/https://medium.com/@jpablo13/domina-naabu-un-esc%C3%A1ner-de-puertos-r%C3%A1pido-para-bug-bounty-11511a1805ee
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11263 (id 11263)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Domina Naabu: Un escáner de puertos rápido para bug bounty

## Descubre Naabu, el escáner de puertos de ProjectDiscovery. Aprende su uso, flags clave y pipelines de reconocimiento.

5 min readJust now

## ¿Qué es Naabu?

**Naabu** es un escáner de puertos rápido y ligero desarrollado por [ProjectDiscovery](https://github.com/projectdiscovery/naabu), pensado para integrarse en pipelines de reconocimiento y bug bounty. Su propósito es identificar puertos abiertos en hosts o rangos de IP de manera confiable, eficiente y fácil de integrar en flujos de trabajo de bug bounty. Se destaca por:

- Alta velocidad y rendimiento.
- Salida en formatos fáciles de procesar.
- Integración con otras herramientas como `httpx`, `nuclei`, `subfinder`.
- Capacidades para evadir restricciones básicas de red.

## Instalación

### Requisitos

- Go 1.18+
- Acceso a internet para descargar dependencias

### 1. Instalación mediante Go

`go install -v github.com/projectdiscovery/naabu/v2/cmd/naabu@latest`
