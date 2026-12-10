# roundtables-quantum-rumors-ai-disclosures

- **Source URL:** https://immunefi.com/blog/expert-insights/quantum-rumors-ai-disclosures-vulnerabilities/
- **Fetched:** 2026-12-10
- **Researcher:** immunefi
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

*•*6 min read

# Quantum rumors, AI disclosures and the vulnerabilities we are seeing today

AI companies found weaknesses in today's cryptography, and the NSA, big tech and Ethereum reacted the same day. What we know so far, and what I see at Immunefi.

People have worried about quantum computers breaking encryption for decades. This week, the warning came from AI companies.

On December 2, the NSA, CISA and the Office of the National Cyber Director said "American SI companies" (SI meaning super intelligence) had privately disclosed discoveries affecting "some cryptographic systems currently in use"<sup>[\[1\]](#source-1)</sup>. The same day, Amazon, Apple, Google, Microsoft, OpenAI and others urged everyone to move to post-quantum cryptography "as soon as possible"<sup>[\[2\]](#source-2)</sup>.

In my view, two different stories got mixed up along the way. One is Anthropic's papers on lattice cryptography, which are public and theoretical. The other is what was disclosed privately to the government, and so far nothing about it has been published. For those of us securing value onchain, telling the two apart is the first step to preparing for either.

As I told Forbes the week before<sup>[\[3\]](#source-3)</sup>, "AI breaking the cryptography under Zcash or Ethereum is still a future risk... AI that finds bugs in live code is already here." That is still how I read it.

## The noise

The rumors started a week earlier. On November 25, the computer scientist Scott Aaronson wrote<sup>[\[4\]](#source-4)</sup> that he was "virtually certain" AI labs held cryptography "bombshells", while admitting he did not know what they were.

On November 30, Anthropic published four theoretical papers on lattice cryptography<sup>[\[5\]](#source-5)</sup>, the math behind the new NIST post-quantum standards. In simple terms, the researchers showed a quantum attack on those standards, but it only wins at key sizes far beyond anything deployed today. Anthropic says the results "do not have practical, real-world consequences for today's security systems".

The independent cryptographers who reviewed the work first<sup>[\[6\]](#source-6)</sup> called its scale "galactic", and they still recommend continuing the move to post-quantum cryptography. A later post<sup>[\[7\]](#source-7)</sup> claimed OpenAI had disclosed P=BQP to the intelligence community, meaning regular computers would be able to break cryptography, but it was later denied by OpenAI<sup>[\[8\]](#source-8)</sup>. So the rumor that AI cracked RSA has no proof, at least in these papers. The only thing we get from them is lower long-term confidence in this kind of cryptography.

## The serious story

Only one of these two stories is public, and fear piles up when there's confusion. The serious story is the private disclosure. The same December 2 statement said the disclosed discoveries "do not present an immediate and widespread threat" and the NSA advised national security operators to accelerate their post-quantum migration.

Cloudflare's Matthew Prince went even further and described the briefing as "a big deal"<sup>[\[9\]](#source-9)</sup>. When asked what was impacted, he said "assume anything that uses RSA or Elliptic Curve cryptography"<sup>[\[10\]](#source-10)</sup> (which covers the curves that pretty much all cryptography runs on). He later added<sup>[\[11\]](#source-11)</sup> "we're not doomed... this is no longer a drill".

The UK's National Cyber Security Centre added an important detail. Its CTO, Ollie Whitehouse, described the finding as "new" and "valid"<sup>[\[12\]](#source-12)</sup>, and said there is "no immediate threat".

We don't know who found it, which algorithms it impacts, or indeed if quantum computers are even involved. There has been no attack and nothing of the sort (e.g. signature manipulation) has occurred to date. On December 5, Anthropic and OpenAI said the weaknesses are "unrelated to Anthropic's recent papers on lattice cryptography", but they still named no algorithm<sup>[\[13\]](#source-13)</sup>.

Some teams had already got going. A week earlier, Zakura, a team building a Zcash full node, asked the remaining holders in the older Sapling pool to migrate, warning that a break would put the 400,000 ZEC there at risk<sup>[\[14\]](#source-14)</sup>. As I said to Forbes at the time, "the exposure collects in the funds that never move"<sup>[\[3\]](#source-3)</sup>.

My gut feeling is that most of this is overreaction. I also take seriously that the cryptography we use as the standard for a safe internet may be closer to being at risk. As the government said, there doesn't seem to be an immediate and widespread threat. That's what we know so far.

## What we see at Immunefi

AI and quantum computers are different risks. A large enough quantum computer could break older cryptography later, but AI is already helping attackers find software bugs they can exploit today.

Whatever this disclosure turns out to be, AI is already changing security in ways I can measure, because I see it in [our triage queue](https://immunefi.com/managed-triage/) every day.

As I wrote in November<sup>[\[15\]](#source-15)</sup>, in 2023 no report made with ChatGPT contained anything real. It was all spam.

Today, virtually all reports are written with AI. Proofs of concept are definitely created with AI, and even researchers' answers to our questions might be. The reports have also changed their format. They are around five times longer than they used to be, they carry a ton of code, and they describe far more complex issues.

Amid all the spam, AI is also finding real bugs. Since 2024, submissions on Immunefi have grown almost five times, valid findings have doubled and high-severity findings have more than doubled<sup>[\[16\]](#source-16)</sup>. A single researcher can now report complex bugs in different projects on the same day, work that used to take weeks or months.

AI is a future threat too, but its consequences are already part of our daily work, and we keep adapting as it evolves.

The AI risk I'd watch most closely is AI that sits next to the people and systems able to move funds. In three big hacks this year, compromising one point of control was enough to move the money.

## What I would do this month

We don't know what the US government will publish, so this part is my opinion. I don't think founders need to be worried enough to move their treasury or change their cryptographic primitives right now. I'd be worried enough to start a plan this month, especially if your protocol depends heavily on certain primitives, because you need to be ready for a migration.

For most protocols, the heaviest part of this migration happens at the chain level, and on Ethereum that timeline has just moved forward. In November, Ethlabs, a separate research lab, set out a plan for Ethereum to be post-quantum in 2027<sup>[\[18\]](#source-18)</sup>. On December 2, the Ethereum Foundation said it is putting its "full weight" behind reaching post-quantum security before the end of 2027<sup>[\[19\]](#source-19)</sup>. When the new signatures arrive, protocols will still need to move their keys and contracts onto them.

The first step costs nothing. Write down the keys that move money, the keys that deploy code, and the keys to your front-end hosting and server access. Then map every point where one person or system can move funds alone, and ask what it would cost if that point failed.

Two other steps follow:

- **Make keys and schemes replaceable.** Rotatable admin roles and smart-contract accounts let you swap signature schemes when your chain supports them. The cryptographers who reviewed Anthropic's work recommend the same kind of agility<sup>[\[6\]](#source-6)</sup>, along with hybrids that combine schemes.
- **Keep treasury wallets separate from the wallets that sign day-to-day transactions.** If a treasury holds more than $10M, it is also worth knowing what "bunker mode" is<sup>[\[20\]](#source-20)</sup>. In simple terms, every key signs only once and is then replaced, so no key that has already signed keeps control of the funds. Nothing published today calls for it, so I would keep it in the plan as an option and leave it off this week's list.

A bug that AI can find this month is a bigger threat to your users than a signature scheme that may weaken in the coming years. What decides the outcome is whether the right people find it first.

If you want a second pair of eyes on your key inventory, or on code that is already live, [get in touch with our team](#second-pair-of-eyes).

## Want a second pair of eyes?

## Sources

1. NSA, ["NSA Advises Immediate Transition to Post-Quantum Cryptography to Protect National Security Systems"](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/), and CISA, ["Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities"](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities), December 2, 2026.
2. Amazon, Anthropic, Apple, Google, Microsoft, OpenAI and others, ["Joint statement on transition to post-quantum cryptography"](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography), published by Anthropic, December 2, 2026.
3. Forbes, ["The AI threat to crypto is here, and it's not breaking codes"](https://www.forbes.com/sites/murtuza-merchant/2026/11/27/the-ai-threat-to-crypto-is-here-and-its-not-breaking-codes/), November 27, 2026.
4. Scott Aaronson, [post on Shtetl-Optimized](https://scottaaronson.blog/?p=10379), November 25, 2026.
5. Anthropic on X, [post announcing four papers on lattice cryptography](https://x.com/AnthropicAI/status/2127538548119339339), November 30, 2026, and [the papers on GitHub](https://github.com/anthropics/formal-math/tree/main/lattices).
6. Cryptography Incident Review Group, ["Initial Assessment of Anthropic's Findings on Lattice Cryptography"](https://cirg.org/statements/1/), November 30, 2026.
7. Martin Shkreli on X, [post on OpenAI and P=BQP](https://x.com/MartinShkreli/status/2128941103760220336), December 4, 2026.
8. Mark Chen on X, [post saying OpenAI hasn't proved P=BQP](https://x.com/markchen90/status/2129032404861907422), December 5, 2026.
9. Matthew Prince on X, ["Do not ignore this"](https://x.com/eastdakota/status/2128329678633287903), December 3, 2026.
10. Matthew Prince on X, [reply on what is affected](https://x.com/eastdakota/status/2128333858798186982), December 3, 2026.
11. Matthew Prince on X, ["The best advice right now"](https://x.com/eastdakota/status/2128381823898337691), December 3, 2026.
12. The Record, ["UK cyber agency confirms new encryption threat, separate from Anthropic research"](https://therecord.media/uk-cryptography-cyber-encryption), December 3, 2026.
13. Anthropic and OpenAI, [joint statement on cryptography](https://www.anthropic.com/news/joint-statement-cryptography), December 5, 2026.
14. Zakura on X, ["Riemann is solved. Zcash adapts."](https://x.com/ZakuraZcash/status/2125766531393228908), November 26, 2026.
15. Gonçalo Magalhães, ["From AI spam to PHP2Shell"](https://goncalomagalhaes.com/en/blog/from-ai-spam-to-php2shell), November 10, 2026.
16. Immunefi platform data, [bug bounty programs](https://immunefi.com/bug-bounty/), January 2024 to November 2026, pulled from Immunefi's Metabase on December 4, 2026.
17. DefiLlama, [hacks dataset](https://defillama.com/hacks), pulled December 4, 2026, with [Immunefi's analysis](https://immunefi.com/research/2026-hacks-breakdown/).
18. Ethlabs, ["An Ethlabs view on post-quantum and post-AI timelines: pqai27"](https://ethlabs.org/writings/pqai27.html), November 11, 2026.
19. Ethereum Foundation on X, [post on reaching post-quantum security before the end of 2027](https://x.com/ethereumfndn/status/2128199550837948711), December 2, 2026.
20. @mzeller on X, [post on bunker mode for a Safe](https://x.com/mzeller/status/2128562140571381953), December 3, 2026.
