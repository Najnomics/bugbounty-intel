# RSA Isn’t Broken — But Its Expiry Date Just Got Real

- **Source URL:** https://medium.com/@vedanthore/rsa-isnt-broken-but-its-expiry-date-just-got-real-a6a65f73f4dc
- **Fetched from:** https://medium.com/feed/@vedanthore
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15047 (id 15047)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
RSA-2048 was not broken. But NSA, NIST, Chrome and Cloudflare just gave RSA a written expiry date- deprecated 2030, disallowed 2035.

Your bank login, your email, your company’s VPN- almost all of it is wrapped in RSA.

It is the lock on the front door of the internet. Every time your browser shows the little padlock, RSA (or its elliptic-curve cousin) did the handshake that made the connection private. So when a rumor spread in late November 2026 that "AI broke RSA-2048", it hit like a bomb going off in the foundations.

Here is the truth, and it is stranger than the rumor: nobody broke RSA-2048. No paper, no factored key, no lab statement. And yet, in the same week the rumor died, the NSA, NIST, Chrome and Cloudflare all moved - and RSA got a written expiry date for the first time.

Let me break down what actually happened, why the real story is about engineering and deadlines rather than a single break, and what bounty hunters should take from it.

#### 🔍 #1 - What Actually Happened in November

The rumor started the way rumors do now: on X, in late November 2026, unverified claims spread that a frontier AI lab had cracked 2048-bit RSA. Elon Musk replied on November 29 that he had heard the same "from a few people". That was enough. Within days the claim was everywhere, and so was the panic.

What did the claim rest on? Nothing public. No paper, no code, no factored challenge number, no lab statement. As of November 29, the largest RSA number ever factored in public was still 896 bits long - less than half the size of RSA-2048. The rumor had no evidence behind it, and none has appeared since.

But the rumor did not come out of nowhere. It landed on ground that had been softened by two real events in September -and those are the part of the story that actually matters.

On September 3, 2026, Eric Lu of Cognition factored RSA-260, an 862-bit number, using the company's Devin AI agent to build a GPU version of the general number field sieve. Sixteen days later, on September 19, Stephen A. Weis of Anthropic factored RSA-896, a 270-digit number, with Claude porting the same open-source factoring software (CADO-NFS) to run on up to 2,048 GPUs over about ten days - roughly 30 GPU-years of compute.

The previous record, RSA-250 at 829 bits, had stood since February 2020. In sixteen days it fell twice. Both records were set by AI coding agents porting old software to GPUs. Neither involved a quantum computer. Neither involved new mathematics. The algorithm did not change - the engineering did.

That distinction is the whole story. The September records did not break RSA. They changed what breaking the *smaller* RSA keys costs- and who can afford it.

#### 🧮 #2 - The Two Records That Changed the Math

To understand why September mattered, you need the factoring cost curve.

Every extra 34 bits of key size multiplies the factoring work by about 2.6. The two September runs matched that curve almost exactly, which is how we know the math is unchanged. But the price of running the curve collapsed, because the work moved from CPUs to GPUs, and the GPU code was written by AI agents in days rather than by specialists over months.

Here is where the ladder now stands:

- **RSA-896 (896 bits):** factored September 19, 2026. About 30 GPU-years, run mostly on idle cluster capacity. The largest RSA number ever factored in public.
- **RSA-1024 (1,024 bits):** never factored in public - but now priced. Cognition's estimate is about $30 million of GPU time for one key, roughly 900 to 1,050 GPU-years, five to six months of wall-clock work. Weis judged RSA-1024 keys "vulnerable to many organizations with data-center GPU fleets".
- **RSA-2048 (2,048 bits):** still unfactored, and roughly a billion times harder than RSA-1024 by the same scaling -on the order of a trillion GPU-years, or a $32 quadrillion rental bill. No GPU fleet can close that gap.

Read that carefully. RSA-2048 is not broken, and the September records do not bring it meaningfully closer. What they *do* break is the tier below it. RSA-1024 was already deprecated in 2013 and disallowed for new federal protection in 2014 - but it is still out there, in old TLS endpoints, in DKIM email signing keys, in hardware security modules and enterprise archives. Two AI-assisted records in sixteen days moved 1024-bit RSA from "theoretical" to "a budget line item" for a well-funded attacker.

Think of it like a safe-cracking contest. Nobody picked the bank vault. But two teams just showed that the office safe - the one a thousand companies still use for their spare keys - can now be opened for the price of a luxury car. The vault is fine. The office safe is not. And the industry just realized how many office safes it has.

For bounty hunters, this is the first concrete takeaway, and it is already actionable: RSA-1024 and below is a finding, right now, in 2026. Not a theoretical one. A key size that a hyperscaler can factor for $30 million is a key size you report the moment you find it in scope.

#### 📡 #3 -December 2: The NSA Said “Now”

Then came the week that turned a factoring story into a migration deadline.

On December 2, 2026, the NSA published a seven-page advisory, *Immediate Actions to Push Toward Post-Quantum* (PP-26-4956), telling owners and operators of US National Security Systems to "immediately accelerate the transition to post-quantum cryptography". The same day, the NSA, the Office of the National Cyber Director and CISA published a joint statement - and eight technology companies (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle) signed a statement backing the government's call.

Read the two documents together, because the contrast between them is the point:

- The NSA advisory is urgent in wording: six actions - inventory every use of public-key cryptography; move TLS services to TLS 1.3 with hybrid key exchange; stand up post-quantum certificate authorities; replace certificates, PKI and code signing; update software and firmware to enable PQC; triage the systems you cannot upgrade.
- The joint statement is calming in wording: the recent advances “do not present an immediate and widespread threat” to current cryptography.

Both can be true at once. The advances are real - frontier AI models solving previously unsolved mathematical problems, per the joint statement - but neither document names the companies, the algorithms affected, or the nature of the findings. The NSA says: migrate now because the direction is clear, not because a break was demonstrated.

Two details from the advisory deserve attention. First, the urgency is in the wording, not in a new calendar - the advisory sets no new deadlines of its own. Second, it warns about a config trap: TLS 1.3 selects algorithms differently from TLS 1.2, and the key establishment mechanism must be separately configured. Moving to TLS 1.3 alone does not make a connection post-quantum - and the advisory is explicit: "Do not leave non-PQC defaults in place."

The industry did not wait for details. Anthropic and OpenAI said on December 5 they are bringing their own migration forward to the first half of 2027. And in the same 48 hours, two more institutions moved the goalposts on their own.

#### 🛡️ #4 - The Expiry Date Is Already Written Down

Here is the part the rumor mill missed entirely: RSA already had an expiry date before December, written down by NIST.

NIST IR 8547, finalized October 27, 2026, sets the retirement schedule for quantum-vulnerable public-key algorithms: RSA, ECDSA, EdDSA and Diffie-Hellman are deprecated after 2030 and disallowed after 2035 - at every key size. Bigger keys do not buy a later date. RSA-3072 (128 bits of security) gets the same dates as RSA-2048 (112 bits), because Shor's algorithm breaks RSA at any key size once a cryptographically relevant quantum computer exists. The goal is a complete migration by 2035.

The replacement standards already exist. NIST finalized its first three post-quantum standards in August 2024: ML-KEM (FIPS 203) for key establishment, ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) for signatures. The NSA's CNSA 2.0 suite prioritizes the same algorithms, and new national security equipment must support them by 2027.

Then December added hard dates from the people who run the web:

- **Chrome, December 3:** from March 15, 2027, Chrome will stop trusting CA keys that use ECDSA P-256. Sites whose certificate chains run through a P-256 CA get a full-page interstitial. This is a classical cleanup, not a post-quantum requirement - but it forces a certificate reissue cycle right when everyone is rethinking their chains anyway.
- **Cloudflare, December 3:** pulled its “fully post-quantum” target from 2029 to 2027. It reports 73% of human HTTPS requests to its edge already negotiate post-quantum key exchange- but only 18% of origin servers support it.
- **Let’s Encrypt:** Merkle Tree Certificates (MTCs) -the post-quantum-signed certificates- go generally available in February 2027.

And the plumbing is already further along than most people realize. Hybrid key exchange X25519MLKEM768 - classical X25519 plus ML-KEM-768, standardized as RFC 10024 in August 2026 - is already the default in Chrome 131+, Firefox 132+, Safari 26, OpenSSL 3.5+, Go 1.24+ and Node 24.5+. OpenSSH has shipped post-quantum key exchange by default since version 10.0. The key exchange layer is migrating. The authentication layer - the certificates themselves - is the part still catching up, which is why 8 out of 8 major sites probed in December negotiated hybrid key exchange while 0 out of 8 served a post-quantum-signed certificate.

So no, RSA is not broken. But this is what "not broken" looks like now: deprecated in 2030, disallowed in 2035, distrusted in browsers from March 2027 for its elliptic-curve sibling, and being replaced in the handshake by every major browser and library already. The expiry date is not a rumor. It is published, dated, and being enforced by the infrastructure itself.

The other half of the story is the threat that makes the dates matter: harvest now, decrypt later. An adversary who records your encrypted traffic today does not need to break RSA today. They need RSA to break once, at any point in the future, while the data is still sensitive. Every RSA-2048-encrypted secret with a shelf life past 2035 is already exposed to that bet. That is why the migration deadlines are about long-lived data first - and why "nothing is broken yet" was never the right reason to wait.

#### 🎯 #5 - The Bug-Bounty Playbook For This Bug Class

This is not a story about one vulnerability with a CVE number. It is a story about an entire algorithm family entering its retirement -and retirements pay bounty hunters who know where to look.

**Hunt the weak keys first.** RSA-1024 and below is the tier the September records priced. In scope, check: TLS endpoints still negotiating RSA-1024 certificates, DKIM signing keys at 1024 bits (email authentication is a soft target - a factored DKIM key lets an attacker sign mail as your domain), old VPN concentrators, legacy appliances, and any service whose certificate chain you can read with a single openssl command. A 1024-bit key in 2026 is a finding with a price tag attached: about $30 million to factor, and falling.

**Hunt the padding oracles.** RSA's classical implementation flaws never went away. PKCS#1 v1.5 padding oracles (the Bleichenbacher family, ROBOT and its descendants) still show up in old TLS stacks, custom decryption endpoints, and anywhere a server's error responses leak whether a padding check passed. Test the error behavior, not just the happy path - a server that answers "padding invalid" differently from "decryption failed" is telling you something.

**Hunt the factoring-adjacent flaws.** Shared primes, close primes, small private exponents, keys generated with weak entropy - the classic RSA key-generation failures. Tools exist for all of these: batch GCD across public keys to find shared factors, ROCA checks for Infineon-generated keys, Fermat factorization for primes that are too close together. When a program's scope includes TLS endpoints, collect the certificates first and test the keys offline. You are not attacking the math; you are attacking the generation.

**Hunt the migration gaps.** The transition itself is now the attack surface. Servers that negotiate hybrid X25519MLKEM768 on one path and fall back to classical X25519 on another. Certificate chains with a P-256 CA that Chrome will distrust on March 15, 2027. JWTs still signed with RS256 where the verifier accepts none of the new ML-DSA algorithms from RFC 9964. SSH servers that never enabled the post-quantum key exchange OpenSSH has shipped by default since 10.0. Every one of these is a concrete, reportable finding with a deadline attached - and deadlines make reports get fixed.

**Scope discipline stays non-negotiable.** None of this is permission to spray factoring attempts at random keys. Test in your lab, test in-scope targets, and report the weak key or the oracle even before you have factored anything - a confirmed 1024-bit RSA key on a production service is already a critical finding. You do not need to spend $30 million proving it.

#### 🛠️ Testing Checklist- RSA and the Crypto Transition

Here is my checklist for this bug class:

**Finding the weak keys:**

- Which RSA key sizes are in use across the target’s TLS, DKIM, SSH and code-signing surfaces? (Anything at 1024 bits or below is urgent.)
- Pull the certificate chain for every public hostname -what key sizes and curves are in the CA path? (Any P-256 CA key needs reissue before March 15, 2027.)
- Are there long-lived RSA-2048 certificates valid past 2030? (They expire into the deprecation window- flag them for rotation planning.)

**Proving the impact:**

- Can you confirm the key size and algorithm from public data alone? (Certificate transparency logs and a single TLS handshake are usually enough.)
- For a suspected weak key: is it a shared prime, a ROCA key, or a close-prime pair? (Test offline- never run factoring jobs against a live target.)
- What data does this key protect, and how long does it stay sensitive? (Harvest-now-decrypt-later is the impact frame: name the shelf life.)

**Transition-specific:**

- Does the TLS stack negotiate X25519MLKEM768? (Test with openssl s\_client and read the negotiated group.)
- Is the server’s certificate chain free of P-256 CA keys? (Chrome’s March 2027 deadline is the clock.)
- Are JWTs, SSH host keys and code-signing keys covered by the migration plan, or only web TLS? (The forgotten surfaces are where the findings live.)

**Impact framing for the report:**

- Do not write “weak RSA key.” Write what it becomes: a factorable key protecting live traffic, with a public price tag and a published expiry date.
- Name the blast radius: what traffic flows through this key? What does it sign? How long is the data sensitive?
- Include the “not broken yet” note: the finding is not that RSA-2048 fell- it is that this key sits below the tier that is already priced, or past the deadline that is already written down.

#### 🏁 Final Thoughts

The RSA story of December 2026 is unsettling for the opposite reason most security stories are unsettling. There was no breach, no zero-day, no leaked exploit. There was a rumor with no evidence - and a week of institutions quietly deciding that the rumor did not matter, because the real deadline was already on the calendar.

September proved the engineering: AI agents can now port classical cryptanalysis to GPUs in days, and the price of factoring the small keys fell off a cliff. December proved the politics: the NSA said migrate now, eight companies agreed, NIST's 2030/2035 dates were already final, Chrome set March 15, 2027 for P-256 CAs, and Cloudflare pulled its target to 2027. RSA-2048 survived all of it, untouched. And RSA still got an expiry date.

The defenders who handle this well will not win by arguing about whether RSA is broken. They will win with inventory: knowing every key, every certificate, every chain they own, and which ones sit below the priced tier or past the written deadline. The attackers who handle this well will not win by breaking RSA-2048 either. They will win by finding the 1024-bit keys, the padding oracles, and the forgotten DKIM signers - the places where the retirement is already overdue.

Test the keys. Question the certificates. And remember: when the algorithm guarding the internet gets an expiry date, the finding is not the break. The finding is everything still running on borrowed time. Verify first, trust later. 🔒

*Found this useful? Follow for more real-world vulnerability breakdowns* and bug *bounty content. 🙌*

*Thanks for reading! If this breakdown helped you understand how RSA’s retirement actually works, consider supporting the work:*

☕ [**Buy me a Coffee**](https://ko-fi.com/loopxvedant) (ko-fi.com)

*Every coffee keeps the deep-dives coming.*

**⚠️ Ethical Disclaimer**: This article is for educational purposes only. The techniques and vulnerabilities discussed here are explained to help defenders and bug bounty hunters understand real attack chains. Never test systems you don't own or lack explicit written permission to test. Unauthorized access is illegal - hack ethically, report responsibly, and stay on the right side of the law.
