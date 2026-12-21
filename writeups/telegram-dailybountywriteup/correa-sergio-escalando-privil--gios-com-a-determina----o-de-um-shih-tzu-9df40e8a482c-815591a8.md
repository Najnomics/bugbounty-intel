# Escalando Privilégios com a Determinação de um Shih Tzu

- **Source URL:** https://medium.com/@correa-sergio/escalando-privil%C3%A9gios-com-a-determina%C3%A7%C3%A3o-de-um-shih-tzu-9df40e8a482c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905221938/https://medium.com/@correa-sergio/escalando-privil%C3%A9gios-com-a-determina%C3%A7%C3%A3o-de-um-shih-tzu-9df40e8a482c
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9646 (id 9646)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Escalando Privilégios com a Determinação de um Shih Tzu

Olá!

Quando estamos jogando *CTFs* (*Capture the Flag*), realizando *Pentests* ou atuando em plataformas de *Bug Bounty*, uma das imagens mais associadas envolve várias linhas de código e ferramentas para automatizar ações.

No entanto, alguns comportamentos podem ser tão importantes quanto as ferramentas para alcançar objetivos aparentemente complexos. Por exemplo, observe como um *Shih Tzu* é capaz de superar obstáculos com criatividade, estratégia e paciência. Ele (Bob) sempre encontra formas engenhosas de conquistar minha atenção, e essa persistência é uma lição valiosa.

Neste *post*, vamos explorar como a astúcia de um *Shih Tzu* pode nos inspirar a entender e dominar o escalonamento de privilégios em diferentes sistemas operacionais.

Antes que esqueça, caso ainda não conheça desafios de *Capture The Flag* (*CTF*), em outro *post* expliquei o formato, o funcionamento e compartilhei a experiência que adquiri ao criar alguns desafios. Se ficou interessado, basta clicar neste [*link*](/@correa-sergio/mudando-de-vida-com-ctf-capture-the-flag-c8a099d8ef81) para conferir.

Com a finalidade de explicar de forma simples, imagine o seguinte: dentro de um ambiente, existem diversos níveis de usuários. Alguns têm permissões básicas, como acessar arquivos, enquanto outros possuem controle total, podendo realizar configurações críticas. Em resumo, os privilégios no sistema delimitam o que cada usuário ou processo pode fazer.

Agora, pense no comportamento de um *Shih Tzu*. Apesar de pequenos, são incrivelmente determinados. Por exemplo, eles podem usar aquele olhar irresistível para ganhar acesso ao sofá ou até mesmo subir em uma cadeira para alcançar seu objetivo.

De forma semelhante, no escalonamento de privilégios, um invasor busca maneiras criativas de “subir de nível” no sistema, explorando métodos para alcançar o equivalente ao “sofá”: privilégios administrativos.

Com isso, entendemos que o *Shih Tzu* pode burlar regras em casa, assim como invasores podem explorar vulnerabilidades em um sistema. Por isso, é essencial reforçar permissões e configurações para impedir que curiosos ou mal-intencionados escalem seus privilégios. Afinal, tanto um *Shih Tzu* curioso quanto um invasor determinado têm algo em comum: são mestres em encontrar brechas!

Neste contexto, podemos diferenciar dois tipos de escalonamento de privilégios:

- **Horizontal:** Ocorre quando um usuário ou processo obtém acesso não autorizado a outro usuário ou processo com permissões semelhantes.
- **Vertical:** Ocorre quando um usuário ou processo eleva suas permissões para um nível superior. Por exemplo, um atacante com acesso a uma conta básica explora uma vulnerabilidade para obter privilégios administrativos.

Neste ponto, a análise e a coleta de informações sobre o ambiente tornam-se fundamentais. Por exemplo, considere os seguintes dados:

- Informações do sistema;
- Serviços;
- Processos;
- Agendamento de Tarefas;
- Software instalado;
- Drives;
- Comandos com o *SUDO* e *SUID*;
- Sessões do Shell (*Tmux* ou *Screen*);
- etc.

Note que informações importantes, como senhas e/ou chaves de *API*, podem estar presentes em variáveis de ambiente, dependendo de como o sistema foi configurado. Por isso, dedicar tempo a uma análise detalhada pode ser extremamente valioso.

`(env || set) 2>/dev/null`
Neste momento, é importante destacar um ponto de observação: o conjunto de dados para análise pode ser bastante extenso. Para auxiliar nesse processo, podemos utilizar, por exemplo, a ferramenta [**PEASS**](https://github.com/carlospolop/privilege-escalation-awesome-scripts-suite) (*Privilege Escalation Awesome Scripts SUITE*).

De forma simplificada, esta ferramenta é uma suíte que realiza análises locais do ambiente e identifica possíveis aspectos exploráveis durante o processo de escalonamento de privilégios. Utilizando cores para facilitar a visualização, torna mais simples a identificação de potenciais pontos de exploração.

A seguir, estão listados alguns exemplos segmentados por cores:

- **Vermelho / Amarelo:** Indicam configurações que têm 99% de probabilidade de levar ao escalonamento de privilégios (*Privilege Escalation — PE*).
- **Verde:** Destacam binários comuns *SUID/SGID*, nomes comuns de usuários que executam processos, entre outros.
- **Azul:** Representam usuários sem *shell* e dispositivos montados.
- **Ciano:** Identificam usuários com *shell*.
- **Magenta:** Refere-se ao usuário atual.

A ferramenta é apresentada da seguinte maneira:

- **LinPEAS:** *Linux Privilege Escalation Awesome Script*.
- **WinPEAS:** *Windows Privilege Escalation Awesome Scripts*.

Uma dica útil é que, para realizar análises em sistemas operacionais da *Apple* (*MacPEAS*), você pode simplesmente fazer o download do *LinPEAS*.

Abaixo, listei alguns exemplos de análises realizadas por meio do *PEASS*:

1. Sistema Operacional:

- Análise do sistema operacional e versão do *kernel*;
- Versão do sudo;
- Estatísticas do sistema;
- Impressoras;
- Caminho de binários;
- Data.

2\. Dispositivos:

- Sistemas de arquivos;
- Dispositivos sd\* / dev.

3\. Softwares Disponíveis:

- Compiladores instalados;
- Softwares instalados.

4\. Informações de Rede:

- Hostname, hosts e DNS;
- Conteúdo do /etc/inetd.conf;
- Regras do *Iptables*;
- Portas ativas;
- Configurações de rede.

5\. Informações de Usuários:

- Chaves PGP;
- Lista de super-usuários;
- Informações de login;
- Políticas de senhas.

6\. Informações Genéricas:

- Arquivos com *ACLs*;
- Scripts .sh;
- Arquivos com *SUID* e *SGID*;
- Lista de arquivos graváveis para o usuário atual;
- Senha em arquivos de configuração PHP;
- Hashes genéricos (*MD5, SHA1, SHA256, SHA512*).

Conforme descrito acima, é possível, por meio da utilização do *PEASS*, identificar caminhos relacionados a *softwares* com alta probabilidade de permitir o escalonamento de privilégios em diferentes sistemas operacionais.

Uma das partes mais interessantes desta suíte é que não há necessidade de implementar dependências no ambiente alvo. Basta, por exemplo, executar o *script* utilizando a sintaxe padrão do *Linux* (no *Windows*, as extensões são *.bat* ou *.exe*).

Por padrão, a ferramenta não armazena qualquer arquivo em disco nem realiza *login* com o usuário através do comando “su”. A análise completa do sistema geralmente leva cerca de 4 minutos. Para obter mais informações sobre as opções disponíveis, basta utilizar o parâmetro -h.

Para fins de curiosidade e como um exemplo prático do que foi mencionado, é possível verificar quais comandos o usuário pode executar utilizando o "*sudo"*.

`sudo -l`
A saída do comando executado será exibida na tela, seguindo um padrão semelhante ao descrito abaixo:

```
User sergio may run the following commands on ctf003:
(root) NOPASSWD: /usr/bin/less
```
Com essa nova informação, torna-se possível realizar a análise de um arquivo de forma simples e direta.

`sudo less article_file.txt`
Após essa ação, será necessário invocar o *bash* (*!/bin/bash*) e, em seguida, utilizar o novo acesso privilegiado, conforme ilustrado na imagem abaixo.

Vale destacar que, por questões éticas, é fundamental não utilizar seu conhecimento em ambientes para os quais não possui autorização.

Conclusão:

Com este estudo, revisamos conceitos importantes relacionados a uma das etapas mais críticas: o escalonamento de privilégios. Compreender as técnicas e estratégias associadas a essa prática (e, como ponto pessoal, essa é uma das minhas partes favoritas em desafios de *Capture the Flag*) não apenas amplia nosso conhecimento técnico, mas também fortalece nossa capacidade de proteger sistemas e mitigar ameaças de forma eficiente.

O *PEASS*, comentado de forma mais detalhada neste estudo, demonstra ser um recurso valioso para análises contínuas, auxiliando na identificação de configurações mal implementadas ou permissões excessivas.

No entanto, é importante lembrar que a prevenção eficaz não se baseia apenas em ferramentas, mas também em uma postura de segurança consistente, que envolve educação, monitoramento proativo e atualizações regulares.

Assim como um *Shih Tzu* determinado encontra maneiras criativas de superar obstáculos, o escalonamento de privilégios exige uma abordagem engenhosa e estratégica.

Texto escrito em homenagem ao pequeno, porém insistente *Shih Tzu* chamado Bob. Bons estudos e até, quem sabe, nosso próximo *post*!
