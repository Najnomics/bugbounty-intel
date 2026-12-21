# Consulta DNS e Enumeração com Nameservers

- **Source URL:** https://medium.com/@jjrsilv/consulta-dns-e-enumera%C3%A7%C3%A3o-com-nameservers-2869ae149dac?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906031429/https://medium.com/@jjrsilv/consulta-dns-e-enumera%C3%A7%C3%A3o-com-nameservers-2869ae149dac
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10111 (id 10111)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔄 Consulta DNS e Enumeração com Nameservers

Nos estudos de Bug Bounty, depois de entendermos **WHOIS** e **WHOIS Reverso**, avançamos para outro ponto crucial do **reconhecimento passivo**: a **consulta de DNS** — em especial, a extração de **nameservers** (NS) e o uso dessas informações na nossa estratégia de enumeração.

## 🔍 O que é a consulta de DNS?

A consulta de DNS que abordamos nesta aula não deve ser confundida com o tradicional *Reverse DNS Lookup* (PTR record). Aqui, o foco está em **identificar os servidores DNS (NS)** responsáveis por um determinado domínio. Isso pode ser feito via terminal (tanto no Linux quanto no Windows) ou por meio de ferramentas online.

### Exemplo no Windows:

```
c:\> nslookup
> set q=ns
> dnsexample.com
  dnsexample.com nameserver = n1.dnsexample.com  
  dnsexample.com nameserver = n2.dnsexample.com  
  dnsexample.com nameserver = n3.dnsexample.com
```
### Exemplo no Linux:

```
$ host -t ns dnsexample.com
n1.dnsexample.com  
n2.dnsexample.com  
n3.dnsexample.com
```
## 🧠 Por que isso importa?

Os **nameservers (NS)** revelam quais servidores estão resolvendo o domínio. Com essas informações, podemos:

- Verificar se os servidores são **próprios da empresa** ou fornecidos por **terceiros** (como Cloudflare, HostGator, etc.);
- Descobrir se o alvo tem **infraestrutura própria**, o que geralmente indica uma superfície de ataque maior;
- Encontrar **outras aplicações web** atreladas ao mesmo nameserver, que podem ter passado despercebidas em outras etapas.

Em algumas situações, **usar servidores terceirizados pode limitar a exploração**, e dependendo do contexto, talvez **valha a pena pular** parte da enumeração baseada em NS. (*Claro, isso é caso a caso e exige bom senso.*)

## 🌐 Ferramentas utilizadas na aula

Durante a aula, testamos diversas plataformas para realizar buscas relacionadas aos nameservers e identificar aplicações ligadas a eles:

- [viewdns.info](https://viewdns.info)
- [securitytrails.com](https://securitytrails.com)
- drs.whoisxmlapi.com
- [domaintools.com](https://domaintools.com)

### 💡 **Destaque:**

O [DomainTools.co](https://domaintools.com)m mantém um banco de dados desde **200**2 — uma verdadeira mina de ouro para caçadores de bugs. Mas atenção: o preço da plataforma é bem alto… então vale a pena explorar bem a versão gratuita antes de considerar investir.

## 🎯 Conclusão

Esse tipo de enumeração faz parte do alicerce de uma operação bem-sucedida. O reconhecimento passivo, quando feito com calma e estratégia, pode revelar ativos esquecidos, estruturas mal configuradas e caminhos que nenhum scanner automático mostraria.

*Aprender a ler a superfície digital de um alvo é uma habilidade essencial para quem quer ser mais que um bug hunter de ferramentas. Reconhecimento é arte.*


Para dúvidas técnicas, sugestões ou collabs, é só chamar.
