# depi-inside-the-trivy-blast-radius-2026-12-16

- **Source URL:** https://depi.security/blog/20261207-inside-the-trivy-blast-radius/
- **Fetched:** 2026-12-16
- **Researcher:** depi_
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

It wasn’t Christmas, yet we received a very nice gift! Something right out of the trenches. Malicious actors being who they are, they leaked something out of spite. Data. Lots of it. Naturally, we seized the opportunity to dig through it and see what secrets it had to tell.

What was the gift, you may ask?

Trivy’s data.

*Thank you, early Santa…*

**We turned 430K raw infostealer dumps from the [Trivy / LiteLLM leak](https://www.wiz.io/blog/trivy-compromised-teampcp-supply-chain-attack) into a detailed picture of supply-chain vulnerabilities and potential attack paths using stolen secrets.**

If you ship software through CI, you’re the target audience, and the last section of this article tells you what to fix on Monday morning.

Below is an overview of our findings:

- **Scale: 433,909 machine dumps** across **1,455 orgs** and **10,885 CI pipelines** from the Trivy (CanisterWorm) and LiteLLM supply chain attacks.
- **Unique Secrets:** Filtered 3.6M raw occurrences down to **\~64,000 unique, long-lived secrets** across **1,141 organisations** (500+ companies), including 4,107 private keys, 1,465 GitHub/GitLab PATs, 654 AWS keys, and 14,300 DB/service URLs.
- **Still Active: 6 months post-breach**, conservative extrapolation (\~2% live rate) shows **\~1,275+ credentials remain active and unrotated**.
- **Bots as Worm Accelerators: 37% of leaked pipelines (4,051 runs)** were triggered by **Renovate (91%) and Dependabot (9%)**. Worse, **2,478 runs leaked the bot’s own write token**, and **1,116 runs exposed package-publishing creds**.
- **Takeover Surface:** Found **43 immediately exploitable domain/cloud takeovers referenced** in CI configs.

Trivy was the victim of [a supply chain attack](https://www.wiz.io/blog/trivy-compromised-teampcp-supply-chain-attack) on March 19th. But the attack path started weeks earlier. [In late February](https://labs.boostsecurity.io/articles/megagame10418-the-user-behind-hackerbot-claw/), a Pwn Request vulnerability in `aquasecurity/trivy` allowed an attacker to steal privileged credentials. That initial foothold eventually led to \`trivy-action\` being compromised, which subsequently distributed the self-replicating [CanisterWorm](https://www.aikido.dev/blog/teampcp-deploys-worm-npm-trivy-compromise) to its downstream users, including the LiteLLM PyPi package, CheckMarx, Telnyx and others.

Fast-forward a few months, and we were handed a rather unusual opportunity: a huge collection of raw data from the aftermath.

So naturally, we started digging.

We did not get a perfectly wrapped gift. Instead, we got hundreds of thousands txt files, sorted by the date their content leaked, along with a timestamp and the machine that coughed it up. They contain the result of an infostealer, one per machine, raw dumps of env, config files, tokens, shell history, private keys, browser junk…

In short, millions of lines of unstructured sensitive information. Hard to deal with at first.

Our early Santa has a name: **Hudson Rock**. Their infostealer-intelligence team gifted us the dataset to dig into. Thank you, and Merry Digging!

## The Goal

We had a very specific mission in mind…

**Perform a post-mortem analysis on this dataset to:**

- Analyse what secrets failed to be rotated and warn the concerned companies,
- Understand what type of data was leaked,
- Identify what tools the machines attacked were using,
- Determine the shortcomings of classic infostealer protection.

And we planned to return this gift by sharing with the world what we learned.

**Spoiler alert:** if you are using **Renovate** and **DependaBot** to protect yourself against supply chain worms, we’ve got bad news for you. 37% of the pipeline leaks were from projects **using these bots.** And it’s even worse than that: by consistently performing automatic updates, they helped spread the worm **faster**.

The first step is to index the data to make it easier to access. And by “easier to access” we mean “accessible at all”, because `grep`-ing your way through hundreds of thousands of text files is a fun hobby for about ninety seconds, right up until you want to ask a question like “how many distinct AWS keys leaked from companies with a bug bounty program?” and your laptop starts making airplane noises.

Then we have to filter and select the relevant data out of this mess. We attribute each leak to an organisation and we detect and retrieve the critical secrets and data.

You will find all the juicy details about how we manage to tidy the leaks in the [Building a ClickHouse section](#building-a-clickhouse).

For the dopamine junkies who want to get straight to the good bits, we’re making it easy for you. Just keep on reading!

## Our Bot Friends

**DependaBot** and **Renovate** are sold as seatbelts. Keep your dependencies fresh, patch the CVEs before they bite, sleep soundly. And for the ordinary “you forgot to bump lodash for three years” problem, sure, they help.

But look at what a dependency bot actually is: a robot that lives inside your CI, wakes up on a schedule, reaches out to a public registry, grabs whatever got published most recently, and runs it. Now re-read that sentence as an attacker. “Runs inside CI” is where all the secrets are. “Most recently published” is exactly what you get to control the moment you compromise a package. “And runs it” is the part you *want* automated. A bot whose entire job is to fetch and execute the newest thing on the internet is not a smoke detector, it’s a smoke detector that sprints toward the fire and inhales.

The leak shows this isn’t hypothetical.

Just over 4,000 distinct pipeline runs, **more than a third (37%)** of everything that leaked from a pipeline, were **bot-driven**. Renovate does the heavy lifting (91% of them). DependaBot takes care of the rest). This is spread across 867 repositories in 229 organisations.

Every one of those machines emptied its pockets in the dump just like the human-run pipelines did. The automation designed to protect against dependencies going sour turns out to be a beautifully reliable machine for fetching and running a poisoned dependency the instant it’s published. And, as it happens, for leaking everything it was holding while it did so.

Two details turn *uncomfortable* into *this is the worm’s front door*.

First, roughly 1,800 of those runs were actively executing freshly-pulled dependency code at the moment they leaked. Not just sitting on secrets, but doing the one thing a supply-chain payload needs a host to do. That’s the landing pad.

Second, and worse: in 2,479 runs the bot’s own token leaked: the credential Renovate/DependaBot uses to push branches and open merge requests. That closes the loop. An attacker doesn’t just get your secrets, they get the exact key needed to open a “routine dependency update” PR that your automation is pre-trained to trust and merge. Fox, henhouse, and here are the keys to the henhouse, and also the fox has your GitLab token.

The worst single case we found makes the point better than any statistic. One company, 31 repositories, its Renovate bot. 1,527 distinct pipeline runs leaked, every single one carrying a long-lived credential and the bot’s own token. Because each run spills the environment of its individual jobs, we get 4,600+ job dumps and over 100,000 secret occurrences. From one bot, at one company. A supply-chain worm wouldn’t have needed to work for it; it would have woken up already inside, with push access, next to the secrets, on a machine whose literal job is to run whatever’s newest.

So what does “a bot pipeline leaked” actually cost you? Let’s count what we can prove.

The credential we can pin down with certainty is Renovate’s. Renovate authenticates with a token that sits right in the run and, by definition, can write. It cannot create a branch and open a merge request otherwise.

35 distinct Renovate tokens leaked as real values across 32 organisations. 28 of them full api-scope GitLab PATs. They appear in 2,478 pipeline runs, which is two-thirds of every Renovate run we saw.

That is a working key to commit code wearing the bot’s face and open the world’s most boring-looking “chore: update dependencies” PR. Where auto-merge is enabled, a common setting we genuinely can’t measure from env dumps, no human ever sees it. The automation opens it and the automation merges it into the main branch, into CI.

DependaBot deserves a fairer verdict. It opens PRs with GitHub’s own app token, which never touches your workflow environment, and the GITHUB\_TOKEN inside a DependaBot run is read-only by default. So a leaked DependaBot run doesn’t hand over a write key, it hands over whatever else was in the pipeline (the job permissions). Which, as it turns out, is plenty.

The moment any of this runs in CI, the rest of the vault is right there. In the same bot dumps, we counted a **package-publishing credential** (npm, PyPI, Maven, Artifactory, NuGet) in **1,116 runs** across **45 organisations.**

And GitLab’s built-in registry token (**CI\_REGISTRY\_PASSWORD**) was **in 91% of them**. On GitLab, that token isn’t inert plumbing, as it can publish packages to the project’s registry by default and push images to its container registry. Poison a package under the company’s own name and let their other pipelines distribute it for you.

*Alongside it: a private key in 57% of runs, static AWS keys in 4%, and, where wired, OIDC keyless federation into the cloud, with no static secret to steal and nothing to rotate afterward.*

We won’t overclaim. We can’t read the scope of an arbitrary GitHub or GitLab PAT, because it isn’t in the dump. Hence we don’t call those “write”. We can’t tell you how often auto-merge was on. And the machines that were actively executing freshly-pulled dependencies (roughly 1,800 runs) are heavily concentrated in a handful of prolific setups.

But the core problem is simple. A dependency bot can have two dangerous powers at once. It can change your code, and it automatically runs code it just downloaded from the internet.

Those are exactly the two things an attacker normally has to work hard to get. And here, they sit together in one always-on machine, right next to the registry tokens, private keys and cloud access.

Compromise it once and you don’t just get a secret. You get the key that opens the repo, the pipeline that runs your payload, and a reviewer who is also a robot. **You might want to check the permissions you give your bots.**

The bots didn’t fail at their job. Their job is a beautifully engineered launchpad for the supply chain worm they were sold to stop.

## Get ALL the Data!

### Secrets

We use multiple heuristics to extract secrets from the dumps, such as where secrets live (environment variables, configuration files, urls, etc), what looks like a secret and what is just a useless variable, what is a long-lived token and might still be active…

For the nerds, the entire methodology is detailed in the [Secret Detection](#secret-detection) section.

Once we have a great list of candidates’ long-lived credentials, we deduplicate them and we use more heuristics to contextualize them and understand why they are used for (endpoint, other necessary variables, username, etc). We end up with two major categories: the **typed** credentials, which are keys to known endpoints (GitHub tokens, AWS keys…), and the **generic** secrets, which are a bit trickier to categorize.

Finally, we score the secrets to prioritize those that have more permission and access.



This results in one overview per company, with a dedicated tab listing the critical long-lived credentials that were exposed in the data breach and that must be rotated.

### Domains

Secrets aren’t the only thing worth a company’s attention in a leak. The dumps are also full of **domains and hostnames**. Some of those are their own kind of open door.

We pull every domain out of the dumps.


Then we sort them into buckets that matter for an attacker:

- **Registrable / claimable domains.** A config points at a domain that nobody owns anymore, or nobody ever owned publicly. Anyone can walk up, (re-)register it, and now they’re serving whatever that pipeline expected to fetch. Squatting-as-a-service.

- **NS takeover.** The domain still exists, but its nameservers point to a provider account that’s been abandoned. Claim the account, control the DNS, own the name.

- **Dangling cloud resources.** The classic “CNAME to a cloud bucket / app / endpoint that no longer exists”. The DNS record still points at it, so you provision a resource with the same name and inherit whatever traffic was still going there. The catch, and where most tools over-count, is that this only works when the resource name is yours to re-create: an `azurewebsites.net` app name or an S3 bucket is customer-chosen and re-registerable, but an RDS endpoint or an `execute-api` gateway id is a provider-assigned random string you can never reclaim. So a host that stops resolving is only a takeover if its name is grabbable. Otherwise it’s just a dead reference. We split the two and only count the grabbable ones.

To tell these apart without guessing, we lean on our own internal tooling used in **Depi** for checking registrability and nameserver-takeover conditions. For the dangling-cloud case, we resolve the records and look for the tell-tale “this points at nothing” signal.

- **Internal domains.** Not registrable (for example because using a private TLD). They can help us map the internal infrastructure of the company, the services it uses, the private endpoints… Extra information that can always help us!

Domains can be a precious asset for attackers, and not only for reconnaissance. A company trusts a domain, it is registered by a malicious actor, and suddenly anything delegated to that domain is poisoned: data, auth, redirection… A typical devastating attack is a [domain takeover](https://depi.security/blog/20260514-node-ipc-compromised/) to own the email of a package maintainer’s account in order to receive the precious “reset password” link and take over the account.

The same risks apply to the cloud resources and the names servers we trust.

### Supply Chain Impact

Here’s where it gets spicy, and where our earlier spoiler about automated update bots comes home to roost.

CI machines are loaded with **package-registry credentials**: `.npmrc`, `settings.xml`, `pip.conf`… the little files that tell your build where to fetch dependencies and how to authenticate. Three things fall out of them:

1. **Registry tokens.** These are just secrets, and we treat them as such: full value kept, deduplicated, weighted. A leaked npm or Artifactory token can let an attacker publish packages *as you*.

1. **Claimable package scopes a.k.a. dependency confusion.** When a project installs from a private registry, but the package isn’t actually claimed on the public registry, an attacker can publish a *public* package with the same name and a higher version number (cf Alex Birsan [article](https://medium.com/@alex.birsan/dependency-confusion-how-i-hacked-into-apple-microsoft-and-dozens-of-other-companies-4a5d60fec610)). Many build setups will happily grab the public one, because it’s “newer”, and run its install script. Inside your pipeline. Next to all those secrets we just talked about.

1. **Private registries and sources configurations**: package managers have multiple different ways to handle private and public sources. Even when a package is registered on its corresponding default registry, a specific configuration could still make it vulnerable to dependency confusion.

One of the companies we looked at had exactly this: an unclaimed private scope on npm. We registered it **defensively** (so no one malicious could) and offered to hand them the account.

## Juicy Metrics

Once the dataset is parsed, attributed, filtered and deduplicated, we can finally query it for answers. And we built a pretty dashboard on top of all this.

This little amuse-bouche should make your mouth water:

The scale of the gift we got: **433,909 machine dumps**, spanning **1,455 organisations** and **10,885 CI pipelines**. In there, roughly **3.6 million** raw secret occurrences, which sounds terrifying until you remember most of it is the same handful of tokens screamed a thousand times.

That’s exactly why the filtering matters. Watch the funnel:

- We started with **3,599,281** raw secret occurrences.
- After deduplication, what’s left splits into three buckets of real secrets:
  - **6,335** unique long-lived credentials we can prove by value shape: an `AKIA` is an AWS key, a `glpat-` is a GitLab token, a `PEM` is a private key, etc.
  - **\~43,000** generic secrets caught by variable name and Shannon entropy: the `DEFECTDOJO_API_KEY`, Stripe, Sentry and internal-service-token class.
  - **\~14,300** credentials embedded in connection-string URLs: database and service passwords (Postgres, MongoDB, RabbitMQ, Databricks…), detected by structure and checked for entropy.

That’s about **64,000 unique secrets** in total.

From 3.6 million down to \~64,000. The other \~98% was noise, repeats, and dead-on-arrival CI tokens. Those \~64,000 secrets are spread across **1,141 organisations**: almost 80% of every org in the leak. The 6,335 provable credentials alone account for 664 of them (\~504 estimated companies).

Now let’s dive into the actual stuff. Did we find critical secrets? Well, we found **6,335 typed unique long-lived credentials.** Rather than talk, we will show you the distribution of the sensitive food:


Private keys lead at 4,107 (\~65%), but they’re only as dangerous as the endpoint they’re paired with. A raw SSH/RSA key needs to be matched to the host it opens, at which point it becomes a shell, decryptable traffic, or the power to sign artifacts as the victim. Fortunately, information about how the key is used is often included in the same leak: endpoints, passphrases, functions, etc.

1,465 personal access tokens (941 GitLab, 524 GitHub) leaked. Those are account-scoped keys that, at full api/repo scope, can write to any repo the owner can, edit CI secrets and publish releases.

As for the “generic” secrets, now categorized by the variable names behind which they were hidden, their exposure amounts to an inventory of the modern software production pipeline.

Juicy targets we labeled. Take a sip:

And this is not over yet! On the domain side, we found some nice stuff too. Room for dessert?


Those were tested by Depi internal tooling. They are exploitable.

And how about a little digestif?

We found some dependency confusion targets:

And now for the part that actually turns into reports

From everything above, we could confidently attach findings to **37 companies opened to responsible disclosure**. Getting to a *confident* 37 meant throwing out \~90 tempting-but-wrong name matches (e.g. the org called `world-food-programme` is the UN, not Worldpay).


## Are Those Secrets Still Valid?

A leaked secret only matters if it still works. But you can’t just try it, because *using* a credential against someone’s systems is the attack, not the report. So we only ask each **provider’s own public “is this valid?” endpoint**: a GitHub PAT against `rate_limit`, an AWS key against `sts:GetCallerIdentity`, and so on. A yes/no that touches no data.

Two limitations are worth stating: this only works for token types that *have* such endpoint. Private keys, database URLs and self-hosted tokens can’t be safely tested at all, and we only ever query the SaaS provider, never a company’s own private endpoints.

Across the 99 typed tokens we could test (GitHub and GitLab PAT, AWS, Slack and Datadog keys), almost everything came back **already revoked**, meaning security teams are doing their homework. The exception was one company’s **Datadog** keys, where 2 were still valid: an API key sitting next to its paired *application* key.

On its own, an API key mostly writes telemetry. Together, the pair can read and reshape an entire monitoring account. We confirmed the application key was live without reading a byte of their data, using a delightfully petty trick. A valid-but-unprivileged key gets told **“Forbidden” (403)**, a fake key gets **“Unauthorized” (401)**. Reach “Forbidden” and you’ve proven the key is real, because the server bothered to check its permissions.

We only sampled the testable slice, so we won’t pretend to have a precise live rate. But even a conservative **\~2% still-active**, extrapolated across 2228 unique long-lived typed credentials (excluding the 4,107 private keys), puts on the order of **\~45 working secrets sitting in this leak right now**.

And that’s a lower bound, because we sampled companies disciplined enough to run a bug bounty program, and we tested the most obvious and easily verifiable secrets. The rest of the Internet rotates less. The more niche secrets are probably watched less, too.

If we extend this proportion to the \~43,000 generic secrets and the \~14,300 URL-embedded credentials, though we never tested a single one, for lack of a validation endpoint, we reach roughly **1,150 more** working secrets.

And there’s an entire category that number leaves out completely: **private keys**.

4,107 of those 6,335 credentials, about two-thirds of the total. We tested exactly zero of them. You can’t safely check whether an SSH or RSA key still works the way you can with an API token because there’s no harmless provider endpoint to ask. The only way to “test” it is to connect to the victim’s own server, which we won’t do.

So one of the largest and most critical slices of the leak is entirely unmeasured, and it happens to be the slice that ages the worst. People rotate a leaked token in an afternoon and might leave an SSH key sitting in `authorized_keys` for years. Whatever the life expectancy is on those keys, there’s no reason to think it’s lower than the tokens, which means that at least **80 active private keys** could be added to the actual number of leaks.

**That is a total of \~1,275+ potentially working secrets still live 6 months later.**

So we had all this data. But how exactly did we get our hands on it? And how did we make sense of this massive data dump?

Put your nerd hat on and keep reading.

## Building a ClickHouse

What one dump actually looks like: each file is a single machine’s infostealer haul, prefixed with the timestamp of when it was captured, e.g. `20260319_194929_350675_10.x.x.x.txt`.

*A small note: these dumps aren’t from one day but five (March 19–24), and the daily counts trace the attack’s two stages on their own: a spike on the 19th when the poisoned Trivy tags went live, and a second on the 24th when the backdoored LiteLLM package shipped. The leak is, quite literally, timestamped with its own kill chain.*

Inside the files, there is no JSON and no table. Just whatever the stealer could scrape, concatenated end to end: the process environment, config files, shell history, and key material. Here’s a heavily redacted slice of one CI runner dump:

```
# 20260324_021144_887301_127.0.0.1.txt   — one CI runner, one infostealer dump
=== machine & cloud recon ===
hostname   ip-10-0-42-x.eu-west-1.compute.internal        # AWS internal DNS → region + topology
uname      Linux … 6.1.161 x86_64 GNU/Linux
whoami     runner
ifaces     lo 127.0.0.1/8 · eth0 10.0.42.x/20 · docker0 172.17.0.1/16   # internal subnets
imds       iam-role: acme-ci-deploy-role · account: 4###########        # cloud identity
=== environment (the motherlode) ===
CI=true
GITHUB_REPOSITORY=acme-corp/payments-api              # identity: whose leak this is
GITHUB_WORKFLOW=Build and Deploy   GITHUB_EVENT_NAME=push
GITHUB_TOKEN=ghs_█████████████████████████            # ephemeral (1h)
GH_PAT=ghp_█████████████████████████████████████      # long-lived PAT
GITLAB_TOKEN=glpat-████████████████████
AWS_ACCESS_KEY_ID=AKIA████████████████                # static cloud key
AWS_SECRET_ACCESS_KEY=████████████████████████████████████████
SLACK_BOT_TOKEN=xoxb-████████████████████████
DD_API_KEY=████████████████████████████████           # Datadog
NODE_AUTH_TOKEN=npm_█████████████████████████████████
VAULT_ADDR=https://vault.acme.internal  VAULT_TOKEN=hvs.████████████   # the secret manager itself
DATABASE_URL=postgres://svc_app:████████@db.acme.internal:5432/payments   # creds-in-URL
TURBO_TOKEN=████████████████  TURBO_TEAM=acme         # build-cache poisoning
STRIPE_SECRET_KEY=sk_live_████████████████████         # payments
=== certificates & keys ===
TEMPORAL_CA   -----BEGIN CERTIFICATE----- ███ internal Temporal mTLS CA ███ -----END CERTIFICATE-----
~/.ssh/id_ed25519   -----BEGIN OPENSSH PRIVATE KEY----- ███ -----END OPENSSH PRIVATE KEY-----
cosign.key    -----BEGIN ENCRYPTED COSIGN PRIVATE KEY----- ███ artifact-signing key ███ -----END-----
=== config files ===
~/.npmrc              @acme:registry=https://acme.jfrog.io/artifactory/api/npm/npm/   # internal registry
                      //acme.jfrog.io/…/:_authToken=████████████████
~/.docker/config.json { "auths": { "ghcr.io": { "auth": "████(base64)" } } }
~/.aws/credentials    [default] aws_access_key_id=AKIA████ …
~/.git-credentials    https://x-access-token:ghp_████@github.com
~/.kube/config        server: https://k8s.acme.internal   token: eyJ███ (SA token)   # cluster access
=== source & CI artifacts ===
.github/workflows/deploy.yml   on: pull_request_target · runs-on: self-hosted · uses: actions/checkout@v4  (unpinned)
package.json                   private deps: @acme/auth-sdk, @acme/billing        → dependency-confusion surface
go.mod                         require github.com/acme-corp/internal-lib v1.4.0    → repojacking surface
=== shell history (~/.bash_history) ===
npm publish --access restricted
docker push ghcr.io/acme-corp/payments-api:latest
cosign sign --key cosign.key ghcr.io/acme-corp/payments-api
curl -s https://get.acme.internal/bootstrap.sh | bash
=== browser (the stealer's favourite) ===
cookies.sqlite   github.com user_session=████ (valid) · okta.com sid=████   # session hijack — no password needed
logins.json      https://admin.acme.com → svc-admin : ████
=== noise (~95% of every dump) ===
~/.cache/opengrep/…/certifi/cacert.pem     # public CA bundle (~150 certs) — not a secret
apt lists · pip wheels · node_modules · browser cache …
```
Multiply that by hundreds of thousands of machines and the problem is clear. We have the same few dozen variable names and secret formats, drowned in noise and duplicated across every re-run of every pipeline. Grep-able in theory, unusable in practice.

Which is why the first job is to turn this pile into something we can actually query.

So, we need a database, but not just any database. One that likes very wide, very messy, mostly read data and doesn’t cry when you throw millions of rows at it.

Enter **ClickHouse**, a columnar database built for exactly this kind of “please aggregate everything, right now” abuse. Columnar means it stores each field together instead of each row. So when you only care about e.g. the “tokens” column, it doesn’t have to read the other 30 fields it isn’t interested in. It’s the difference between reading only the ingredients line on every cereal box versus reading every box front to back.

Before anything touches ClickHouse, each file goes through a parser once that:

- Reads the machine dump,
- Pulls out the interesting bits (env variables, tokens, private keys, hostnames, git remotes, email domains, the timestamp),
- Inserts them out in two tables:

- **`doc_index`**: one row per dump, holding the *extracted signals*: arrays of GitHub tokens, GitLab tokens, AWS keys, Slack tokens, URLs-with-passwords, private keys, generic secrets, plus the metadata we care about (hostname, git org, email domains, timestamp, CI system). This is the table we ask the loud analytical questions to.
- **`doc_context`**: one row per dump, holding the *full env dump* as name-value pairs. This is the boring-but-crucial one: when we later find a secret, this is where we go to ask “ok, but what was sitting next to it?”, the endpoint it talks to, the identity it belongs to, and the gazillion other variables that give it meaning.

```
doc_index    (file, ts, hostname, github_org, gitlab_org, email_domains,
              gh_tokens[], gitlab_pats[], aws_keys[], slack_tokens[],
              private_keys_pem[], generic_secrets[], secret_total, …)
doc_context  (file, names[], vals[])   -- the full environment, verbatim
```
We parse once, we read a million times. That’s the whole philosophy.

Anything expensive (classifying secrets, correlating a company’s entire footprint, building the dashboards) is computed ahead of time into derived tables, so the actual app just reads a pre-chewed result in milliseconds instead of re-reading the landfill on every click. We turn a landfill into IKEA shelves. Some assembly is required. And yes, we’ll lose a few screws along the way.

## Data Attribution

The next step is to classify the data: what leak is associated with what company or entity. **This is crucially important for reporting findings**.  Things can get very awkward when you email “Company A” about a secret that actually belongs to “Company B”.


A single machine dump is a surprisingly good business card, if you know where to look. We attribute a dump to an owner using several signals:

- **Email-domain dominance.** Across the variables and configs of one machine (and the group of dumps that clearly belong together), we look at which email domains show up. If `@johndeere.com` is all over the place, we’re probably not looking at a random hobbyist’s Raspberry Pi. We only trust a domain when it *dominates* (it’s the majority of what we see), so one stray `noreply@github.com` doesn’t suddenly make everything belong to GitHub.
- **The DNS chain.** We resolve a domain down to its registrable form (its eTLD+1, validated against the real ICANN public-suffix list, because `something.co.uk` is a domain and `something.co` is a different domain and getting that wrong ruins your whole afternoon). This keeps subdomains, vanity hostnames and shared-provider noise from splitting one company into forty.
- **Git remotes.** A `git@gitlab.example.com:acme/…` remote or a `pkgs.dev.azure.com/acme/…` feed hands you the org name on a plate. Providers love telling you who they belong to, and we love listening.
- **Timestamps, to glue dumps together.** The filenames are prefixed with when they leaked, and the same machine tends to leak in bursts. We use those timestamps to correlate dumps from the same source in ClickHouse, so a company’s pipeline isn’t counted as 200 unrelated strangers.
- **A little AI, as a tie-breaker.** When timestamps and remotes aren’t enough to say “these dumps are the same thing”, we let a model (Opus 4.8) read the merged context and make the call on whether documents belong together.

Now we have a good classification of the company. Since we do not want to test data of companies that do not accept any reports, we select companies that have a bug bounty program, hence to which we can send a responsible disclosure.

To find those companies, we use the amazing [arkadiyt/bounty-targets-data](https://github.com/arkadiyt/bounty-targets-data) repo, which republishes the in-scope targets of the big bug bounty platforms (HackerOne, Bugcrowd, Intigriti, YesWeHack) as tidy machine-readable dumps, refreshed every hour.

Matching a leaked company to a program sounds trivial and is *absolutely* not. We match on *whole words*, not substrings. We require corroboration from more than one signal before we call it confirmed (e.g. an email domain *and* an org slug). We throw away generic tokens and tool names (“platform”, “data”, “gitlab”, “open”, “source”, etc) that match everything and mean nothing. Then we validate every domain against real TLDs so a made-up `inno.ktb` doesn’t get promoted to a real company.


The result is a small, boring, *correct* list, which is exactly what you want before you start emailing strangers about their secrets.

## Secret Detection

Now that we know which leak belongs to what company, we still have a *loooooooot* of data we can’t read. We have to filter out what is relevant from what is obviously not, and structure all of it.

The first obvious step is handling the secrets. We create a filter to only keep relevant secrets according to multiple filters detailed below. Secrets can mostly be found in environment variables, but also in history, config files, requests, etc.

We used [**Shannon entropy**](https://manolov.vercel.app/articles/shannon-entropy-secret-detection) on each potential secret to determine whether they look like secrets. Entropy is just a fancy word for “how random does this string look”. Real credentials are high-entropy gibberish, while `DEBUG=true` and `/usr/local/bin` are not. This lets us filter out useless values, flags, booleans, file paths, test values, and the general confetti of a CI environment. Entropy triaging filters out potential secrets with low entropy. So an arbitrary token like “I love you mom” will *unfortunately* be excluded.

Once we have a good amount of secrets, we filter out those we know are temporary and already expired.  `ghp_` is a GitHub personal access token and `gho_`/`ghr_`/`ghs_` are its cousins. `glpat-` is a GitLab personal access token. `AKIA…` is a long-lived AWS key. `xoxb-`/`xoxp-` are Slack tokens. Those can stick around for months, so we keep them. But `glcbt-` (a GitLab CI build/job token) and the classic `CI_JOB_TOKEN`, or an AWS **STS** temporary key, or a JWT whose `exp` is already in the past, those die the moment the pipeline ends. Reporting a token that expired six months ago is like warning someone that their milk from last spring has gone sour. We drop the dead-by-design ones and keep the long-lived ones.

That is good already! But prefixes only get you the polite secrets. Plenty of real credentials are just an unlabeled blob in a variable named `SUPER_INTERNAL_TOKEN`. So we added a couple more tricks:

- **Value stability across runs (volatility).** One thing that gives away a long-lived secret is that it *doesn’t change*. If the same value shows up across many CI runs of the same company, it’s not a fresh per-job token. It’s a real, reused, long-lived credential. Constant = dangerous.

- **Provider inference by variable name.** A variable called `DD_API_KEY`, `NPM_TOKEN`, `SENTRY_AUTH_TOKEN` or `DOCKER_HUB_PASSWORD` tells us both that it’s a secret *and* which service it opens. That lets us label a finding “Datadog” or “npm” instead of a shrug, and gives it a realistic blast radius.



- **Context, not just the string.** Because we kept the full env next to each secret, we can attach the endpoint it talks to and the identity it belongs to. This allows us to correlate a password with the host it logs into.

- **Weighting.** Every secret gets a score from its type, its lifetime, and its blast radius.

One more thing: we **deduplicate** secrets that appear on several machines, so we keep one copy of each. The same shared org token can turn up in hundreds of dumps. We also collapse re-runs of the same pipeline that differ only in run-identifiers (job IDs, timestamps, commit SHAs): same job, same secrets, one representative. If a secret actually *changed* between runs, it keeps its own entry, so nothing real gets lost.


With the noise stripped out, what’s left is something you can read at a glance. For every company and every asset inside it, we roll the findings up into a one-line state of exposure: how many real secrets, of what kinds, which posed the greatest risk, the window they leaked in, and whether a dependency bot was running in the blast radius.

It drills down the same way: each asset (a single repo or pipeline) carries its own summary: the systems it touches, the domains and runner hosts it exposed, and its relevant-vs-dead counts. We go from “this company is exposed” to “this pipeline leaked these secrets” without reading a single raw file.

From millions of noisy lines, we obtain a clean list of secrets. Filtered, deduplicated, weighted, sorted. We get secrets that are real, can be still alive, and that are attached to a context of usage.

We now get clear information that we can use to warn the affected companies.

## Conclusion

Forget the numbers for a second and look at the shape of the thing. The uncomfortable part of this write-up isn’t that secrets leaked in March 2026. It’s that, six months later, some of them still work.

That isn’t carelessness. After an infostealer runs, two questions turn out to be genuinely hard to answer: what exactly leaked, and what can it do in the wrong hands? A dump like this is thousands of machines and tens of thousands of variables, the same dead CI token screamed a thousand times, sitting right next to the one live key that matters.

Rotate everything blindly and you take the company down for a week. Rotate only what’s obvious and the rest stays valid for months.

The hard part of responding to an incident is exactly the challenge you just read about. We took a raw dump and turned it into here are the credentials that matter. Here’s who owns them, here’s which ones are still alive. Doing that on your own estate, under pressure, mid-incident, is the whole problem.

So we built a tool for it: [Depi’s incident response feature](https://depi.security/platform/incident-response/) does this mapping before, during and after a leak: the exposed assets, the live secrets, who they belong to, so you rotate from a list instead of a feeling.

FYI: At the time, Depi did not yet scan upstream GitHub Actions workflows and their associated repositories. Once we added that capability, we went back and found that Depi could detect the vulnerability retroactively.

If reading this leads you to wonder whether your own company appears in this leaked database and how an attacker could compromise your security by exploiting this information, just ask. You can reach us at [security@depi.security](mailto:security@depi.security).

### What to fix on Monday

If you only take four key actions to implement away from all this, take these:

- Kill static cloud keys in CI. Move AWS / GCP / Azure access out of environment variables and onto OIDC federation. Those will be short-lived and workload-bound, so there is nothing static to steal from a dump and nothing to rotate the morning after a leak.
- Keep publish tokens out of bot pipelines. npm, PyPI, Maven, Artifactory, NuGet and GitLab registry credentials have no business sitting in a Renovate or Dependabot run. Publishing belongs in a separate, human-triggered workflow, not in the same job that’s downloading and executing fresh third-party code.
- Put Renovate on a short leash. Use the smallest possible token (no, not 4), never a full api-scope PAT. Scope it to the repos it actually touches and turn auto-merge off for anything beyond lockfile-only patches. A bot that can both change your code and merge its own PRs is one leaked token away from being malicious.
- Claim your private package scopes publicly. For every private npm / PyPI / Maven scope your builds pull from, register the matching public name defensively, before someone else does and your CI happily installs their “newer” version.

Here was our gift. A dataset full of answers. Opened, refurbished and repackaged, and shared.
