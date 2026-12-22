# Cómo TLS Pass Through Ayuda a Reducir el Ruido en Burp Suite

- **Source URL:** https://medium.com/@ArtsSEC/c%C3%B3mo-tls-pass-through-ayuda-a-reducir-el-ruido-en-burp-suite-091b2b06d165?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250304144839/https://medium.com/@ArtsSEC/c%C3%B3mo-tls-pass-through-ayuda-a-reducir-el-ruido-en-burp-suite-091b2b06d165
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8957 (id 8957)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Durante las pruebas de seguridad uno de los desafíos es la sobrecarga de información en los logs, lo que puede dificultar la identificación de datos realmente relevantes.

Cuando se intercepta y registra todo el tráfico, se genera una gran cantidad de datos que, en muchos casos, no aportan valor al análisis. Este “*ruido*” puede hacer que sea complicado detectar vulnerabilidades o comportamientos anómalos, además de ralentizar el proceso de las pruebas.

Para mitigar este problema se puede utilizar ***TLS Pass Through***. Esta técnica permite que ciertos flujos de tráfico cifrado pasen directamente sin ser interceptados o registrados de forma detallada. Al aplicar esta configuración, se reduce la cantidad de datos innecesarios, permitiendo al analista concentrarse en la información crítica para la evaluación de la seguridad.

La configuración se hace desde ***Tools > Proxy > TLS Pass Through***.

Host o IP range para agregar:

```
.*\.google\.com
.*\.gstatic\.com
.*\.googleapis\.com
.*\.cloudfront\.net
.*\.akamaihd\.net
.*\.cdn\.net
.*\.fastly\.net
.*\.microsoft\.com
.*\.live\.com
.*\.office\.com
.*\.windows\.net
.*\.apple\.com
.*\.icloud\.com
.*\.facebook\.com
.*\.fbcdn\.net
```
Puedes usar TLS pass Through de dos maneras diferentes:

1. Añadir objetivos específicos de TLS Pass Through.
2. Aplicar TLS Pass Through a todos los elementos fuera de alcance.

Por último, es importante mencionar que la configuración de TLS Pass Through son **configuraciones del proyecto**. Se aplican únicamente al proyecto actual.

Si deseas guardar esta configuración, puedes hacer clic en **Settings > Save Settings**. Allí podrás guardarla en formato .json y reutilizarla en futuras ocasiones.

**Ejemplo:**

```
{
    "proxy":{
        "ssl_pass_through":{
            "apply_to_out_of_scope_items":true,
            "automatically_add_entries_on_client_ssl_negotiation_failure":false,
            "rules":[
                {
                    "enabled":true,
                    "host":".*\\.google\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.gstatic\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.googleapis\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.cloudfront\\.net",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.akamaihd\\.net",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.cdn\\.net",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.fastly\\.net",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.microsoft\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.live\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.office\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.windows\\.net",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.apple\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.icloud\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.facebook\\.com",
                    "protocol":"any"
                },
                {
                    "enabled":true,
                    "host":".*\\.fbcdn\\.net",
                    "protocol":"any"
                }
            ]
        }
    }
}
```
