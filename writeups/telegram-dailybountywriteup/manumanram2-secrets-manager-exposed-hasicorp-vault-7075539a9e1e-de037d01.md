# Secrets Manager exposed (HasiCorp Vault)

- **Source URL:** https://medium.com/@manumanram2/secrets-manager-exposed-hasicorp-vault-7075539a9e1e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501125725/https://medium.com/@manumanram2/secrets-manager-exposed-hasicorp-vault-7075539a9e1e
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7445 (id 7445)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Secrets Manager exposed (HasiCorp Vault)

Hi guys, my name is Manuel and this is my first article in medium. Today i’m going to tell how i discovered a HasiCorp Vault administrative interface exposed. I hope you like it.

¿What is HasiCorp Vault?

HashiCorp Vault is a secrets management and access control tool for sensitive data. It was developed by HashiCorp and is used to store, manage, and access secrets such as passwords, API keys, certificates, and other critical data.

The discover:

It all started when I was testing my own tool named “Whatech”. I’ts a tool that use whatweb to filter and classify the subdomains by technologies, to subsequently do custom fuzzing or some recon. I was testing it with a subdomain list from one of my targets, when a subdomain caught my attention.

I entered the subdomain and I found this:

I didn’t know what it was, I started to investigate and I discovered that is an administrative interface to manage secrets, as I had mentioned before.

The subdomain leaked internal server addresses and gave you the ability to generate an operation token. If you could get an operation token you would be able to manipulate the server and leak secrets, but unfortunately I needed the root key and i couldn’t generate the token.

The report was marked like informative, but the fact that an administrative interface was exposed to internet is an attack vector.

For example, HasiCorp Vault has a CVE registered from the last year (CVE-2023–6337) vulnerable to Denial of Service in 1.12.0 version.

If another CVE appears in the future, the cybercriminal will have fun with the company…

Anyway, I hope you like it my first article, see you soon!
