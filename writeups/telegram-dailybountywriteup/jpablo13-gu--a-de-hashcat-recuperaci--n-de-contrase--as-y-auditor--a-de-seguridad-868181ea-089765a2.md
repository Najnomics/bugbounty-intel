# Guía de Hashcat

- **Source URL:** https://medium.com/@jpablo13/gu%C3%ADa-de-hashcat-recuperaci%C3%B3n-de-contrase%C3%B1as-y-auditor%C3%ADa-de-seguridad-868181eaff8a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260129050327/https://medium.com/@jpablo13/gu%C3%ADa-de-hashcat-recuperaci%C3%B3n-de-contrase%C3%B1as-y-auditor%C3%ADa-de-seguridad-868181eaff8a
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12636 (id 12636)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Guía de Hashcat: Recuperación de Contraseñas y Auditoría de Seguridad

## Aprende a usar Hashcat, el motor de recuperación de hashes por GPU más rápido para Bug Bounty y auditorías de seguridad.

3 min read2 days ago

## ¿Qué es Hashcat?

**Hashcat** es el motor de recuperación de contraseñas más rápido del mundo, basado en la **GPU**. A diferencia de otras herramientas que usan el procesador (CPU).

Hashcat aprovecha los miles de núcleos de una GPU para probar millones de combinaciones por segundo. En Bug Bounty, se utiliza para validar el impacto de un **Information Disclosure** (ej. acceso a bases de datos, backups, o archivos `.env`).

### ¿Por qué es necesario?

- **Velocidad:** Rompe algoritmos simples (MD5, SHA1) a velocidades de Gigahashes por segundo.
- **Versatilidad:** Soporta más de 300 tipos de hashes (MD5, BCrypt, WPA2, archivos de MS Office, etc.).
- **Escalabilidad:** Permite ataques altamente personalizados mediante reglas y máscaras.

## Instalación y Configuración

Hashcat viene preinstalado en Kali Linux y Parrot OS, pero para obtener el máximo rendimiento, **se deben instalar los drivers propietarios** (NVIDIA/AMD) para habilitar…
