# 3 Information Disclosure in Bug Bounty Program

- **Source URL:** https://medium.com/@jm7.zx/3-information-disclosure-in-bug-bounty-program-e0c12f6e25d5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240606024426/https://medium.com/@jm7.zx/3-information-disclosure-in-bug-bounty-program-e0c12f6e25d5
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5530 (id 5530)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Olá, pessoal!

Antes de tudo, é muito importante que você veja meu último post, onde falei sobre minha metodologia de reconhecimento, pois as vulnerabilidades que abordarei hoje foram encontradas através daquele processo. [https://medium.com/@jm7.zx/recon-methodology-in-bug-bounty-a1c903d98451](/@jm7.zx/recon-methodology-in-bug-bounty-a1c903d98451)

Após todo o processo de Recon mencionado, comecei a entrar em cada URL para ver manualmente como funcionava a aplicação e acabei me deparando com essa URL:

https://subdomain.example.com.br/fontawesome-webfont.7xzx66jj27787572ff821749.svg?v=

E como resposta tinha “Acesso Denied” em formato XML

Resolvi interceptar pelo Burp e fui tentando alguns payloads de varias vulnerabilidades pra ver como a aplicação se comportava, até que deu um erro 500 em um payload de SSTI

```
{{4*4}}
```
logo fiquei animado e imaginei um possível SSTI ou SQL INJECTION, tentei vários tipos de payload durantes horas e o WAF sempre bloqueava ou não tinha sucesso, até que decidi testar SQL INJECTION

e quando usei o payload +ORDER+BY+1

Tive como resposta algo totalmente inesperado.

Um XML com a chave de acesso da AWS da empresa

`<AWSAccessKeyId>AKIAR###EXAMPLE####</AWSAccessKeyId>`
Mas sem a SecretKey , Logo a criticidade abaixou.

Depois de ter achado isso fiquei mais motivado para procurar e tirei o dia apenas para analisar o escopo.

Voltei a analisar URLs e decidi enumerar os arquivos javascript da aplicação e depois de alguns minutos lendo código javascript, encontrei uma URL

```
https://app.example.com/82828282828.js
```
Comecei a ler o código até que encontrei dados sensíveis do desenvolvedor da empresa , como CPF , Número de telefone e Nome completo em formato JSON por que esse tipo de informação estava ali exposta não faço a mínima ideia.

Nesse momento já estava satisfeito com as duas falhas mas decidi continuar por mais algumas horas, e analisando outros javascript de outro escopo do programa, acabei encontrando um chave de api interna que poderia ser passada via get pela URL mas com a maioria das funcionaliades com um bom controle de acesso.

E assim reportei as 3 falhas

2 - Médium.

1 - Low.

Sendo todas aceitas.
