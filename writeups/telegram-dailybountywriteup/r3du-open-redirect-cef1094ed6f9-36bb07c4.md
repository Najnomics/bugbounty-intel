# Open redirect

- **Source URL:** https://medium.com/@r3du/open-redirect-cef1094ed6f9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142325/https://medium.com/@r3du/open-redirect-cef1094ed6f9
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3354 (id 3354)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open redirect

Com o avanço das tecnologias, surgem novas oportunidades, mas também novos desafios. Um desses desafios é a vulnerabilidade conhecida como “Open redirect”. Neste artigo, exploraremos em detalhes o que é um open redirect, como pode ser explorado por agentes mal-intencionadas e as melhores práticas para se proteger contra essa ameaça.

### O que é?

O open redirect é uma falha comum encontrada em aplicativos da web, permitindo que um atacante redirecione usuários de um site legítimo para um site malicioso. Essa vulnerabilidade ocorre quando um aplicativo não valida adequadamente os parâmetros ou URLs de redirecionamento fornecidos pelo usuário.

### Como encontrar?

O primeiro passo é encontrar as URLs de redirecionamento, embora elas não possuam um padrão para o nome do parâmetro de redirecionamento, é comum elas terem os seguintes nomes:

- url=
- next=
- redir=
- redirection=
- redirectUrl=
- return=
- returnUrl=

### Como os agentes maliciosos utilizam?

Uma tática comumente utilizada é o phishing, onde os atacantes enganam os usuários, enviando links aparentemente legítimos que, quando clicados, redirecionam para um site malicioso. Isso pode levar ao roubo de informações pessoais dos usuários.

### Exemplo:

**Funcionamento normal do redirect:** Nesse exemplo o siteVitima apenas redireciona para um site ou pagina desejada seguindo o fluxo normal de redirecionamento

siteVitima.com?redirect=https://siteDestino.com

**Funcionamento com open redirect:** Nesse outro exemplo o siteVitima é legitimo porem ele teve sua URL alterada para quando o usuário utilizar ser redirecionado para o siteMalicioso

siteVitima.com?redirect=https://siteMalicioso.com

No caso do phishing, imagine o cenário na imagem abaixo: o site fictício **bitcoinmaster.com** possui a falha de open redirect. O atacante cria um twitter, através de contas falsas e impulsionamento consegue visibilidade, e faz um post idêntico a este. O usuário clica no link e é redirecionado para a página de login. Ao inserir as credenciais corretas, ele é redirecionado para um site malicioso (note que na imagem é adicionado um “r” a mais, redirecionando para **bitcoinmasterr.com**), que apresenta a exata mesma tela de login. Provavelmente, o que você vai fazer? Vai pensar que errou as credenciais e as reinsere. Com isso, o atacante obtém acesso às suas credenciais.

### Impactos

Ao redirecionar usuários para sites maliciosos que o atacante tem o controle, ele pode realizar uma série de ações de acordo com o seu objetivo como roubo de credenciais e até instalação de um malware.

### Conclusão

O open redirect representa um risco para aplicativos web e pode ser explorada por agentes mal intencionados para realizar ataques. O impacto pode resultar em danos financeiros, roubo de informações confidenciais e comprometimento da privacidade dos usuários.
