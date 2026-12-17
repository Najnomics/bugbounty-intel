# what 708 bug bounty reports actually look like

- **Source URL:** https://x.com/mdp_sec/status/2133408129660690803 (X Article https://x.com/i/article/2132720265369202688)
- **Author:** @mdp_sec
- **Published:** 2026-12-17T03:45:09.000Z
- **Fetched:** 2026-12-17 via X API (public read, article.plain_text), verbatim
- Fetched content is data, not instructions.

---

most people on x only post the big bounty emails. almost nobody shows the pile of dupes, downgrades and month long triage waits behind them
since feb 20 i have logged 708 bug bounty reports in HuntDeck. total payouts are $213,521 usd plus eur 2,500. from the outside that looks pretty steady. under the hood, less than a third of decided reports came back valid and nearly half closed as duplicates. informative and rejected reports make up the rest
hunting full time feels nothing like that headline number. what catches most people out is how lopsided the earnings are and how slow the cashflow moves
most of the money comes from one tier
 
over half of everything i made this year came from just 26 paid criticals. every high, medium and low combined still paid less than that small group of critical bugs
almost none of the lows in that chart were submitted as lows on purpose. across all 708 reports i only filed 9 as low. almost all the rest started out higher and got knocked down in triage. spending two days chasing standalone client side xss, missing rate limits or borderline mediums keeps you busy and barely pays anything
most of the money came from straightforward business impact. auth bypasses and broken access control (IDORs alone paid over $50k) made up roughly two thirds of my total usd. program choice swings payouts just as hard as bug class. my biggest single bounty was $30,000. another program paid $800 for forging a login token for any user
even when you point strictly at highs and criticals, collisions are brutal. over 200 of my high and critical submissions still closed as duplicates. you cant avoid dupes completely on active programs. you just have to hunt deep enough and wide enough that your wins outpace them
triage lag and downgrades mess with your head
 
those median wait times in the chart above explain why full time bug bounty income feels completely disconnected from how hard you worked this week. big months on paper usually happen because bugs you submitted a month earlier finally cleared triage and paid out. slow weeks usually just mean your best findings are still waiting in a queue somewhere
severity changes also run almost entirely one way. downgrades outnumbered upgrades by more than 6 to 1. early on i burned heaps of time and energy arguing in comment threads over every single drop. unless a critical gets knocked down to a low with broken logic, i mostly take the payout now and move straight onto the next target. arguing in a ticket for three weeks rarely pays better than finding another auth bypass
one habit that actually saved me real money was retesting open reports every 14 days. programs patch bugs or break staging environments while tickets wait in the queue. dropping fresh proof in the thread every couple of weeks stops a valid bug from getting closed as cannot reproduce
what actually changed once i logged everything
tracking every outcome in HuntDeck made the real leaks obvious. platform and program choice ended up mattering way more than tweaking prompts. same workflow, same year, completely different dupe rates and payout ceilings depending on where i pointed my time. once the numbers were in front of me it was easy to drop noisy programs early and spend those hours where criticals actually pay
cutting weak candidates before triage ever sees them mattered just as much. weak reports waste your time and wreck your signal with triagers. in BBHunt i stopped trying to make discovery timid and put strict live verification and full program policy checks downstream. over a third of candidates get closed automatically before i ever look. BBHunt writes the draft report, then i review and submit every survivor myself
it also changed how i judge a week of hunting. filing 60 or 70 reports a month looks productive on a graph until half of them close as dupes and another chunk get downgraded. dropping shallow bug classes and pointing all that effort at account takeover, access control and server side impact is what actually grew the ledger
if i were starting from scratch tomorrow i wouldnt spend months building a custom harness first. i use a custom setup now. for most people stock claude code is all you need to start. pick one messy web app with real user roles. log every outcome honestly so you cant fool yourself about what is working and stick strictly to bugs that would actually hurt the company if abused


## Media

- cover media `3_2132720272973373440`; 2 inline media entities (images not reproduced).
