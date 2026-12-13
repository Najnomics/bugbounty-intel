# Bug Bounty desde Cero

- **Source URL:** https://medium.com/@bertolanicami/bug-bounty-desde-cero-de-la-curiosidad-al-primer-hallazgo-6642e3944764?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171825/https://medium.com/@bertolanicami/bug-bounty-desde-cero-de-la-curiosidad-al-primer-hallazgo-6642e3944764
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9668 (id 9668)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty desde Cero: De la Curiosidad al Primer Hallazgo

Una guía práctica, técnica y motivadora para quienes quieren entrar al mundo del Bug Bounty y no saben por dónde empezar.


Empezar en Bug Bounty es como querer hackear un laberinto con miles de puertas… y sin saber si hay una recompensa detrás. En esta guía te comparto lo que aprendí (y sigo aprendiendo) para pasar del “no entiendo nada” al “¡reportado y pagado!”.

# 🧠 ¿Qué es el Bug Bounty?

Es un modelo donde empresas pagan (o reconocen) a personas que encuentran vulnerabilidades en sus sistemas.

# 🔓 Tipos de programas:

Hay distintos tipos de programas:

Los **VDP** (Vulnerability Disclosure Programs) no suelen pagar, pero permiten practicar y ganar reputación.

Los programas **públicos** sí pagan y son accesibles para todos.

Los **privados** requieren invitación, y suelen tener menos competencia.

🎯 *Consejo: Empezá por VDPs, mejorá tu reputación, y luego vas a tener más chances de entrar a programas privados.*

# 💡 ¿Qué tipo de bugs se buscan?

Basado en el [OWASP Top 10](https://owasp.org):

- Broken Access Control
- Inyección de comandos o SQL (Injection)
- Cross-Site Scripting (XSS)
- IDOR (Insecure Direct Object Reference)
- Information Disclosure
- Open Redirects

Podés **practicar** estas vulnerabilidades TryHackMe — Path Bounty Hunter , PortSwigger Academy, Dojo YesWeHack


# 🛠 Herramientas básicas para empezar

Cuando empieces a testear, vas a necesitar herramientas para:

- Descubrir subdominios: `amass`, `subfinder`, `assetfinder`
- Analizar tecnologías: `whatweb`, `Wappalyzer`
- Buscar directorios: `ffuf`, `dirsearch`, `gobuster`
- Interceptar peticiones: `Burp Suite`
- Automatizar hallazgos: `nuclei`, `httpx`

No necesitas saber usar todo a la perfección al principio. Empezá con una o dos y andá sumando.

# 🧪 Caso real: Encontrando un IDOR

Uno de mis primeros bugs fue en una API que devolvía datos de usuarios. Accedía a:

`GET /api/user/12345/details`
Reemplacé el ID por otro número:

`GET /api/user/12346/details`
La API me respondió con información de otro usuario sin verificar si yo tenía permiso para verla. Eso es un **IDOR**. Lo reporté, fue validado, y recibí mi primer bounty

Este tipo de bugs parecen tontos, pero ocurren mucho más seguido de lo que creés.

# 📚 ¿Dónde podés aprender?

- [TryHackMe](https://tryhackme.com/)
- [Hack The Box](https://www.hackthebox.com/)
- Hacker101 CTF
- [Dojo YesWeHack](https://dojo-yeswehack.com/)

# Y no te pierdas a estos creadores:

📖 Leé writeups. Son una mina de oro para aprender cómo piensan otros hackers.

# 📋 Mi checklist básico

1. Leé bien el alcance del programa (scope)
2. Hacé reconocimiento: buscá subdominios, servicios activos, puertos abiertos
3. Explorá la aplicación como si fueras un usuario más
4. Analizá cómo funciona cada formulario, input, parámetro oculto
5. Probá payloads en todos lados: XSS, IDOR, SQLi, etc.
6. Reportá de forma clara, profesional, con pruebas reproducibles
7. Documentá todo lo que hagas

# 🤯 Tips que me cambiaron la forma de hackear

- Automatizá el recon pero **no ignores el testing manual**
- Enfocate en un programa por vez y **estudiá su aplicación a fondo**
- Usá herramientas como `Burp Suite` para interceptar tráfico y modificar requests
- Leé disclosures públicos y replicá bugs de otros
- Probá todos los parámetros, **incluso los que no se ven**
- Tomá notas de todo: incluso de lo que no funciona

# 🧘♀️ Cuida tu cabeza (sí, en serio)

Hacer bug bounty puede ser agotador. No siempre vas a encontrar bugs. A veces te los van a rechazar. Otras veces vas a perder tiempo en cosas que no eran válidas.

Pero todo eso es parte del proceso. Dormí bien, tomá agua, salí a caminar, y nunca olvides por qué empezaste.

# 🎯 Conclusión

Bug Bounty no se trata de ser un genio. Se trata de observar lo que otros no ven, de aprender cada día, y de seguir intentando incluso cuando no ves resultados inmediatos.

Si te gustó esta guía, compartila. Y si te sirvió, escribime o sumate a la comunidad de [Bug Bounty Argentina](https://www.youtube.com/@BugBountyArgentina). Estamos todos en este camino.
