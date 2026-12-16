# Bug Bounty Isn’t Always Fair

- **Source URL:** https://medium.com/@ph4nt0mbyt3/bug-bounty-isnt-always-fair-a-researcher-s-perspective-be0a62b9f0eb?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241223191217/https://medium.com/@ph4nt0mbyt3/bug-bounty-isnt-always-fair-a-researcher-s-perspective-be0a62b9f0eb
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8263 (id 8263)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Isn’t Always Fair: A Researcher’s Perspective

Bug bounty programs are often portrayed as a perfect partnership: researchers identify vulnerabilities, companies patch the issues, and everyone benefits. As someone who has discovered high flaws in major organizations, I too believed in this vision. But in reality, it’s not always as straightforward.

Despite my efforts to work ethically and collaborate directly with companies to strengthen their security, I’ve encountered situations where my work was undervalued, miscategorized, or even ignored. That said, this isn’t a complaint. I’m not here to demonize the concept of bug bounties or paint companies as villains — they provide a vital service, and they’ve allowed me to make a significant income. But like many other researchers, I’ve encountered challenges that can sometimes make the process feel less than ideal… Knowing the ins and outs of these organizations keeps me going — it’s what motivates me to keep hunting, even when I hit roadblocks or face devaluation of my findings.

**The Reality:**

Unfortunately, this idealized version doesn’t always match the reality of how bug bounty programs operate. Many programs lack clear, consistent guidelines for what constitutes a “valid” report, leaving researchers at the mercy of subjective decision-making. Issues that should be treated with urgency are often downgraded or even dismissed. Severity assessments are sometimes based more on cost-saving measures than actual technical merit, which leads to significant vulnerabilities being classified as “low priority” — and researchers left frustrated by the lack of meaningful feedback.

Take, for example, the **ZenDesk fiasco**, where a critical security issue was reported, but the response was frustratingly inadequate. In this case, the program seemed to miss the essential technical details and focused only on surface-level aspects of the submission. It’s an example of how some companies seem to either lack understanding of the fundamentals of security or simply fail to fully engage with the technical risks involved. The lack of a proper evaluation process and failure to address significant vulnerabilities leaves a lot to be desired in terms of the effectiveness of these programs.

**Emotional Fact:**

We can’t ignore the emotional toll that these imperfections can take on researchers. When you pour hours of effort into identifying critical vulnerabilities, only for them to be undervalued or disregarded, it can be frustrating. It’s hard not to let these setbacks affect you emotionally, especially when you’re working to improve security in an environment that sometimes doesn’t fully recognize the true impact of your work.

Most of the time, things go smoothly, and sometimes, no one is really to blame. For instance, there was a case where I was given a week to escalate a vulnerability in BigQuery. I had already managed to enumerate tables and columns, and was given this time to assess its potential impact. Two days later, the database error disappeared — someone had likely disabled debug mode or made a similar change, without modifying the code itself. As a result, no payout was necessary.

The reality is that sometimes a fix is made in response to another report, but it doesn’t change the fact that it looks unprofessional when you’re given a week to escalate, only for the vulnerability to magically disappear without any explanation. Or take the time I discovered a vulnerability within the primary scope of a major public program, only for it to be downgraded to a lower-paying scope and marked as “Low” severity. This was a flaw that clearly impacted the internal team, compromised functionality, allowed for identity impersonation, and potentially removed playlists from the platform — risks that could even financially harm artists. There are so many possible consequences.

At the end of the day, it’s all about expectations. If you report a vulnerability with the expectation of receiving something in return, you’ll likely find yourself disappointed when that doesn’t happen.

# How to Avoid Disappointment in Bug Bounty

The key is simple: **report and forget.** If you believe someone misunderstood your report, try to present logical facts to convince them. If they don’t agree, that’s fine — move on to your next five vulnerabilities in triage. Don’t rely on a single vulnerability to define your success. Avoid creating high expectations, because it’s not just about that one bug.

Here’s the thing: If you report something critical and think, “I’m going to make $7,000 from this!” only to find out the next day that it’s marked as a duplicate or downgraded to “High” with half the payout, it’s going to be a tough pill to swallow. **Experienced bug hunters know the real secret** — just report more, and focus on consistency. Don’t get stuck on one bug.

For beginners, it’s especially tough to manage expectations. It’s easy to get attached to a vulnerability and imagine the payout, especially in countries where exchange rates make bug bounty payouts feel huge. But in the U.S., many people would argue they can earn more with a good job than from bug hunting. And yet, the international perspective means bug bounty programs are often more lucrative for those in lower-cost countries. It benefits everyone — companies get affordable talent, and hunters earn in their local currency.

So, here’s how to avoid frustration: When you find a vulnerability and think, “This will probably get duplicated — too easy,” don’t dwell on it. Forget about it, and move on to deeper bugs. In the worst case, you get a duplicate but also find another vulnerability to report. In the best case, you get paid for two bugs. **Always assume that any vulnerability you report might not result in a favorable outcome** — it’s part of the game.

At the beginning, I reported a CloudFlare bypass vulnerability to a bank, thinking I’d get paid, and that was when I first experienced real frustration. A few days later, I discovered a severe vulnerability in a public program — MFA bypass/Account Takeover — but it had been duplicated for 5 months! After that, I was *done*… imagine the frustration.

Then I got three more duplicates in a row! It lit a fire inside me, and soon after, I found two vulnerabilities, one severe, and that month, I felt on top of the world. But then, as always, it happened again — problems kept coming in this field. Not everything is perfect.

The moral of the story: your emotions make a huge difference, if not *the* biggest difference. It applies to everything in life. A dedicated and persistent person who truly understands one vulnerability can achieve more than someone who knows many but lacks self-belief. Believe me, you breathe like everyone else on this earth, and you will die like all of us. If you believe, you can — and you will.

I hope this message helps someone realize they’re not alone. It’s all part of the game. Best of luck and happy hunting!
