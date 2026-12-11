# Spring Boot Actuator expuesto conduce a Account Takeover (ATO)

- **Source URL:** https://medium.com/@miguelsegovia21/spring-boot-actuator-expuesto-conduce-a-account-takeover-ato-52b8bb0a2155?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@miguelsegovia21
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 13866)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Los *actuators* de **Spring Boot** se emplean para exponer información operacional de la aplicación en tiempo de ejecución, incluyendo estado del sistema, métricas, propiedades de configuración, información general y distintos volcados de diagnóstico.

La falta de autenticación en los *endpoints* expuestos de **Spring Boot Actuator** habilita la explotación de vulnerabilidades críticas, entre ellas el **Account Takeover (ATO)**.

Durante una cacería de bugs me topé con un **Spring Boot Actuator** expuesto. La exposición de los *endpoints* de Spring Boot Actuator suele permitir la explotación de vulnerabilidades críticas, tales como:

- **Ejecución de Código Remoto (RCE).**
- **Fuga de Credenciales y Secretos:** Extrayendo contraseñas, tokens de API y claves de cifrado expuestas en /env o /configprops.
- **Volcado de Memoria JVM (**/heapdump**):** Descargando la memoria del servidor para buscar datos sensibles y sesiones en texto plano.
- **Secuestro de Sesiones (**/sessions**):** Listando tokens y credenciales de usuarios activos para suplantar sus identidades.
- **Mapeo de Rutas Ocultas (**/mappings**):** Exponiendo todos los *endpoints* de la aplicación, facilitando descubrir paneles de administración desprotegidos.
- **Denegación de Servicio (DoS):** Apagando el aplicativo remotamente si el *endpoint* /shutdown está activo.

#### Primera Etapa: Reconocimiento

Con el siguiente comando se realiza un barrido con Nuclei para detectar exposiciones cuya severidad es catalogada como crítica:

nuclei -u https://TARGET.COM -tags exposure -s critical -silent

El recurso /assets/config.json es un fichero de configuración en formato JSON que contiene una gran cantidad de información. Tras un primer vistazo rápido, se observa en dicho objeto estructurado en par clave‑valor la presencia de un *path* denominado /actuator/health.

Con esta información tiramos del hilo, se realiza *fuzzing* y se averigua que existen los siguientes *endpoints* expuestos:

- /actuator
- /actuator/env
- /actuator/sessions
- /actuator/logfile
- /actuator/loggers
- /actuator/beans
- /actuator/configprops
- /actuator/mappings
- /actuator/threaddump
- /actuator/metrics
- /actuator/health
- /actuator/info
- /actuator/scheduledtasks
- /actuator/conditions

#### **Segunda Etapa: obtención de un ID de sesión válido.**

Con el objetivo de explotar la vulnerabilidad *Account Takeover* y escalar privilegios en la aplicación web se procede a analizar los *endpoints* **logfile** y **sessions**.

En el *endpoint* actuator/logfilese encuentra información relevante, donde identificamos rastros recientes de actividad asociada a un usuario que, aparentemente, ha iniciado sesión de manera exitosa.

Con esta información y en el contexto actual, se procede a consultar el *endpoint* con el objetivo de verificar si existe un *token* de sesión activo asociado a dicho usuario.

GET /actuator/sessions?username=USER\_VICTIM

El UUID obtenido se codifica en Base64.

#### Terceta Etapa: explotación ATO y compromiso de la aplicación

Una vez sustraído y codificado el token de sesión, se accede a la aplicación principal y, mediante las **DevTools**, se establece el nuevo valor en la *cookie* denominada SESSION.

En ese punto decidí detener las pruebas, ya que la vulnerabilidad resultó ser lo suficientemente crítica y no era mi intención provocar una disrupción ni comprometer la confidencialidad, integridad o disponibilidad de la información.

Una vez comprometida una cuenta administrativa, continuar explotando el acceso suele quedar fuera de alcance e incluso puede acarrear problemas legales, tal y como se especifica en el *scope* y reglamento de múltiples programas de Bug Bounty.

Se elaboró el informe correspondiente y la vulnerabilidad fue reportada y solucionada de manera inmediata.
