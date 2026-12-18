# How to Write a Killer Bug Bounty Report

- **Source URL:** https://medium.com/@mindhackdiva/how-to-write-a-killer-bug-bounty-report-c5ee71e2ab90?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230330123713/https://medium.com/@mindhackdiva/how-to-write-a-killer-bug-bounty-report-c5ee71e2ab90
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2179 (id 2179)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔹How to Write a Killer Bug Bounty Report🔹

*Bug bounty reports are your ticket to either top ranks on a platform or the lowest level of humiliation. Good bug bounty reports lead to good relationships with the bug bounty team and better payouts eventually. If the vulnerability report indicates the following signs then your report is indeed a good report. Read on to find out how to produce a winning bug report that will place you in top ranks.*

The following signs should be included in a bug bounty report if it is to qualify as a ‘good report,’ and in doing so can garner you the following:

🔹Faster response time from the security team responding to your request

🔹Better reputation and relationships with the security team

🔹Higher chances of getting a bigger bounty

# 🔹Some General Rules

🔹When making a submission, try to use **markdown** to make the submission more clearer. (Take a look at [the markdown guide](https://simplemde.com/markdown-guide) to get you started) A clean report is easier to triage and more pleasant to read for both the company and triage team.

🔹Be **polite!** When you have troubles with a certain submission you can request support via the “Request support” button in the submission. Or if you have scope questions via the “Ask scope question” button in the program description.

🔹**Patience is a virtue**, you are probably not the only one waiting for an update or get your report triaged.

🔹Before submitting or even before starting to search for vulnerabilities **read the program scope section**! You can save yourself and the triage team a lot of time.

# 🔹What Makes a Good or Bad Bounty Report?

🔹**DO:**

🔹Provide an easy-to-follow, step-by-step methodology for reproducing the issue

🔹Contain a simple proof of concept or attack vector

🔹Are checked for grammatical errors and bad spelling

🔹Contain a private video link, screenshots, or other visual evidence hosted on a website like YouTube, Dropbox, etc.

🔹Offer a compelling exploitation or proof of concept scenario to outline the potential impact of the issue

🔹**DON’T:**

🔹Have proof of concepts that are copied directly from websites, or are pages-long output from a scanning tool

🔹Include unnecessary or gratuitous details

🔹Reference issues that are copied and pasted from other bug bounty websites

🔹Are written in a rude, demanding, demeaning, or condescending tone of voice

🔹Contain a public video link, poor quality video/photos that make it difficult to follow what is happening, or are hosted on a non-reputable website

🔹Make unreasonable claims about the impact of the security issue

# 🔹Prerequisites of Writing a Bug Bounty Report

Even if you have identified a highly critical vulnerability in the application of a bug bounty program, if the vulnerability report is **not clearly written and explained, there are chances that the vulnerability may be rejected by the program.** Before writing a bug bounty report, it is crucial that you identify the nature of the program.

# 🔹Referring to the Policy of the Program

Reading **the scope** of the bug bounty is probably **the most important thing you should do** before even looking at the program’s website. It will be really frustrating when you spend a week looking for vulnerabilities in a bug bounty program only to find out that the domain that you tested is not included in the scope. The conventional scope of a bug bounty program contains the following bits of information:

🔹Mission statement

🔹Participating services

🔹Excluded domains

🔹Rewards and qualifications

🔹Eligibility for participation

🔹Conduct guidelines

🔹Non-qualifying vulnerabilities

🔹Commitment to researchers

# 🔹Mission Statement

The mission statement of a program is its foreword and explains the reason for the company for starting the bug bounty program. It explains the mission that the company has behind starting the program and the collective outcome that the program vendors want to achieve out of running this program. The following is an example of a mission statement:

*“At 1337 Cybersecurity, trust is our #1 value and we take the protection of our customers’ data very seriously. As a result, we encourage responsible reporting of any vulnerabilities that may be found on our site or applications.*

*1337 Cybersecurity is committed to working with security researchers to verify and address any potential vulnerabilities that are reported to us. If you want to help us make our products safer with the possibility of a reward in the process … you are in the right place.”*

# 🔹Participating Services

The participating services section in the bug bounty policy of a program includes a detailed list of the included domains that are in the scope of testing. This is **a very explicit section and one of the most important sections in a bug bounty program and should be analyzed very carefully.** Typically, the domains that are listed in a program are written as 𝚝𝚎𝚜𝚝𝚒𝚗𝚐𝚜𝚒𝚝𝚎.𝚌𝚘𝚖 and if the subdomains are also included, the details are in \*.𝚝𝚎𝚜𝚝𝚒𝚗𝚐𝚜𝚒𝚝𝚎.𝚌𝚘𝚖. The longer the list of subdomains in this section, the more chances there are of finding a vulnerability in the program. Another thing to keep in mind is to keep a close eye on this section as programs frequently update this section of the policy to include new targets and domains. Bug bounty programs are generally *first come, first served.* If the bug bounty program updates its scope and you are the first one to know about itk it is highly likely that you will find a number of critical vulnerabilities in that domain; however, with that being said, it is advised that you test each domain thoroughly with full concentration to look into critical vulnerabilities.

# 🔹Excluded Domains

This section is also important to look at as it contains the details about those domains that it is prohibited to test. Sometimes bug bounty programs deploy their applications on test servers and mention their original websites in the excluded domains section so as to prevent unwanted data traffic and server downtime.

**Excluded domains are out of the scope of testing and result in repercussions when tested and reported. It is strongly advised to look for the excluded domains section and review it before testing the applications.**

# 🔹Reward and Qualifications

This section outlines the expected rewards with respect to the vulnerabilities in a tabular form. The sections contain the category of the vulnerabilities and the reward for core applications and non-core applications. The payout ranges are listed in this section to give an idea to the researcher of what to expect in regards to which vulnerability.

This is to notify the researchers what to expect from a vulnerability and the shows the vulnerabilities that are rewarded higher than others. Setting this benchmark allows the program owners to justify their rewards after they have resolved a vulnerability and it reduces the chances of debate in the process.

# 🔹Eligibility for Participation

This section contains legal information about the participants and their eligibility for participation in the program. This section details the criteria of eligibility in the program, which includes the age, the method of reporting, the geographical location of the participation of the researcher, and so on. It is used to maintain a procedural manner so that the program is compliant with domestic laws as well as the reporter’s country of origin.

# 🔹Conduct Guidelines

This section gives details about what a researcher should specifically **never do when finding vulnerabilities in the program.** It is a notification paragraph, stating that while the disclosure of vulnerabilities is highly appreciated, there are certain things that the researchers **should not do, such as:**

🔹Disclose any vulnerabilities or suspected vulnerabilities discovered to any other person

🔹Disclose the contents of any submission to the program

🔹Access private information of any person stored on a program’s product

🔹Access sensitive information

🔹Perform actions that may negatively affect the program’s users

🔹Conduct any kind of physical attack on the organization’s personnel, property, or data centers

🔹Socially engineer any employee or contractor

🔹Conduct vulnerability testing of participating services using anything other than test accounts

🔹Violate any laws or breach any agreements in order to discover vulnerabilities

# 🔹Non-Qualifying Vulnerabilities

This section lists all of the vulnerabilities that are explicitly out of scope. It lists the vulnerabilities that have been reported before or are not considered as critical enough to be reported. This is usually a long list of vulnerabilities that include commonly reported issues, such as:

🔹Bugs in content/services that are not owned/operated by the program

🔹Vulnerabilities affecting users of unsupported browsers

🔹Subdomain takeovers for out-of-scope domains

🔹Self-XSS or XSS bugs requiring an unlikely amount of user interaction

🔹CSRF on forms that are available to anonymous users

🔹**Clickjacking** that is, user interface hijacking on static pages

🔹Error messages

🔹HTTP 404 codes/pages or other HTTP non-200 code/pages

🔹Fingerprinting banner disclosure-public information disclosure

🔹Disclosure of known public files or directories+

🔹Scripting or other automation and brute-forcing of intended functionalities

🔹Presence of application or web browser “autocomplete” or “save password”

🔹Lack of secure and HttpOnly cookie flags

🔹HTTPS mixed content

🔹Missing HTTP security headers, specifically-Strict-Transport-Security, X-Frame-Options, X-XSS-Protection, X-Content-Type-Options, and Content-Security-Policy

# 🔹Commitment to Researchers

This area is where the program vendors show how they will respond to researcher reports. This shows how much a program is open to accepting vulnerabilities and how much they value the researcher’s feedback on their products. Generally, the program demonstrates a commitment to researchers by stipulating that they will do the following:

🔹Respond in a timely manner, acknowledging receipt of your vulnerability report

🔹Provide an ETA for considering the vulnerability report

🔹Investigate and consider the vulnerability report for eligibility under their bug bounty program within 30 days of submission

🔹Notify the researcher when the vulnerability has been fixed

# 🔹Salient Features of a Bug Bounty Report

Every bug bounty report is different in terms of its technical details, but every report has some features, formats, and aspects that are common and generic, which provide extra insights on the vulnerability that was identified. The following are some pointers that you can take into account while writing your bug bounty reports.

# 🔹Clarity

The report should be clear and should not misguide the reader into thinking that the researcher is being pushy. The following is an example of a report that sounds unclear:

*“I would like to report a very critical using which you can takeover user accounts and should be fixed ASAP.”*

However, a clear description may contain the following sentence:

*“This report contains technical details about a vulnerability in the password reset function which can allow users to take over accounts.”*

# 🔹Depth

The program owner who is reading your report knows about your vulnerability as much as you and your report describes it. The report should **focus deeply on the technical aspects of the vulnerability and not brag about them here and there.** This shows the program owner that you are not just beating around the bush, but are clearly trying to help them out with their security.

# 🔹Estimation

The report should instantly allow the program owner to determine the bounty amount without any speculative considerations. This can only happen if the researcher who has found the vulnerability has done justice to the vulnerability and not just talked about stuff in the air.

# 🔹Respect

**This is probably one of the most important features in the report: being respectful to the program vendors and owners.** I have seen in the past, several reports by researchers, that despite being good reports, were disrespectful in correspondence and this resulted in issues among the program owners and the researchers. Showing respect gives a positive vibe to your program owners and they know that you are not deceiving them.

# 🔹Format of a Bug Bounty Report

Based on my experience with bug bounties and pentest platforms, I have learned that a well-written report will make a major difference to your success. Over the years, I have developed a clear understanding of how to report flaws in a program, and which flaws to report. This has led me to formulate a format for reporting, but this format is not universal and it may vary from person to person and case to case. But, it is something that you can adopt for clear reporting.

# 🔹Writing the Title of a Report

The report title is the first thing that the program owner looks at and notices about your report. The report title should be explicit and to the point. If the report title has emotional involvement to it, it is often not considered as a positive factor by the program owners. The title is the first impression about your report that the program owners get and it is what shows the level of maturity of the reporter and their experience. A straightforward title should be the starting point of your report. The following are a few examples of bad report titles:

🔹Urgent! SQL injection found

🔹Attention! Critical vulnerability

🔹Very critical account takeover flaw

The following are some examples of to how you can craft your title better:

🔹Union-based SQL injection in developer’s portal

🔹Hostile subdomain takeover in 𝚊𝚍𝚖𝚒𝚗.𝚡𝚢𝚣.𝚌𝚘𝚖

🔹Account takeover using password reset token

# 🔹Writing the Description of a Report

The second part of the report is the description. A description must be precise, clear, and to the point. Program owners want to have direct engagement with any text so they do not have to read much and can pick out the salient points easily. The description should not be something generic; it should be environmental and scenario-specific. This allows report readers to relate to the reports closely rather than thinking of them as generic.

Describing a vulnerability is not an easy task for a reporter; however, a method to describe a flaw in a *to-the-point* and a clear way is to provide links for issues that can help program owners understand, identify, and resolve the issues in a report. The reference links can be taken from technical resources, such as stack overflow, the **Open Web Application Security Project (OWASP)**, and so on. It is not advised to copy and paste links and descriptions from automated tools and online sites. This gives a very bad impression about the reporter and shows that they did not have time to even write their own general report.

An example of a good description would be similar to the following one:

*“Your web authentication endpoint, https://1337cybersecurity.com/getone (POST), currently protects against credentials brute-force attacks only by requests rate-limiting based on IP. It was found that if an attacker sends login requests faster than every 4 seconds from the same IP address, it would get blocked. This still allows an attacker to make the following number of guesses from one single system. 15/minute, 900/hour, 21,600/day or 648,000/month. No additional protection mechanisms such as Captcha (pre-auth) or account lockout requiring additional email/phone verification (pre- or post-auth) were identified at any time. This allows for brute-force of credentials, for example, based on breached clear-text password databases of which there are many publicly available https://wiki.skullsecurity.org/Passwords.”*

An example of a bad description would be something like the following:

*“As you know 1337cybersecurity allows us to add payout method. On selecting paypal we are asked to add paypal email id. On saving new email id. A 1337cybersecurity account holder (e.g., account from which payout method was changed) gets a notification email saying that “The payout method was changed from current\_user@testmail.com” to New\_user@testmail.com.”*

# 🔹Writing the Proof of Concept (PoC) of a Report

Without the proof of concept replication steps, there is no way that the team can recreate the scenario that you just created, so it is important that you list down the steps exactly as you replicated the vulnerability. You should always treat the program owners as a newbie when explaining the proof of concept to them. This way, you can list down all of the steps in a hierarchical manner. Having simple, easy-to-follow, step-by-step instructions will help those triaging your issue to confirm its validity at the earliest opportunity. For instance, if I identified an XSS vulnerability, here is what the replication steps would look like:

1. Go to the following \[URL\].
2. Log in using your username and password (you need an account to do this).
3. On the search box at the top-right, insert the following information:
\<𝚜𝚌𝚛𝚒𝚙𝚝> 𝚊𝚕𝚎𝚛𝚝 (𝚍𝚘𝚌𝚞𝚖𝚎𝚗𝚝.𝚍𝚘𝚖𝚊𝚒𝚗) ; \</𝚜𝚌𝚛𝚒𝚙𝚝>
4. Click the **Lookup** button.
5. You’ll see a JavaScript popup box showing your domain.

The addition of screenshots as well as videos can greatly help the program owners to understand the vulnerability. Visual aids are always appreciated by the team. If the team is busy reviewing hundreds of reports in a day, it is possible that they may not even go through your report.

To give the program owner an idea about the severity of the flaw you found, you can show them how a malicious attacker could exploit the vulnerability you identified. You can describe a possible scenario and how and what the organization (and its clients) could lose by exploiting the flaw.

# 🔹Writing Exploitability of a Report

You, as a researcher, need to show the team how likely it is that this vulnerability can pose a significant threat and describe its possible impact. If the exploitation of the vulnerability that you have identified is easy and straightforward, it may be rewarded with a relatively higher bounty, but, however, the opposite is also true. If the report contains at least one real-world attack scenario showing that the vulnerability poses a significant threat, the report’s value increases.

Here’s an example:

𝚃𝚘 𝚎𝚡𝚙𝚕𝚘𝚒𝚝 𝚝𝚑𝚒𝚜 𝚟𝚞𝚕𝚗𝚎𝚛𝚊𝚋𝚒𝚕𝚒𝚝𝚢, 𝚊𝚗 𝚊𝚝𝚝𝚊𝚌𝚔𝚎𝚛 𝚠𝚘𝚞𝚕𝚍 𝚗𝚎𝚎𝚍 𝚝𝚘 𝚌𝚛𝚎𝚊𝚝𝚎 𝚊𝚗𝚍 𝚎𝚍𝚒𝚝 𝚊 𝚙𝚛𝚘𝚏𝚒𝚕𝚎 𝚝𝚘 𝚌𝚘𝚗𝚝𝚊𝚒𝚗 𝚝𝚑𝚎 𝚇𝚂𝚂 𝚙𝚊𝚢𝚕𝚘𝚊𝚍. 𝚃𝚑𝚎𝚗, 𝚝𝚑𝚎 𝚊𝚝𝚝𝚊𝚌𝚔𝚎𝚛 𝚠𝚘𝚞𝚕𝚍 𝚗𝚎𝚎𝚍 𝚝𝚘 𝚌𝚘𝚗𝚟𝚗𝚌𝚎 𝚝𝚑𝚎 𝚟𝚒𝚌𝚝𝚒𝚖 𝚒𝚗𝚝𝚘 𝚟𝚒𝚜𝚒𝚝𝚒𝚗𝚐 𝚝𝚑𝚎𝚒𝚛 𝚙𝚛𝚘𝚏𝚒𝚕𝚎 𝚏𝚘𝚛 𝚝𝚑𝚎 𝚇𝚂𝚂 𝚝𝚘 𝚏𝚒𝚛𝚎. 𝚃𝚑𝚒𝚜 𝚌𝚘𝚞𝚕𝚍 𝚋𝚎 𝚍𝚘𝚗𝚎 𝚋𝚢 𝚌𝚑𝚊𝚗𝚌𝚎 (𝚜𝚘𝚖𝚎𝚘𝚗𝚎 𝚗𝚊𝚟𝚒𝚐𝚊𝚝𝚒𝚗𝚐 𝚝𝚘 𝚝𝚑𝚎 𝚊𝚝𝚝𝚊𝚌𝚔𝚎𝚛’𝚜 𝚙𝚛𝚘𝚏𝚒𝚕𝚎 𝚘𝚗 𝚝𝚑𝚎𝚒𝚛 𝚘𝚠𝚗), 𝚘𝚛 𝚟𝚒𝚊 𝚜𝚘𝚌𝚒𝚊𝚕 𝚎𝚗𝚐𝚒𝚗𝚎𝚎𝚛𝚒𝚗𝚐 (𝚎𝚖𝚊𝚒𝚕𝚒𝚗𝚐 𝚊𝚗𝚘𝚝𝚑𝚎𝚛 𝚖𝚎𝚖𝚋𝚎𝚛 𝚘𝚏 𝚝𝚑𝚎 𝚠𝚎𝚋𝚜𝚒𝚝𝚎 𝚍𝚒𝚛𝚎𝚌𝚝𝚕𝚢), 𝚘𝚛 𝚜𝚎𝚗𝚍𝚒𝚗𝚐 𝚊 𝚜𝚞𝚙𝚙𝚘𝚛𝚝 𝚛𝚎𝚚𝚞𝚎𝚜𝚝 𝚝𝚘 𝚝𝚑𝚎 𝚌𝚘𝚖𝚙𝚊𝚗𝚢’𝚜 𝚜𝚝𝚊𝚏𝚏, 𝚙𝚘𝚝𝚎𝚗𝚝𝚒𝚊𝚕𝚕𝚢 𝚐𝚒𝚟𝚒𝚗𝚐 𝚝𝚑𝚎 𝚊𝚝𝚝𝚊𝚌𝚔𝚎𝚛 𝚊𝚗 𝚘𝚙𝚙𝚘𝚛𝚝𝚞𝚗𝚒𝚝𝚢 𝚝𝚘 𝚑𝚒𝚓𝚊𝚌𝚔 𝚊𝚗 𝚊𝚍𝚖𝚒𝚗’𝚜 𝚜𝚎𝚜𝚜𝚒𝚘𝚗).

# 🔹Writing Impact of a Report

This is also an important factor in a bug bounty report. At this point, the security team has a clear idea about the vulnerability and they are aware that the threat is significant. By adding in your report, the impact of the vulnerability would help them escalate this to higher levels, if need be.

Bear in mind that the report goes through different people and the program owners have to convince the developers that the vulnerability is something worth fixing. Adding a real-world impact statement greatly helps in that and it also helps the reader of the report understand what the vulnerability is all about. The best way to help the development team understand the vulnerability and its severity and also get a good bounty is to add the impact section in your report.

Consider yourself as one of the program owners and assume what is best for them. If it’s a fintech company, if the vulnerability you found exposes financial data, you should highlight that. If it’s a Health Tech company and the vulnerability you found exposes patients’ data, you should highlight that. That being said, you should never push your report or make it sound like it is emphasizing too much. That will result in poor delivery. Always know that there is a fine line between everything.

# 🔹Writing Remediation

Now that the report is complete, it is also important that you suggest fixes and patches for the vulnerability that you found. You should demonstrate to the program owners that there are solutions for the flaws. For instance, your statement should never be about generically sanitizing the inputs. It should provide them with references and probable methods to reach the solution. Sometimes, the development team doesn’t know how to warrant a fix to a vulnerability, and if you give them a great statement of a suggested fix, it will be highly appreciated by them.

# 🔹Altogether Now…

\# #𝚂𝚞𝚖𝚖𝚊𝚛𝚢

𝙰𝚗 𝚒𝚗𝚝𝚛𝚘𝚍𝚞𝚌𝚝𝚒𝚘𝚗 𝚝𝚘 𝚝𝚑𝚎 𝚊𝚙𝚙𝚕𝚒𝚌𝚊𝚝𝚒𝚘𝚗’𝚜 𝚏𝚎𝚊𝚝𝚞𝚛𝚎 𝚊𝚗𝚍 𝚢𝚘𝚞𝚛 𝚟𝚞𝚕𝚗𝚎𝚛𝚊𝚋𝚒𝚕𝚒𝚝𝚢.

…

\## 𝚅𝚞𝚕𝚗𝚎𝚛𝚊𝚋𝚒𝚕𝚒𝚝𝚢 𝚍𝚎𝚝𝚊𝚒𝚕𝚜

𝙸𝚗-𝚍𝚎𝚙𝚝𝚑 𝚝𝚎𝚌𝚑𝚗𝚒𝚌𝚊𝚕 𝚍𝚎𝚝𝚊𝚒𝚕𝚜 𝚒𝚗 𝚌𝚊𝚜𝚎 𝚝𝚑𝚎 𝚋𝚞𝚐 𝚒𝚜 𝚌𝚘𝚖𝚙𝚕𝚎𝚡.

…

\# #𝙸𝚖𝚙𝚊𝚌𝚝

𝙴𝚡𝚙𝚕𝚊𝚒𝚗 𝚒𝚗 𝚍𝚎𝚝𝚊𝚒𝚕 𝚝𝚑𝚎 𝚌𝚘𝚗𝚜𝚎𝚚𝚞𝚎𝚗𝚌𝚎𝚜 𝚝𝚑𝚎 𝚟𝚞𝚕𝚗𝚎𝚛𝚊𝚋𝚒𝚕𝚒𝚝𝚢 𝚌𝚊𝚗 𝚑𝚊𝚟𝚎 𝚒𝚏 𝚎𝚡𝚙𝚕𝚘𝚒𝚝𝚎𝚍. 𝚃𝚑𝚒𝚗𝚔 𝚊𝚋𝚘𝚞𝚝 𝚑𝚘𝚠 𝚒𝚝 𝚠𝚒𝚕𝚕 𝚒𝚖𝚙𝚊𝚌𝚝 𝚖𝚘𝚛𝚎 𝚝𝚑𝚊𝚗 𝚓𝚞𝚜𝚝 𝚝𝚑𝚎 𝚊𝚙𝚙𝚕𝚒𝚌𝚊𝚝𝚒𝚘𝚗 𝚘𝚛 𝚞𝚜𝚎𝚛 𝚏𝚞𝚗𝚌𝚝𝚒𝚘𝚗𝚊𝚕𝚒𝚝𝚢 𝚒𝚗 𝚒𝚝𝚜𝚎𝚕𝚏, 𝚋𝚞𝚝 𝚑𝚘𝚠 𝚒𝚝 𝚖𝚊𝚢 𝚒𝚖𝚙𝚊𝚌𝚝 𝚙𝚎𝚘𝚙𝚕𝚎, 𝚘𝚛 𝚏𝚒𝚗𝚊𝚗𝚌𝚎𝚜, 𝚘𝚛 𝚐𝚎𝚗𝚎𝚛𝚊𝚕 𝚠𝚎𝚕𝚕-𝚋𝚎𝚒𝚗𝚐 𝚊𝚗𝚍/𝚘𝚛 𝚜𝚎𝚌𝚞𝚛𝚒𝚝𝚢.

…

\## 𝙿𝚛𝚘𝚘𝚏 𝚘𝚏 𝚌𝚘𝚗𝚌𝚎𝚙𝚝

𝚂𝚝𝚎𝚙𝚜 𝚝𝚘 𝚛𝚎𝚙𝚛𝚘𝚍𝚞𝚌𝚎

𝚊. 𝚂𝚝𝚎𝚙 𝟷

𝚋. 𝚂𝚝𝚎𝚙 𝟸

…

\# #𝙱𝚛𝚘𝚠𝚜𝚎𝚛𝚜 𝚟𝚎𝚛𝚒𝚏𝚒𝚎𝚍 𝚒𝚗/𝚂𝚞𝚙𝚙𝚘𝚛𝚝𝚒𝚗𝚐 𝚖𝚊𝚝𝚎𝚛𝚒𝚊𝚕

𝙻𝚒𝚜𝚝 𝚊𝚕𝚕 𝚋𝚛𝚘𝚠𝚜𝚎𝚛𝚜 𝚊𝚗𝚍 𝚝𝚑𝚎𝚒𝚛 𝚜𝚎𝚝𝚝𝚒𝚗𝚐𝚜 𝚞𝚜𝚎𝚍 𝚝𝚘 𝚍𝚒𝚜𝚌𝚘𝚟𝚎𝚛 𝚊𝚗𝚍 𝚒𝚍𝚎𝚗𝚝𝚒𝚏𝚢 the 𝚟𝚞𝚕𝚗𝚎𝚛𝚊𝚋𝚒𝚕𝚒𝚝𝚢 𝚊𝚗𝚍 𝚊𝚍𝚍 𝚜𝚞𝚙𝚙𝚘𝚛𝚝𝚒𝚗𝚐 𝚍𝚘𝚌𝚞𝚖𝚎𝚗𝚝𝚊𝚝𝚒𝚘𝚗 (𝚎.𝚐., 𝚜𝚌𝚛𝚎𝚎𝚗𝚜𝚑𝚘𝚝𝚜, 𝚟𝚒𝚍𝚎𝚘𝚜, 𝚎𝚝𝚌.,).

…

\## 𝚁𝚎𝚖𝚎𝚍𝚒𝚊𝚝𝚒𝚘𝚗

𝙰 𝚋𝚘𝚗𝚞𝚜 𝚒𝚏 𝚢𝚘𝚞 𝚠𝚊𝚗𝚝 𝚝𝚘 𝚎𝚡𝚙𝚕𝚊𝚒𝚗 𝚑𝚘𝚠 𝚝𝚘 𝚏𝚒𝚡 𝚝𝚑𝚎 𝚟𝚞𝚕𝚗𝚎𝚛𝚊𝚋𝚒𝚕𝚒𝚝𝚢

# 🔹Responding to the Queries of the Team

At this point, you have submitted the report and the team has seen it. Now, there are two scenarios here. If your report is clear and thorough, the team would readily accept it given that the vulnerability exists; however, even if the report is clear the team may still have some questions, which is natural and does not need to diminish your confidence. Here are a few tips on how to respond to the team if they have queries:

🔹Always be respectful

🔹Never ask them about the resolution or fix timeline

🔹Include more technical details with every comment

🔹Be thorough in your provision of technical details

🔹Have patience, as the team does have other reports and things to deal with

🔹Always ask about the bounty **after the resolution**

🔹Accept politely if the team rejects your report

🔹If you still think the issue is valid, you can interject

# What Tools Should I Use?

I’ve generally found that scanning tools are reports sent from scanning tools tend to mostly produce false positives. Interception tools like burp proxy are very useful in both finding and for keeping track of URLs and parameters you’ve manipulated when testing for issues. In general, I’ve found that keeping an open mind and thinking about the different ways functionality can be misused can be helpful when discovering new security issues.

# 🔹Templates

Writing reports can be repetitive work and in a competitive environment every minute is crucial, therefore having templates for different vulnerability types can be a big help. Here is [a tool](https://github.com/fransr/template-generator) that fills in template reports for you. Get started writing up using the various templates provided and be sure to cover all the points listed in the previous sections!

```
$ git clone https://github.com/fransr/template-generator
$ cd template-generator
$ php -S localhost:8000
```
# 🔹Summary

In this blog, we learned how to write bug bounty reports including the basic outliners of a bug bounty program scope. We found out about the prerequisites of a bug bounty program and gained an in-depth idea about the scope of a program. We learned what should be included in a bug bounty report and what should be the features of the report and its contents. We learned about the format of the report and what it should contain. There were also notes about how to write different sections of the report and how to respond to the teams post-reporting.

I hope this blog serves as a useful resource in helping you hunt for bugs on your bug hunting journey.

Good luck, bug hunters!🔹
