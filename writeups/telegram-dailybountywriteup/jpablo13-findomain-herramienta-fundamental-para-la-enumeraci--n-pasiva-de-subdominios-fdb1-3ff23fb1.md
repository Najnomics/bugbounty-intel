# Findomain

- **Source URL:** https://medium.com/@jpablo13/findomain-herramienta-fundamental-para-la-enumeraci%C3%B3n-pasiva-de-subdominios-fdb15a37f667?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251003014038/https://medium.com/@jpablo13/findomain-herramienta-fundamental-para-la-enumeraci%C3%B3n-pasiva-de-subdominios-fdb15a37f667
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11156 (id 11156)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Findomain: Herramienta Fundamental para la Enumeración Pasiva de Subdominios

## Descubre Findomain, una herramienta clave en el *bug bounty* para el reconocimiento rápido y pasivo de subdominios.

3 min readJust now

## ¿Qué es Findomain?

**Findomain** es una herramienta esencial escrita en Rust, diseñada para la enumeración rápida y pasiva de subdominios. Su importancia en bug bounty es enorme porque:

- Detecta subdominios expuestos a través de múltiples fuentes.
- Se integra con APIs públicas y privadas (Virustotal, SecurityTrails, etc.).
- Es mucho más rápido que herramientas tradicionales de enumeración.
- Permite exportar resultados para integrarlos en *pipelines* de *recon*.

**Pasivo vs. Activo:** Findomain se enfoca en la enumeración **pasiva**, extrayendo información de fuentes de terceros sin interactuar directamente con el servidor objetivo. Esto minimiza la huella de reconocimiento, siendo ideal para la fase inicial de *bug bounty*.

## Instalación

Se recomienda instalar la versión precompilada en Linux para mayor sencillez o usar el gestor de paquetes de Rust (`cargo`).
