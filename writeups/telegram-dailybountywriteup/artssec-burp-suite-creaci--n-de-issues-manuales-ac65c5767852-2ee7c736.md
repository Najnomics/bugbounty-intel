# Burp Suite — Creación de Issues Manuales

- **Source URL:** https://medium.com/@ArtsSEC/burp-suite-creaci%C3%B3n-de-issues-manuales-ac65c5767852?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250411190554/https://medium.com/@ArtsSEC/burp-suite-creaci%C3%B3n-de-issues-manuales-ac65c5767852
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8757 (id 8757)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
***Burp Suite Professional*** ofrece la opción de **creación de issues manuales**, una funcionalidad para reportar vulnerabilidades dentro de la propia herramienta. Esto permite documentar hallazgos personalizados que el escáner automatizado podría no detectar, facilitando un análisis más detallado y preciso.

# **Beneficios**

Durante las auditorías, identificamos vulnerabilidades que no siempre son detectadas por los escaneos automáticos. Por ello, consideramos que esta funcionalidad aporta grandes beneficios:

- Documentar vulnerabilidades personalizadas sin depender de escaneos automáticos.
- Mantener la trazabilidad de las vulnerabilidades detectadas manualmente.
- Adjuntar evidencias directamente en Burp Suite para generar reportes más detallados.
- Facilitar la colaboración entre equipos.
- Integrarse con otros sistemas.

# Creación de un Issue Manual en Burp Suite

Para documentar una vulnerabilidad de forma manual, primero debemos seleccionar una solicitud o respuesta HTTP, ya sea de manera total o parcial. Luego, hacemos clic derecho y elegimos ***Record an issue > Create an issue***.

Allí se deben completar algunos campos, obligatorios y opcionales:

- **Name**: Define un nombre o etiqueta para el issue, por ejemplo: *IDOR en el parámetro produId.*
- **HTTP service**: Indica el protocolo, puerto y dominio. Esto se autocompleta desde la solicitud HTTP.
- **Path:** La ruta de la URL. Esto se completa automáticamente a partir de la solicitud HTTP.
- **Issue severity:** Severidad, podemos definir Alta, media, baja o informativa.
- **Issue confidence:** Confianza, podemos definir Tentativa, firme o cierta.
- **Issue detail (optional)**: Detalles opciones, del problema encontrado y por qué representa un riesgo.
- **Remeditation (optional)**: Proporciona sugerencias de mitigación para que el equipo de desarrollo pueda solucionar el problema.

Si se desea resaltar (*highlight*) una parte del mensaje en la entrada del issue, hay que seleccionar la parte a resaltar de una Solicitud/Respuesta HTTP en el editor de mensajes.

Una vez completados los campos, se debe guardar el issue, y este aparecerá en la lista de **Issues** dentro de Burp Suite

# Añadir Múltiples Solicitudes y Respuestas a un Issue Manual

Para añadir una Solicitud/Respuesta HTTP adicional a un **Issue manual ya creado**, se realizan los siguientes pasos:

**1).** Hacer clic derecho sobre la solicitud o respuesta y seleccionar ***Record an issue > Add to manually created issue***.

**2).** En el cuadro de diálogo ***Add to an issue***, buscamos el issue manual.

Luego se debe seleccionar el issue existente en la tabla y hacer clic en ***Add to issue***.
