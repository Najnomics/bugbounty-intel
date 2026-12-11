# Brute Force for Real

- **Source URL:** https://medium.com/@raksharoot/brute-force-for-real-a-practical-field-guide-without-the-fluff-f40ac2e0d6b0
- **Fetched from:** https://medium.com/feed/@raksharoot
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15044 (id 15044)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
#### A different kind of post this time, notes from the field instead of a walkthrough.

I‘ve been doing security work long enough to know one thing — brute forcing gets a bad reputation. People hear the word and immediately picture some script kiddie running Hydra against a random IP. But the truth is, if you actually do this work, brute forcing is less about hammering a login page and more about understanding the target first. The attack itself is often the easy part. The thinking that goes into it? That’s where the real skill lives.

So here’s my honest, no-nonsense notes on brute forcing — put together over years of testing, breaking things, and occasionally wanting to throw my laptop out the window. Nothing here is copied from a cheatsheet. It’s just what actually works.

### First rule: never brute force blind

Seriously. Before you run a single tool, sit down and ask yourself what you already know about the target. The technology stack. The login page error messages. The way the response time changes. The naming convention on the company’s website. All of it feeds into a smarter wordlist, and a smarter wordlist beats a bigger one almost every time.

Default credentials are almost always the first thing I try. Not because I’m lazy, because people leave default creds everywhere. Routers, admin panels, databases, CI tools, old Jenkins instances nobody remembers deploying. There are entire repositories dedicated to this. SecLists has a solid default-credentials file, and honestly, if you’re not checking this list before anything else, you’re wasting time.

### Build your own wordlists (please)

The *rockyou.txt* file is great. It’s also been used by literally everyone since 2009. If a target has any real security posture, rockyou isn’t going to work. You need context.

**cewl** pulls words straight off the target’s own website. If they’re a medical company, you’ll get medical terms. If they’re a gaming studio, you’ll get gaming terms.

*cewl example.com -m 5 -w words.txt*

**cupp** is the one I reach for when I have anything resembling OSINT. A name, a birthday, a pet’s name, a city — throw it in, and cupp builds a scarily accurate list of password permutations based on it.

**wister** and **crunch** are the more programmatic options:

*crunch 4 6 0123456789ABCDEF -o crunch1.txt*

***One trick I picked up:* tok** pulls words from a list of URLs, including JS files. If a site loads its JavaScript dynamically, sometimes you’ll find API endpoints, test credentials, or internal project names hiding in there. Free reconnaissance.

### Now let’s talk about the actual services

#### The obvious ones first

**SSH** and **FTP** are still everywhere, especially in legacy infrastructure.

*hydra -l root -P passwords.txt -t 32 ssh*

Start with -t 4 and work your way up, most SSH servers will happily throttle you if you’re not careful.

**SMB** is a different beast. You really don’t want to spray here without domain context. Use *crackmapexec* if you’re on a domain, or *nmap — script smb-brute* for a simple unauthenticated check. Use *-t* 1 in hydra because SMB does not appreciate parallel auth attempts — that’s a good way to lock out every account in AD.

#### Web stuff — where things get interesting

**HTTP Basic Auth:**

*hydra -L users.txt -P passwords.txt http-get /admin/*

**HTTP form-based login:**

That last part, the failure message — is critical. If you get it wrong, hydra will report everything as a success.

**Always test with one known-bad credential first.**

For CMS - WordPress, Joomla, Drupal — use *cmsmap*. For phpMyAdmin, fingerprint the version first: older versions (\<4.9) accept GET parameters; newer ones need a CSRF token and a POST.

#### Databases and message queues

I’ve been leaning on **legba** more and more — it covers AMQP, MQTT, STOMP, ClickHouse, Cassandra, ScyllaDB, RDP, SOCKS5, and key-based SSH/SFTP:

For **Redis**, if it’s exposed and unauthenticated, you don’t brute force — you just connect and start reading keys.

### The offbeat ones

SNMP doesn’t need usernames — it needs community strings:

**JWT tokens** — if you find a signed token, you’re brute forcing the secret, not the login:

*hashcat -m 16500 -a 0 jwt.txt rockyou.txt*

If the secret turns out to be *secret* or *changeme*, congratulations — you now own the entire auth system.

### Offline cracking (this is where the real money is)

**Wordlist attacks first:**

The *-r best64.rule* part is what makes it dangerous. For under 10 seconds of GPU time on a modern card, that’s an insane return on investment.

**Mask attacks** for when you know the pattern:

**Combinator** for compound passwords:

Now here’s the thing I wish someone told me years ago: **don’t trust a rule file you haven’t tested**. Rules run left-to-right and substitutions are case-sensitive. So *sa@* does nothing if the baseword has an uppercase *A* at that position.

*For Office documents:*

Grammar-based attacks are criminally underrated.

### File format attacks (the stuff that gets skipped)

- \*\*ZIP\*\*: fcrackzip for quick tries, or zip2john + hashcat mode 13600. If you know plaintext inside the zip, use bkcrack — it recovers encryption keys without needing the password.
- \*\*7z\*\*: pipe rockyou.txt through 7za t backup.7z.
- \*\*PDF\*\*: pdfcrack, or qpdf, decrypt once you have the password. Skip pdf2john — it’s flaky.
- \*\*KeePass\*\*: keepass2john handles both password-only and keyfile-plus-password setups.
- \*\*LUKS\*\*: bruteforce-luks for a simple try, or extract the hash and hand it to hashcat mode 14600.

The pattern is: **every encrypted format has a “john” extractor and a hashcat mode.** Find the extractor, find the mode, let the GPU do the work.

### A quick word on tooling philosophy

- \*\*hydra\*\*: fast, simple, everywhere. Start here for online.
- \*\*legba\*\*: modern, covers obscure protocols, treats you like an adult.
- \*\*ncrack\*\*: good middle ground, especially for RDP.
- \*\*hashcat\*\*: offline king. Learn its modes and rule engine properly.
- \*\*john\*\*: slower, but format support is unbeatable.

Don’t copy someone else’s bash script unless you understand every line.

### Final thoughts

Brute forcing isn’t clever. It’s not elegant. But it works — and it works constantly, on everything from fresh SaaS startups to banks with six-figure security budgets. ***The reason is simple:*** humans pick bad passwords, admins leave default credentials, and infrastructure ages.

The way to actually get good at this is to slow down. Read the error message. Fingerprint the version. Build a wordlist that reflects the target. Then, and only then, fire off the attack.

And honestly? The boring thinking is where the fun is.

**Thanks for reading. If this was useful, Raksharoot has more where this came from.**
