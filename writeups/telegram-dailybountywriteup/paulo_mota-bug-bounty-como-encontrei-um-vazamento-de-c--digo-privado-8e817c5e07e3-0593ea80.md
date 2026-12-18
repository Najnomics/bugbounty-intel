# Bug Bounty

- **Source URL:** https://medium.com/@paulo_mota/bug-bounty-como-encontrei-um-vazamento-de-c%C3%B3digo-privado-8e817c5e07e3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231012150848/https://medium.com/@paulo_mota/bug-bounty-como-encontrei-um-vazamento-de-c%C3%B3digo-privado-8e817c5e07e3
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3916 (id 3916)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty: como encontrei um vazamento de código privado

--

Fala pessoal! A pedido de alguns amigos, venho compartilhar como encontrei uma vulnerabilidade High (alta) de vazamento de código fonte em uma VDP (Vulnerability Disclosure Program) na plataforma Intigriti, minha predileta. A vulnerabilidade é considerada alta pois configura um vazamento de propriedade intelectual da empresa testada.

# Contexto

O programa específico é de uma empresa do ramo de jogos que possui um escopo amplo, incluindo empresas e ativos adquiridos por ela, e através desta informação escolhi meu alvo. O alvo vulnerável escolhido por mim é um "braço", uma filial desta empresa grande .

# O bug

**Plataforma do programa:** Intigriti

**Nome original:** [CWE-200: Exposure of Sensitive Information to an Unauthorized Actor](https://cwe.mitre.org/data/definitions/200.html)

**Criticidade:** High (Alta!)

**Ferramentas que utilizei para encontrar:** Crunchbase, [dirsearch](https://github.com/maurosoria/dirsearch), [subfinder](https://github.com/projectdiscovery/subfinder), [Shodan](https://www.shodan.io/dashboard) e Firefox

**Bounty**: 0, por se tratar de uma VDP

# Relato

A empresa (o alvo, não a Intigriti. A Intigriti é sempre muito rápida) demorou um bom tempo para responder ao meu report (4 meses aproximadamente) e por isso talvez eu não lembre de alguns detalhes desse achado.

1. Escolhendo o alvo

Ao ler o escopo do programa desta empresa, identifiquei que o escopo era aberto. Ou seja, todos os IPs, websites, filiais e aquisições desta companhia estavam dentro do escopo. Pensando nisto, fui investigar quais eram suas filiais através do [https://www.crunchbase.com/](https://www.crunchbase.com/) . O Crunchbase traz informações muito interessantes sobre empresas, mas para mim como bug hunter o mais importante são as aquisições e "braços" de uma empresa grande.

2\. Mãos à obra

Depois de uma criteriosa avaliação, selecionei 2 ou 3 empresas e fiz aquela enumeração básica e clássica que todo hunter/pentester faz inicialmente. Domínios, e subdomínios utilizando o [subfinder](https://github.com/projectdiscovery/subfinder), dei uma olhada nos IPs e certificados utilizando o [Shodan](https://www.shodan.io/dashboard), e aquela coisa toda.

Mas foi através do subfinder que encontrei um endpoint interessante:

registry.xyz.com


Sua página principal ("/") não continha informações interessantes, então utilizei o dirsearch para descobrir diretórios interessantes naquele website. Após analisar o output do dirsearch, descobri que ali havia um Verdaccio, uma espécie de repositório privado para empresas que **não querem** jogar seus códigos publicamente no Github ou outra plataforma:

O grande problema era que todos os códigos privados da empresa estavam públicos e disponíveis para download. Procurei em diversos repositórios da internet, e os códigos não estavam publicados em mais lugar algum, nem no github dos desenvolvedores (precisei fazer um OSINT para descobrir hehhehe).

Dentro deste repositório, por ser uma empresa de games, havia todos os scripts anti-cheat da empresa, da lógica de alguns jogos, dentre outros que consegui baixar para o meu PC e dar uma olhada para ver se conseguia alguma info a mais. Infelizmente os códigos não possuíam nenhuma informação sensível como credenciais, bancos de dados, servidores, etc.

Percebi que a criticidade da vulnerabilidade era alta quando o repositório Verdaccio possuía links para a documentação dos códigos, mas ao abrir eu era direcionado para SSO Google da empresa em questão. Traduzindo: a documentação do código era privada, mas o código estava público para quem encontrasse.

Meu report (editado, removendo a identidade da empresa):

*As I found on Crunchbase, xyz.com was bought by ABCD and now it’s part of it since 2XXX.*

*Hello ABCD and Intigriti. I’ve found a Verdaccio panel with disclosed repositories, that allows an attacker to read and get informations from the files and codes. The documentation for most of the codes is private and requires SSO via Google to read but all the codes are downloadable.*

*Documentation URL example: \[link\]*

*Examples of repos:*

*-...xyz.core.cheatsystem -...xyz.uiparticles -…/playable-buildercommonjs -…/playable-builder*

Impact: Intellectual Property (IP) Exposure, creation of new hacks for the games, security vulnerabilities, competitors may gain access to sensitive information, allowing them to replicate products or services without incurring research and development costs.
