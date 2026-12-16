# “ part 2 Beginner’s Bug Bounty Methodology

- **Source URL:** https://medium.com/@mahdisalhi0500/part-2-beginners-bug-bounty-methodology-a-journey-from-writeups-to-real-world-application-5d62f79e039f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261015081709/https://medium.com/@mahdisalhi0500/part-2-beginners-bug-bounty-methodology-a-journey-from-writeups-to-real-world-application-5d62f79e039f
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7294 (id 7294)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# “ part 2 Beginner’s Bug Bounty Methodology: A Journey from Writeups to Real-World Application”

## **{إِنَّ اللَّهَ وَمَلائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ يَا أَيُّهَا الَّذِينَ آمَنُوا صَلُّوا عَلَيْهِ وَسَلِّمُوا تَسْلِيمًا}**

Salam alaykum hunters! 🕷🕸 I hope you’re doing well. This is part 2 of the journey where I’ll share my methodology for finding bugs. In part 1, I introduced the basic sites and tools that every hunter should use to get started. Today, I’ll show you how to find vulnerabilities like XSS, SQLi, and more (with tools and tips). I hope this will be helpful!

That was the division in the hacking world: There were people who were exploring it and the people who were trying to make money from it. And, generally, you stayed away from anyone who was trying to make money from it.

Jeff Moss


ENJOY THE JORNY AND MONEY WILL COMING TO YOU


You should prioritize learning. Trust me, money is just the result of doing good work. Keep this concept in mind:

- 70% of the time, test your knowledge on real targets
- 30% of the time, focus on learning
Balance these two things and you’ll see the results. I’m not saying money isn’t important — I’m learning and working to earn money for a better future. But if you make it your highest priority, you’ll find it hard to improve yourself.

I’ll be creating write-ups for people who want to earn some quick money (those who already have good knowledge and are looking for platforms with low competition, unlike the big platforms like HackerOne and Bugcrowd).

## **tips and tools :**

**CustomBsqli**: It’s faster than basic tools like SQLMap. It identifies and exploits blind SQL injection vulnerabilities in web applications.

**Testing Site** : [https://t.me/lostsec/1328](https://www.vbu.ac.in/department?dept=)

**http://www.dgrsantiago.gov.ar/wp-admin/admin-ajax.php?action=window&callback=**

## Get CaptinSHArky(Mahdi🇹🇳)’s stories in your inbox

Join Medium for free to get updates from this writer.

**Step-by-Step Tutorial**: [Watch the video](https://www.youtube.com/watch?v=eqqYL5Q2VyE)

[**Lostxlso**](https://github.com/coffinsp/lostools): A multi-vulnerability scanner, excellent for finding SQLi, XSS, LFi, Open Redirect, and more.

**FFUF**: You can use the default tool, but for unique results, check out the great tool from [SirBugs/bugsffuf](https://github.com/SirBugs/bugsffuf). Look into the help documentation for additional points.

**Web labs for FFUF and more**:

- [FFUF.me](http://ffuf.me) — Great for beginners
- [HackXpert Labs](https://labs.hackxpert.com) — Enjoy! ✍(◔◡◔)

**FUZZING CMS TIP : i got this tip from https://t.me/a7madn1 ←**

**my collction wordlist CMS :** Check out my collection of CMS wordlists here: [Captain Sharky’s WordList Collection](https://github.com/LUKE0101010/CaptinSHarkyWorldLiST). I’ll be adding more of my recon wordlists from various bug hunters.

**Tip from Coffin**:

Try this amazing FFUF oneliner that I mostly use to bypass WAFs for refined results, especially for information disclosure bugs. Use any wordlist:

`ffuf -w seclists/Discovery/Web-Content/directory-list-2.3-big.txt -u https://example.com/FUZZ -fc 400,401,402,403,404,429,500,501,502,503 -recursion -recursion-depth 2 -e .html,.php,.txt,.pdf,.js,.css,.zip,.bak,.old,.log,.json,.xml,.config,.env,.asp,.aspx,.jsp,.gz,.tar,.sql,.db -ac -c -H "User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:91.0) Gecko/20100101 Firefox/91.0" -H "X-Forwarded-For: 127.0.0.1" -H "X-Originating-IP: 127.0.0.1" -H "X-Forwarded-Host: localhost" -t 100 -r -o results.json`
**CORS :** If you’re not familiar with this bug, watch these videos:

[Understanding CORS](https://www.youtube.com/watch?v=BTrmUjNbwUY)

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —

(Just to be clear, I haven’t earned any bounties yet, but like you, I’m learning, trying, and reading write-ups. Insha’Allah, we’ll find bugs soon. It’s still early — just focus on improving yourself and the money will come. That’s why when I share tools or tips, I always mention where I got them, so you can add those sources to your lists too.)

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —
