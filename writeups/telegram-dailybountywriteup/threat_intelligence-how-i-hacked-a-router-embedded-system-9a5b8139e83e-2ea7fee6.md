# How i hacked a router (embedded system)

- **Source URL:** https://medium.com/@Threat_Intelligence/how-i-hacked-a-router-embedded-system-9a5b8139e83e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240107132005/https://medium.com/@Threat_Intelligence/how-i-hacked-a-router-embedded-system-9a5b8139e83e
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4503 (id 4503)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How i hacked a router (embedded system)

--

## Hi Friends

Un saludo muy especial para el publico hispanohablante y para todos en general. Hoy quiero mostrarle como gane acceso a un **Router** o sistema embebido **(enbedded system)** de una manera muy trivial.

Los sistemas embebidos o **SBC** (Single-board-computer) son sistemas informáticos basados en un microprocesador que cumple una o muy pocas funciones en especifico, como cámaras IP, Routers, etc.

## Lets’s start

Como ya tenia una dirección IP del objetivo, lo primero que hago es una búsqueda **whois** inversa para identificar su bloque de direcciones IP publicas o rangos de IPs **(inetnum)**. Y con eso puedo hacer un escaneo a todos los host de su red para identificar vulnerabilidades o información sensible y cualquier cosa interesante. Siempre hay cosas interesantes allí afuera.

*whois \<targetIP>*

**Nota:** Inetnum es una base de datos de de registros públicos de IPs.

Después de conseguir su rango de red, ejecuto **zmap** para escanear toda su red en el puerto 8081, **httpx** para validar los host activos y **tee** para guardar los resultados en un archivo **txt** para su posterior análisis.

*zmap -p \<TargetPort> \<IPRange> | httpx -silent | tee filename.txt*

Como ya tengo varios host que funcionan y son muchos, lo que hago es utilizar un reconocimiento visual (**Visual Recon**) con la ayuda de la herramienta **Aquatone** para tomar capturas de pantalla (screenshots) a los sitios web, así como, generar informes detallados en diferentes formatos y registrar los las respuestas de los **Headers** del servidor web.

Nota: también puedes usar la herramienta **httpscreenshot**

*cat \<yourUrls.txt> | aquatone*

Lo que hago ahora es, tomarme el tiempo de ir a visualizar cada captura de pantalla en busca de software obsoleto o información sensible, pero me llama la atención un login page de un router Huawei.

Inmediatamente escribo su IP en la barra de búsqueda del navegador y busco en Google credenciales de fabrica para ese modelo en especifico y BOOM!, acceso concedido…

También puedo utilizar herramientas de **“ping”** y **“traceroute”** directamente desde el panel web, así como los visualizar los **Logs** y hacer un **Port Forwarding:**

Esta red tenía varios sistemas embebidos, como cámaras IP Hikvision, un sistema de detección de intrusos(IDS) y algunos routers mas.

Como pueden observar, esto es un descuido muy grande por parte del administrador de red o de los encargados del mantenimiento de la red, aunque cabe mencionar que tuve suerte al encontrar esto. Y eso ha sido todo por hoy chic@s, espero que tengan un excelente día.

Y para un próxima ocasión :)
