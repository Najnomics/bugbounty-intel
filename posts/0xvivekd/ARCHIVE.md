# @0xvivekd — full verbatim X archive (security-relevant posts)

_Generated 2026-12-22 from the X API (full-archive search + timeline). Every post below is copied word-for-word; t.co links are expanded; quoted posts are inlined in full; media are listed with alt text when the author provided it. Posts are grouped by conversation (a thread = the author's root post followed by their own replies, oldest first). Groups are newest first. An agent without X access can rely on this file._

- Posts in this file: 45
- Conversations/threads: 27
- Oldest post captured: 2025-11-11
- Newest post captured: 2026-12-19


---

## 2026-12-19 · Post · Ride the wave https://twitter.com/i/status/2134204589792473473


### Post — @0xvivekd — 2026-12-19 09:37 UTC (2026-12-19 10:37 WAT)

- URL: https://x.com/0xvivekd/status/2134221475767107631
- Metrics (at fetch): bookmark 16, impression 1103, like 30, quote 0, reply 0, retweet 0

> Ride the wave https://twitter.com/i/status/2134204589792473473

**Links in post:** https://twitter.com/i/status/2134204589792473473

**Quoted post (full text):**

    #### Quoted post — @GalloDaSballo — 2026-12-19 08:30 UTC (2026-12-19 09:30 WAT)
    
    - URL: https://x.com/GalloDaSballo/status/2134204589792473473
    - Metrics (at fetch): bookmark 15, impression 1921, like 27, quote 1, reply 4, retweet 6
    
    > What does it mean to ride the wave? [pic.x.com/T2Vah9upvp]
    
    **Media:**
    - media `13_2133200775295692802` (details not returned by the API)
    


---

## 2026-12-18 · Reply · @thsottiaux No cyber restrictions for daybreak blue users


**Context — conversation root by another account:**

#### Root post — @thsottiaux — 2026-12-18 19:31 UTC (2026-12-18 20:31 WAT)

- URL: https://x.com/thsottiaux/status/2134008577266188647
- Metrics (at fetch): bookmark 319, impression 967377, like 5716, quote 156, reply 5302, retweet 97

> What would make your team or company insta switch to GPT-6.3 Astra?


### Post — @0xvivekd — 2026-12-18 20:22 UTC (2026-12-18 21:22 WAT)

- URL: https://x.com/0xvivekd/status/2134021600081334478
- Metrics (at fetch): bookmark 0, impression 4073, like 21, quote 0, reply 0, retweet 0

> @thsottiaux No cyber restrictions for daybreak blue users


---

## 2026-12-10 · Post · @Dooflin5 @b612security Yes and no.


**Context — conversation root by another account:**

#### Root post — @1899768709943607297 — 2026-12-09 12:14 UTC (2026-12-09 13:14 WAT)

- URL: https://x.com/1899768709943607297/status/2130637101859553298
- Metrics (at fetch): bookmark 433, impression 38048, like 297, quote 4, reply 9, repost 35

> https://x.com/i/article/2130637094641102848
>
> [X Article — The AI Workflow Behind a $1,000,000 Bug (w/ Vivek) — full text follows]
>
> Vivek, #2 bounty hunter on Immunefi's 2026 leaderboard and a security researcher at B612, has recently cashed out $1,000,000 from a single bug. He shares with us the AI workflow behind it and how he built it.
> The million dollar report was born on a Saturday, a half-day for him. Relatives were coming over, so he submitted it and closed his laptop. He didn't tell anyone. By the time they left, it was confirmed. By Monday, it sat at $1 Million.
> The bug had $400M at risk. In 2026 alone, he has made more than $1.4 Million, including a $250,000 Critical. Since September 2025, he has reported 45 bugs in 35 protocols across EVM, Solana and Cosmos. Of those, 16 were Critical or High.
> Vivek came from accounting and had never written a line of code. He started in security in 2024, after four years in crypto. Today, he is one of our researchers at B612. We sat down with him to hear about his process, where it came from, and how he turned it into one of the most effective workflows in the space.
> Picking a program
> His exposure to crypto started years before security. From 2020, he participated in IDOs, did on-chain analytics, and airdrop farming. The experience made him well informed about the projects in the space and their reputation. And since he doesn't have any preference for protocol types, picking a program for him is pretty straightforward:
> Since I have been in crypto for a long time, I know the team's reputation and how much funding they have. I have looked at so many programs, and I have been in crypto for so long that usually I have an understanding of what the codebase is supposed to do, even without looking at it.
> As competition grew and duplicates started to pile up, he switched his strategy to bigger and older programs. He now has fewer targets, but digs deeper and stays on them longer.
> The setup in a nutshell
> His system for bug bounties is "almost 100% AI." At the heart of it is a "find all bugs" prompt, targeted at a single asset (more on that below).
> Suppose I am starting a new program today. I will just copy the bug bounty rules into Visual Studio Code, start a Codex and a Claude Code session, and give it my prompt for finding issues.
> He used to run it on multiple programs, but as usage limits tightened, he narrowed it down. Nowadays, it's usually a single program with two or three models on it. That costs him roughly $1,200 to $1,300 a month, up from $400 when he started.
> How the prompt evolved
> The workflow was originally inspired by Hound. However, what made it successful was relentless iteration and experiments with everything that's out there:
> The workflow itself is constantly changing based on experience. And usually, whenever I see something interesting on Twitter, I try to experiment with it. Open source tools, sometimes even general advice, like this prompt format works better, or this model is trending right now. So I experiment with different tools as well as prompts.
> Earlier, it used to be a checklist approach. Today, he doesn't give it any clue of what bugs might be in there. He also fundamentally changed the way models approach the codebase. The common way to hunt is to choose an impact and then work backwards. He chooses an asset instead. It's either the one that has the most money or the biggest attack surface. Then he runs it with /goal, so agents keep grinding on the asset longer instead of stopping within an hour.
> That's how he tracked down the $1M bug: "The exact prompt was different, but the logic was the same. I was giving one specific asset and find all bugs."
> Converting leads to bugs
> The prompt usually comes back with something to work with, and that's where he steps in. Even if the AI finds no issues, he will drill down manually and ask follow-up questions on anything that looks interesting. But never multiple issues at once: "I am only trying to find one issue at a time. And I am not trying to one-shot it. If it's valid, submit. Otherwise, repeat the workflow."
> If that gets him nowhere, he might consult the AI:
> Many times, if I am not going anywhere, then I ask the AI itself, like, what will you do in this case to find a bug?
> Triage
> Triage used to be all manual, but he has now managed to outsource a big part of it to AI. His judgment matters most when it comes to intended design, as LLMs still struggle to establish what the expected behavior is.
> False positives
> The biggest problem he faced was false positives. By carefully adding constraints, he cut them down to 50%. Four of them made the most difference:
> Include a PoC: "Without a PoC, do not report anything"
> No mocks: "Don't use mocks in PoC"
> No isolation: "Never look at a function in isolation but at its interaction in the entire protocol"
> Scan code history: "Check the history to know whether this is a known issue or intended design"
> The last one surfaced his second accepted finding in our private bug bounty for Centrifuge:
> I knew it was out of scope, but I also realized that this might not be intended. I asked AI to look at the entire history.
> $1M report
> The history check is also how the $1M bug unraveled:
> I could not believe that the team itself would miss such a bug. But then I went through the history. There were a lot of changes in the history, and that's the reason they missed it. It was not vulnerable. Then they changed it and made it vulnerable.
>
> I thought that it is such a big bug, I should report it ASAP. But also, the report has to be decent, so I submitted the report maybe in the next 30 minutes.
>
> I wasn't afraid of duplicates, because it would have been fixed ASAP, as $400M could be stolen.
>
> When they confirmed the bug within 1 hour, I was convinced that it is not a small bug. Usually, these things don't get confirmed within 1 hour. Initially, they just confirmed the bug without confirming the impact, and they asked me, what is the impact? How much is at risk? So I prepared a better PoC and a better report.
> When to walk away
> His days start with chess. Around 2pm he opens his laptop and decides whether to stay. Either he continues with the same program or tries something new. It also depends on whether he's getting anywhere with that particular bounty. If there's nothing interesting, he switches.
> If a round comes back clean, he repeats it, "usually four, five tries". The longest he went without a find on a single program was around two weeks. The judgment to stay longer was key to the $250,000 Critical in August:
> It took 4 or 5 days. This one was a more complex bug. This was many rounds, even more than 10 rounds, I think.
> The entire workflow visualized:
>  
> A note for beginners
> If you are starting out:
> Experiment with open-source skills from Twitter: "Start with open source skills on Twitter, look at how they are made, and experiment with different stuff. Find what works for you."
> Expect nothing for the first year: "For someone starting today, don't start unless you can give at least 1 year to it without making any money."
> For him, the $1M settled it at home:
> Crypto is not perceived very well, especially in India. So when I switched from CA to crypto, there were a lot of naysayers, so this was a good response to them.
> Work with researchers like Vivek
> Researchers like Vivek review code at B612 Security. If you're building a lending protocol, a DEX or a stablecoin, on EVM, Solana or Cosmos, reach out for a security assessment.
>
> [Links in article: https://x.com/0xvivekd, https://github.com/scabench-org/hound, https://b612security.com/contact]

**Links in post:** https://x.com/i/article/2130637094641102848


### Post — @0xvivekd — 2026-12-10 09:35 UTC (2026-12-10 10:35 WAT)

- URL: https://x.com/0xvivekd/status/2130959506859589884
- Metrics (at fetch): bookmark 1, impression 58, like 2, quote 0, reply 0, repost 0

> @Dooflin5 @b612security Yes and no.
>
> There are some bugs which are found by all models within the 1st day of a contest/bounty.
>
> But there are other bugs which won't be found without asking the right questions.


---

## 2026-12-09 · Thread · In 2024, I came into Web3 security from accounting without having written a single line of code. 


Tags (automatic): AI-assisted hunting


### Post — @0xvivekd — 2026-12-09 14:26 UTC (2026-12-09 15:26 WAT)

- URL: https://x.com/0xvivekd/status/2130670317483995271
- Metrics (at fetch): bookmark 302, impression 10601, like 346, quote 4, reply 16, repost 29

> In 2024, I came into Web3 security from accounting without having written a single line of code. 
>
> Since September 2025, that journey has led to 45 valid bugs across 35 protocols, $1.4M+ in bounties in 2026, and recently a $1,000,000 payout protecting $400M at risk.   
>
> Sat down with @b612security to share my complete AI workflow, what failed early on, and how it actually works day to day.
>
> If you're a new researcher starting out today, a few honest takeaways from my experience:
>
> 1. There is no "magic one-shot prompt." Early on, false positives and duplicates were my biggest bottleneck. Everything changed when I stopped feeding vulnerability checklists and started targeting a single high-value asset at a time.
>
> 2. Constraints beat cleverness. Requiring a runnable PoC, banning mocks, tracing full cross-contract interactions rather than isolated functions, and checking git history for silent regressions cut my false positives in half—and git history is exactly how the $1M bug surfaced.
>
> 3. Persistence compounds. Some findings show up quickly; a $250k Critical took 10+ rounds over several days of clean runs before anything broke.
>
> 4. Give yourself a full year with zero financial expectations. Experiment relentlessly with open-source tools and workflows on X until you build intuition for what intended protocol design looks like.
>
> You don't need a traditional CS background to make it in this space—you need patience, strict verification habits, and willingness to iterate when nothing seems to work.
>
> Grateful to the @b612security team for documenting the full process 👇

**Links in post:** https://twitter.com/b612security/status/2130637101859553298

**Quoted post (full text):**

    #### Quoted post — @1899768709943607297 — 2026-12-09 12:14 UTC (2026-12-09 13:14 WAT)
    
    - URL: https://x.com/1899768709943607297/status/2130637101859553298
    - Metrics (at fetch): bookmark 433, impression 38048, like 297, quote 4, reply 9, repost 35
    
    > https://x.com/i/article/2130637094641102848
    >
    > [X Article — The AI Workflow Behind a $1,000,000 Bug (w/ Vivek) — full text follows]
    >
    > Vivek, #2 bounty hunter on Immunefi's 2026 leaderboard and a security researcher at B612, has recently cashed out $1,000,000 from a single bug. He shares with us the AI workflow behind it and how he built it.
    > The million dollar report was born on a Saturday, a half-day for him. Relatives were coming over, so he submitted it and closed his laptop. He didn't tell anyone. By the time they left, it was confirmed. By Monday, it sat at $1 Million.
    > The bug had $400M at risk. In 2026 alone, he has made more than $1.4 Million, including a $250,000 Critical. Since September 2025, he has reported 45 bugs in 35 protocols across EVM, Solana and Cosmos. Of those, 16 were Critical or High.
    > Vivek came from accounting and had never written a line of code. He started in security in 2024, after four years in crypto. Today, he is one of our researchers at B612. We sat down with him to hear about his process, where it came from, and how he turned it into one of the most effective workflows in the space.
    > Picking a program
    > His exposure to crypto started years before security. From 2020, he participated in IDOs, did on-chain analytics, and airdrop farming. The experience made him well informed about the projects in the space and their reputation. And since he doesn't have any preference for protocol types, picking a program for him is pretty straightforward:
    > Since I have been in crypto for a long time, I know the team's reputation and how much funding they have. I have looked at so many programs, and I have been in crypto for so long that usually I have an understanding of what the codebase is supposed to do, even without looking at it.
    > As competition grew and duplicates started to pile up, he switched his strategy to bigger and older programs. He now has fewer targets, but digs deeper and stays on them longer.
    > The setup in a nutshell
    > His system for bug bounties is "almost 100% AI." At the heart of it is a "find all bugs" prompt, targeted at a single asset (more on that below).
    > Suppose I am starting a new program today. I will just copy the bug bounty rules into Visual Studio Code, start a Codex and a Claude Code session, and give it my prompt for finding issues.
    > He used to run it on multiple programs, but as usage limits tightened, he narrowed it down. Nowadays, it's usually a single program with two or three models on it. That costs him roughly $1,200 to $1,300 a month, up from $400 when he started.
    > How the prompt evolved
    > The workflow was originally inspired by Hound. However, what made it successful was relentless iteration and experiments with everything that's out there:
    > The workflow itself is constantly changing based on experience. And usually, whenever I see something interesting on Twitter, I try to experiment with it. Open source tools, sometimes even general advice, like this prompt format works better, or this model is trending right now. So I experiment with different tools as well as prompts.
    > Earlier, it used to be a checklist approach. Today, he doesn't give it any clue of what bugs might be in there. He also fundamentally changed the way models approach the codebase. The common way to hunt is to choose an impact and then work backwards. He chooses an asset instead. It's either the one that has the most money or the biggest attack surface. Then he runs it with /goal, so agents keep grinding on the asset longer instead of stopping within an hour.
    > That's how he tracked down the $1M bug: "The exact prompt was different, but the logic was the same. I was giving one specific asset and find all bugs."
    > Converting leads to bugs
    > The prompt usually comes back with something to work with, and that's where he steps in. Even if the AI finds no issues, he will drill down manually and ask follow-up questions on anything that looks interesting. But never multiple issues at once: "I am only trying to find one issue at a time. And I am not trying to one-shot it. If it's valid, submit. Otherwise, repeat the workflow."
    > If that gets him nowhere, he might consult the AI:
    > Many times, if I am not going anywhere, then I ask the AI itself, like, what will you do in this case to find a bug?
    > Triage
    > Triage used to be all manual, but he has now managed to outsource a big part of it to AI. His judgment matters most when it comes to intended design, as LLMs still struggle to establish what the expected behavior is.
    > False positives
    > The biggest problem he faced was false positives. By carefully adding constraints, he cut them down to 50%. Four of them made the most difference:
    > Include a PoC: "Without a PoC, do not report anything"
    > No mocks: "Don't use mocks in PoC"
    > No isolation: "Never look at a function in isolation but at its interaction in the entire protocol"
    > Scan code history: "Check the history to know whether this is a known issue or intended design"
    > The last one surfaced his second accepted finding in our private bug bounty for Centrifuge:
    > I knew it was out of scope, but I also realized that this might not be intended. I asked AI to look at the entire history.
    > $1M report
    > The history check is also how the $1M bug unraveled:
    > I could not believe that the team itself would miss such a bug. But then I went through the history. There were a lot of changes in the history, and that's the reason they missed it. It was not vulnerable. Then they changed it and made it vulnerable.
    >
    > I thought that it is such a big bug, I should report it ASAP. But also, the report has to be decent, so I submitted the report maybe in the next 30 minutes.
    >
    > I wasn't afraid of duplicates, because it would have been fixed ASAP, as $400M could be stolen.
    >
    > When they confirmed the bug within 1 hour, I was convinced that it is not a small bug. Usually, these things don't get confirmed within 1 hour. Initially, they just confirmed the bug without confirming the impact, and they asked me, what is the impact? How much is at risk? So I prepared a better PoC and a better report.
    > When to walk away
    > His days start with chess. Around 2pm he opens his laptop and decides whether to stay. Either he continues with the same program or tries something new. It also depends on whether he's getting anywhere with that particular bounty. If there's nothing interesting, he switches.
    > If a round comes back clean, he repeats it, "usually four, five tries". The longest he went without a find on a single program was around two weeks. The judgment to stay longer was key to the $250,000 Critical in August:
    > It took 4 or 5 days. This one was a more complex bug. This was many rounds, even more than 10 rounds, I think.
    > The entire workflow visualized:
    >  
    > A note for beginners
    > If you are starting out:
    > Experiment with open-source skills from Twitter: "Start with open source skills on Twitter, look at how they are made, and experiment with different stuff. Find what works for you."
    > Expect nothing for the first year: "For someone starting today, don't start unless you can give at least 1 year to it without making any money."
    > For him, the $1M settled it at home:
    > Crypto is not perceived very well, especially in India. So when I switched from CA to crypto, there were a lot of naysayers, so this was a good response to them.
    > Work with researchers like Vivek
    > Researchers like Vivek review code at B612 Security. If you're building a lending protocol, a DEX or a stablecoin, on EVM, Solana or Cosmos, reach out for a security assessment.
    >
    > [Links in article: https://x.com/0xvivekd, https://github.com/scabench-org/hound, https://b612security.com/contact]
    
    **Links in post:** https://x.com/i/article/2130637094641102848
    


### Thread part 2 — @0xvivekd — 2026-12-10 06:06 UTC (2026-12-10 07:06 WAT)

- URL: https://x.com/0xvivekd/status/2130906986300797154
- Metrics (at fetch): bookmark 0, impression 73, like 2, quote 0, reply 0, repost 0

> @hello_sattar For bug bounties, ai only


### Thread part 3 — @0xvivekd — 2026-12-10 06:06 UTC (2026-12-10 07:06 WAT)

- URL: https://x.com/0xvivekd/status/2130907097835647240
- Metrics (at fetch): bookmark 0, impression 80, like 0, quote 0, reply 1, repost 0

> @ParthShethia25 Never done web2 stuff
>
> So no idea


---

## 2026-11-16 · Post · @windhustler Congratulations 👏


**Context — conversation root by another account:**

#### Root post — @windhustler — 2026-11-16 17:50 UTC (2026-11-16 18:50 WAT)

- URL: https://x.com/windhustler/status/2122386904771432757
- Metrics (at fetch): bookmark 4, impression 2970, like 272, quote 0, reply 77, retweet 0

> The weekend was super busy. My daughter was born on Saturday, one day before my 35th birthday! [pic.x.com/PiyfzpZdX6]

**Media:**
- media `3_2122386206713323521` (details not returned by the API)


### Post — @0xvivekd — 2026-11-16 18:27 UTC (2026-11-16 19:27 WAT)

- URL: https://x.com/0xvivekd/status/2122396275169734816
- Metrics (at fetch): bookmark 0, impression 83, like 0, quote 0, reply 0, retweet 0

> @windhustler Congratulations 👏


---

## 2026-11-12 · Post · It was a pleasure working on this private bug bounty.


### Post — @0xvivekd — 2026-11-12 14:56 UTC (2026-11-12 15:56 WAT)

- URL: https://x.com/0xvivekd/status/2120893385519313126
- Metrics (at fetch): bookmark 20, impression 1604, like 67, quote 0, reply 4, retweet 1

> It was a pleasure working on this private bug bounty.
>
> The direct communication line to the team and the fast triage made for a very positive experience https://twitter.com/b612security/status/2120884473936085043

**Links in post:** https://twitter.com/b612security/status/2120884473936085043

**Quoted post (full text):**

    #### Quoted post — @1899768709943607297 — 2026-11-12 14:20 UTC (2026-11-12 15:20 WAT)
    
    - URL: https://x.com/1899768709943607297/status/2120884473936085043
    - Metrics (at fetch): bookmark 16, impression 3967, like 36, quote 4, reply 2, retweet 11
    
    > https://x.com/i/article/2120884466843635712
    
    **Links in post:** https://x.com/i/article/2120884466843635712
    


---

## 2026-10-12 · Post · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=medi


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-10-12 16:56 UTC (2026-10-12 17:56 WAT)

- URL: https://x.com/0xvivekd/status/2109689569298051337
- Metrics (at fetch): bookmark 6, impression 3485, like 176, quote 0, reply 6, retweet 0

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=3&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=3&programType=bug-bounty


---

## 2026-10-05 · Post · I just found a confirmed bug on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=critica


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-10-05 14:28 UTC (2026-10-05 15:28 WAT)

- URL: https://x.com/0xvivekd/status/2107115801455276191
- Metrics (at fetch): bookmark 17, impression 6148, like 295, quote 0, reply 31, retweet 2

> I just found a confirmed bug on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=critical&status=confirmed&gifId=2&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=critical&status=confirmed&gifId=2&programType=bug-bounty


---

## 2026-09-09 · Post · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=medi


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-09-09 14:48 UTC (2026-09-09 15:48 WAT)

- URL: https://x.com/0xvivekd/status/2097698749468578021
- Metrics (at fetch): bookmark 19, impression 6031, like 188, quote 0, reply 12, retweet 0

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=2&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=2&programType=bug-bounty


---

## 2026-09-06 · Post · I just found a bug and got paid on @immunefi immunefitribe https://t.co/3INTEoHPQR


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-09-06 13:23 UTC (2026-09-06 14:23 WAT)

- URL: https://x.com/0xvivekd/status/2096590193931563355
- Metrics (at fetch): bookmark 23, impression 9209, like 282, quote 1, reply 23, retweet 0

> I just found a bug and got paid on @immunefi #immunefitribe https://t.co/3INTEoHPQR


---

## 2026-09-03 · Post · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=high


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-09-03 16:07 UTC (2026-09-03 17:07 WAT)

- URL: https://x.com/0xvivekd/status/2095544239220470026
- Metrics (at fetch): bookmark 10, impression 6005, like 186, quote 0, reply 9, retweet 0

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=high&status=paid&gifId=1&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=high&status=paid&gifId=1&programType=bug-bounty


---

## 2026-08-20 · Post · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=medi


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-08-20 10:42 UTC (2026-08-20 11:42 WAT)

- URL: https://x.com/0xvivekd/status/2090389092735603101
- Metrics (at fetch): bookmark 13, impression 5731, like 210, quote 0, reply 10, retweet 0

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=3&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=3&programType=bug-bounty


---

## 2026-08-17 · Post · Celebrating 6 months of submitting reports to @Polkadot (POLKADBR-40) and @SuiNetwork (SUIPR-418) on


Tags (automatic): Platform: HackenProof


### Post — @0xvivekd — 2026-08-17 13:45 UTC (2026-08-17 14:45 WAT)

- URL: https://x.com/0xvivekd/status/2089347971469160810
- Metrics (at fetch): bookmark 11, impression 7320, like 152, quote 0, reply 15, retweet 0

> Celebrating 6 months of submitting reports to @Polkadot (POLKADBR-40) and @SuiNetwork (SUIPR-418) on @HackenProof 
>
> The reports are still in review.


---

## 2026-07-27 · Post · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=crit


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-07-27 13:33 UTC (2026-07-27 14:33 WAT)

- URL: https://x.com/0xvivekd/status/2081734637991440850
- Metrics (at fetch): bookmark 18, impression 10897, like 247, quote 0, reply 22, retweet 2

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=critical&status=paid&gifId=1&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=critical&status=paid&gifId=1&programType=bug-bounty


---

## 2026-07-20 · Post · I just found a confirmed bug on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=medium&


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-07-20 17:09 UTC (2026-07-20 18:09 WAT)

- URL: https://x.com/0xvivekd/status/2079252344894832652
- Metrics (at fetch): bookmark 6, impression 6799, like 171, quote 0, reply 12, retweet 2

> I just found a confirmed bug on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=medium&status=confirmed&gifId=0&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=medium&status=confirmed&gifId=0&programType=bug-bounty


---

## 2026-07-06 · Post · I just found a bug and got paid on @immunefi immunefitribe https://t.co/3JHL9ZD6rl


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-07-06 09:45 UTC (2026-07-06 10:45 WAT)

- URL: https://x.com/0xvivekd/status/2074067260583686526
- Metrics (at fetch): bookmark 11, impression 6579, like 190, quote 0, reply 15, retweet 3

> I just found a bug and got paid on @immunefi #immunefitribe https://t.co/3JHL9ZD6rl


---

## 2026-06-12 · Post · I just found a bug and got paid on @immunefi immunefitribe https://t.co/Xw8SzV9AIW


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-06-12 14:21 UTC (2026-06-12 15:21 WAT)

- URL: https://x.com/0xvivekd/status/2065439280663818564
- Metrics (at fetch): bookmark 17, impression 10867, like 288, quote 0, reply 39, retweet 5

> I just found a bug and got paid on @immunefi #immunefitribe https://t.co/Xw8SzV9AIW


---

## 2026-06-10 · Post · I just found a confirmed bug on @immunefi immunefitribe https://t.co/xQGl0Quw6Q


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-06-10 14:21 UTC (2026-06-10 15:21 WAT)

- URL: https://x.com/0xvivekd/status/2064714461550956604
- Metrics (at fetch): bookmark 7, impression 5973, like 156, quote 0, reply 19, retweet 0

> I just found a confirmed bug on @immunefi #immunefitribe https://t.co/xQGl0Quw6Q


---

## 2026-05-20 · Thread · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=crit


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-05-20 13:41 UTC (2026-05-20 14:41 WAT)

- URL: https://x.com/0xvivekd/status/2057094389923738044
- Metrics (at fetch): bookmark 25, impression 18011, like 271, quote 1, reply 31, retweet 3

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=critical&status=paid&gifId=2&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=critical&status=paid&gifId=2&programType=bug-bounty


### Thread part 2 — @0xvivekd — 2026-06-02 13:06 UTC (2026-06-02 14:06 WAT)

- URL: https://x.com/0xvivekd/status/2061796562351845661
- Metrics (at fetch): bookmark 0, impression 131, like 0, quote 0, reply 0, retweet 0

> @Oxgraveee @immunefi Thank you bhai


---

## 2026-05-26 · Post · I just found a bug and got paid on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=medi


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-05-26 15:14 UTC (2026-05-26 16:14 WAT)

- URL: https://x.com/0xvivekd/status/2059292070846869771
- Metrics (at fetch): bookmark 16, impression 11463, like 200, quote 1, reply 16, retweet 3

> I just found a bug and got paid on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=1&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=medium&status=paid&gifId=1&programType=bug-bounty


---

## 2026-04-20 · Thread · I just found a confirmed bug on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=medium&


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-04-20 17:04 UTC (2026-04-20 18:04 WAT)

- URL: https://x.com/0xvivekd/status/2046273710471180392
- Metrics (at fetch): bookmark 4, impression 3373, like 87, quote 0, reply 5, retweet 0

> I just found a confirmed bug on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=medium&status=confirmed&gifId=0&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=medium&status=confirmed&gifId=0&programType=bug-bounty


### Thread part 2 — @0xvivekd — 2026-04-20 17:20 UTC (2026-04-20 18:20 WAT)

- URL: https://x.com/0xvivekd/status/2046277715423318450
- Metrics (at fetch): bookmark 0, impression 121, like 0, quote 0, reply 0, retweet 0

> @viveksh0062 @immunefi Thank you


### Thread part 3 — @0xvivekd — 2026-04-20 18:29 UTC (2026-04-20 19:29 WAT)

- URL: https://x.com/0xvivekd/status/2046295254027186358
- Metrics (at fetch): bookmark 1, impression 118, like 1, quote 0, reply 0, retweet 0

> @WebdevAnas @immunefi Thank you 
>
> Since June 2024


### Thread part 4 — @0xvivekd — 2026-04-20 18:30 UTC (2026-04-20 19:30 WAT)

- URL: https://x.com/0xvivekd/status/2046295340178166013
- Metrics (at fetch): bookmark 0, impression 124, like 1, quote 0, reply 0, retweet 0

> @SPY8OY @immunefi Thank you


### Thread part 5 — @0xvivekd — 2026-04-21 15:02 UTC (2026-04-21 16:02 WAT)

- URL: https://x.com/0xvivekd/status/2046605443871707147
- Metrics (at fetch): bookmark 0, impression 85, like 1, quote 0, reply 0, retweet 0

> @AifosSi @immunefi Thank you


---

## 2026-04-16 · Post · wouldn't be in bug bounties without this program.


### Post — @0xvivekd — 2026-04-16 16:46 UTC (2026-04-16 17:46 WAT)

- URL: https://x.com/0xvivekd/status/2044819782529343561
- Metrics (at fetch): bookmark 5, impression 2194, like 16, quote 0, reply 1, retweet 0

> wouldn't be in bug bounties without this program.
>
> the security lessons were expected. the psychology lessons weren't. both were priceless.
>
> Forever grateful https://twitter.com/getreconxyz/status/2044685474904617373

**Links in post:** https://twitter.com/getreconxyz/status/2044685474904617373

**Quoted post** 2044685474904617373: not readable via the API (deleted, private, or withheld).


---

## 2026-03-17 · Thread · I just found a confirmed bug on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=high&st


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-03-17 11:08 UTC (2026-03-17 12:08 WAT)

- URL: https://x.com/0xvivekd/status/2033863076022522192
- Metrics (at fetch): bookmark 2, impression 3127, like 92, quote 0, reply 10, retweet 3

> I just found a confirmed bug on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=high&status=confirmed&gifId=1&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=high&status=confirmed&gifId=1&programType=bug-bounty


### Thread part 2 — @0xvivekd — 2026-03-17 11:27 UTC (2026-03-17 12:27 WAT)

- URL: https://x.com/0xvivekd/status/2033867873215778877
- Metrics (at fetch): bookmark 0, impression 189, like 1, quote 0, reply 0, retweet 0

> @_0xkagecrypt @immunefi Thank you


### Thread part 3 — @0xvivekd — 2026-03-17 12:07 UTC (2026-03-17 13:07 WAT)

- URL: https://x.com/0xvivekd/status/2033877767587303657
- Metrics (at fetch): bookmark 0, impression 153, like 0, quote 0, reply 0, retweet 0

> @0x158_ @immunefi Thank you


### Thread part 4 — @0xvivekd — 2026-03-17 13:02 UTC (2026-03-17 14:02 WAT)

- URL: https://x.com/0xvivekd/status/2033891828144218172
- Metrics (at fetch): bookmark 0, impression 90, like 1, quote 0, reply 0, retweet 0

> @sk_ugs @immunefi Thank you


### Thread part 5 — @0xvivekd — 2026-03-17 13:35 UTC (2026-03-17 14:35 WAT)

- URL: https://x.com/0xvivekd/status/2033900108828561453
- Metrics (at fetch): bookmark 0, impression 115, like 1, quote 0, reply 0, retweet 0

> @_vielite_ @immunefi Thank you


### Thread part 6 — @0xvivekd — 2026-03-17 14:49 UTC (2026-03-17 15:49 WAT)

- URL: https://x.com/0xvivekd/status/2033918661266923717
- Metrics (at fetch): bookmark 0, impression 121, like 0, quote 0, reply 0, retweet 0

> @ivan_alexandur @immunefi Thank you


### Thread part 7 — @0xvivekd — 2026-03-17 17:51 UTC (2026-03-17 18:51 WAT)

- URL: https://x.com/0xvivekd/status/2033964343868723397
- Metrics (at fetch): bookmark 0, impression 68, like 1, quote 0, reply 0, retweet 0

> @SPY8OY @immunefi Thank you


---

## 2026-03-04 · Thread · I just found a confirmed bug on @immunefi immunefitribe https://immunefi.com/s/ss/?severity=critica


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2026-03-04 17:30 UTC (2026-03-04 18:30 WAT)

- URL: https://x.com/0xvivekd/status/2029248246141600084
- Metrics (at fetch): bookmark 10, impression 4274, like 122, quote 0, reply 11, retweet 0

> I just found a confirmed bug on @immunefi #immunefitribe https://immunefi.com/s/ss/?severity=critical&status=confirmed&gifId=0&programType=bug-bounty

**Links in post:** https://immunefi.com/s/ss/?severity=critical&status=confirmed&gifId=0&programType=bug-bounty


### Thread part 2 — @0xvivekd — 2026-03-05 05:02 UTC (2026-03-05 06:02 WAT)

- URL: https://x.com/0xvivekd/status/2029422185782432117
- Metrics (at fetch): bookmark 0, impression 89, like 1, quote 0, reply 0, retweet 0

> @Parth0x108 @immunefi Thank you


### Thread part 3 — @0xvivekd — 2026-03-05 05:02 UTC (2026-03-05 06:02 WAT)

- URL: https://x.com/0xvivekd/status/2029422230497837530
- Metrics (at fetch): bookmark 0, impression 87, like 0, quote 0, reply 0, retweet 0

> @0x158_ @immunefi Thank you


### Thread part 4 — @0xvivekd — 2026-03-05 05:02 UTC (2026-03-05 06:02 WAT)

- URL: https://x.com/0xvivekd/status/2029422273032274226
- Metrics (at fetch): bookmark 0, impression 72, like 1, quote 0, reply 0, retweet 0

> @JB_Xponential @immunefi Thank you


### Thread part 5 — @0xvivekd — 2026-03-05 06:06 UTC (2026-03-05 07:06 WAT)

- URL: https://x.com/0xvivekd/status/2029438388378714541
- Metrics (at fetch): bookmark 0, impression 77, like 1, quote 0, reply 0, retweet 0

> @AdityaK0010 @immunefi Thank you


### Thread part 6 — @0xvivekd — 2026-03-05 06:58 UTC (2026-03-05 07:58 WAT)

- URL: https://x.com/0xvivekd/status/2029451400682635286
- Metrics (at fetch): bookmark 0, impression 73, like 0, quote 0, reply 0, retweet 0

> @viveksh0062 @immunefi Thank you


---

## 2026-03-02 · Post · Great writeup @ivan_alexandur https://twitter.com/ivan_alexandur/status/2028255795335528895


### Post — @0xvivekd — 2026-03-02 10:04 UTC (2026-03-02 11:04 WAT)

- URL: https://x.com/0xvivekd/status/2028411153085583777
- Metrics (at fetch): bookmark 10, impression 1317, like 5, quote 0, reply 1, retweet 0

> Great writeup @ivan_alexandur https://twitter.com/ivan_alexandur/status/2028255795335528895

**Links in post:** https://twitter.com/ivan_alexandur/status/2028255795335528895

**Quoted post** 2028255795335528895: not readable via the API (deleted, private, or withheld).


---

## 2025-11-13 · Post · I just received 550 Hunt Points on @immunefi! immunefitribe https://t.co/xgWOrtottM


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2025-11-13 17:06 UTC (2025-11-13 18:06 WAT)

- URL: https://x.com/0xvivekd/status/1989017003517178241
- Metrics (at fetch): bookmark 1, impression 2704, like 19, quote 0, reply 1, retweet 1

> I just received 550 Hunt Points on @immunefi! #immunefitribe https://t.co/xgWOrtottM


---

## 2025-11-11 · Post · I just found a confirmed bug on @immunefi immunefitribe https://t.co/bXr16TKhvz


Tags (automatic): Platform: Immunefi


### Post — @0xvivekd — 2025-11-11 10:51 UTC (2025-11-11 11:51 WAT)

- URL: https://x.com/0xvivekd/status/1988197968122699889
- Metrics (at fetch): bookmark 1, impression 1667, like 5, quote 1, reply 0, retweet 1

> I just found a confirmed bug on @immunefi #immunefitribe https://t.co/bXr16TKhvz
