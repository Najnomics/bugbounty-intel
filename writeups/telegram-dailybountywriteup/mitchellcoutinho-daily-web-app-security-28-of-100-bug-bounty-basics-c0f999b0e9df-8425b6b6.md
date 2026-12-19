# Daily Web App Security | 28 of 100 | Bug bounty basics

- **Source URL:** https://medium.com/@mitchellcoutinho/daily-web-app-security-28-of-100-bug-bounty-basics-c0f999b0e9df?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221117064328/https://medium.com/@mitchellcoutinho/daily-web-app-security-28-of-100-bug-bounty-basics-c0f999b0e9df
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/839 (id 839)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Daily Web App Security | 28 of 100 | Bug bounty basics

In the previous articles, we learned all about the public key infrastructure. In today’s article, we’re looking at bug bounties.

This article marks my 4th week of writing about web app security. To celebrate, I’ve chosen what I consider to be a festive topic: bug bounties!

How are bug bounties festive, you ask? Writing about vulnerabilities and security all day tends to create a rather gloomy atmosphere. It’s all about being on guard against malicious actors and having to deal with security issues.

But not all hackers have evil intentions. In fact, many of them help secure the internet. They revel in the opportunity to find vulnerabilities, and get rewarded for helping improve companies’ security. In today’s topic, hacking is a win-win for everybody!

# Part 28 | bug bounties

Several years ago, a project that I was working on narrowly avoided a serious vulnerability getting released to production. Luckily it was caught in the nick of time.

As a result, everyone involved in the project got a few extra security classes and a presentation from a white-hat hacker. He talked about bug bounties and encouraged us to get involved.

Interestingly, almost none of my colleagues had heard of bug bounties before. And the few that had, showed little interest in actually engaging with them. It just doesn’t appear to be a thing the average web developer spends a lot of time on.

I get it, of course. We already have a lot on our plates and we cant donate our time to bug hunts for other companies. But I also think it’s a missed opportunity. Reading about discovered bugs and hunting for a few yourself can teach you so much about security and how to build secure software for your customers! More importantly, it gamifies something that is otherwise perceived as dull: security. It adds dopamine into the mix and makes it fun, engaging and even financially rewarding.

Today, I’d like to light a wick inside of you by introducing you to bug bounties.

# Bug bounty programs

Bug bounties are deals that are offered by organizations. They offer compensation and/or fame in reward for information about 0-day vulnerabilities.

For organizations, it’s a way to be alerted of security issues in their solutions before the public is made aware of them. It’s also a very economically attractive way to bolster penetration testing. Only if a vulnerability is found does an organization pay a reward. All the time that researchers spend without finding anything can be considered free labor.

If you are part of an organization that is interested in offering bug bounties, you may want to look into the standard ISO/IEC 29147:2018. It offers guidelines on receiving and handling bug reports, as well as information on terminology, techniques, policy and considerations.

If you are interested in starting up a bug bounty program, you should be ready to support the following process:

1. Discovery. Researchers investigate and discover vulnerabilities. They may seek communications during this time and they expect you to have a clear policy and outline of the scope of bugs and systems for which rewards are given.
2. Reporting. A reporter, usually the researcher in question, submits a report. You should have a secure channel for communication ready, such as a web form or email bolstered with encryption. You should also have a security team ready to analyze the report.
3. Validation & triage. You will want to apply a scoring system such as CVSS to score vulnerabilities and attribute resources to solving found bugs. Be mindful that you are on a timer. Vulnerabilities often have implications for users of your software. As a result, security researchers have a responsibility to disclose found vulnerabilities to the public, even if you don’t mitigate the issue. If you don’t have a proper response ready, you may find that your vulnerabilities are disclosed while your application is still vulnerable.
4. Remediation. You will isolate and fix the problem. This can include temporary workarounds while you figure out a more thorough solution.
5. Public awareness. You should consider if you should disclose information, what to disclose, who to disclose it to, how to disclose it and where that information might end up after disclosure. In most cases, since the attack surface is public, your disclosures tend to be relevant for the general public.
6. Promote deployment. If rolling out your fix requires involvement of other parties (such as releasing a new version of an app, where the user still has to install that new version), be sure to communicate the urgency of the fix or otherwise notify the involved parties.

# Getting started as a white-hat hacker

If you have technical knowledge related to security, especially regarding websites, then you could leverage that knowledge to make the world a better place and earn some money in the process.

Popular websites that list bug bounties include [hackerOne](https://www.hackerone.com/) and [intigrity](https://www.intigriti.com/).

Each bounty will come with specific instructions and details regarding the aspects of the solution and the vulnerability types that are in scope for a reward. You should take your time to understand this scope and how it relates to your skill sets.

For instance, before you apply automated tools that scan for vulnerabilities and that stress the target’s server, you will want to make sure their policy doesn’t disallow such scans.

Also try to be mindful that the point is to help strengthen security by proving issues exist, not by actually breaking things. If you’re not sure whether you’re allowed to perform a certain step to prove a vulnerability, you should always reach out to the target’s security team and ask. Playing with security is like playing with fire. It requires a certain amount of responsibility and discipline.

# Bug bounty report

Once you’ve found a bug and are ready to disclose it, you will want to communicate it to the vulnerable party in the form of a report. There is no specific format that you should follow, but [hackerone provides some tips](https://docs.hackerone.com/hackers/quality-reports.html).

In many ways, these reports are like simplified penetration testing reports. They usually include an outline of the impacted aspects, a means of reproduction (preferable with a proof of concept in the form of images or video), an assessment of the impact and potentially remediation steps.

If you report your findings using hackerone, you will be using a form that forces you to use the correct format.

# Be patient

Bug bounties have clear rules regarding responsible disclosure and timelines. If an organization can’t meet their self-imposed deadline, extend them some leeway rather than posting your findings to your blog immediately. This will improve your standing and rewards companies for working with hackers such as yourself.

You can still brag about how you graciously extended the remediation period when you finally do post to your blog.

# Daily tip:

Interested in learning about bug bounties? Go ahead and visit one of the many websites. A good starting point is hackerone.

Have time to read more? In the next article, we talk about dealing with secrets in your codebase.
