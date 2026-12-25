# MY First Bug Hunt

- **Source URL:** https://medium.com/@KpCyberInfo/my-first-bug-hunt-a-beginners-guide-to-cybersecurity-with-google-dorks-b62a28214d38?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240912103730/https://medium.com/@KpCyberInfo/my-first-bug-hunt-a-beginners-guide-to-cybersecurity-with-google-dorks-b62a28214d38
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7238 (id 7238)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# MY First Bug Hunt: A Beginner’s Guide to Cybersecurity with Google Dorks

# Introduction:

In today’s digital age, cybersecurity plays a pivotal role in safeguarding sensitive information and ensuring the integrity of online platforms. Bug hunting, a practice involving the discovery and reporting of vulnerabilities, is a critical component of cybersecurity efforts. This guide aims to equip beginners with the necessary knowledge and techniques to embark on their bug hunting journey using Google dorks.

# Step 1: Understanding Bug Hunting

Bug hunting involves actively seeking out security vulnerabilities in software, websites, or applications. These vulnerabilities, if left unaddressed, could potentially be exploited by malicious actors to compromise systems or steal sensitive data. Engaging in bug hunting not only enhances one’s technical skills but also contributes to the overall security of cyberspace.

# Step 2: Introduction to Google Dorks

Google dorks are specialized search queries used to identify specific types of information on the internet. In the context of bug hunting, Google dorks can be invaluable tools for locating websites with potential security vulnerabilities. By crafting targeted dorks, bug hunters can narrow down their search and focus on areas likely to contain vulnerabilities.

# Step 3: Crafting Effective Google Dorks

Crafting effective Google dorks requires an understanding of common vulnerabilities and their associated keywords or patterns.

Utilize These Google Dorks to Identify XSS Vulnerable Parameters:-

[https://www.openbugbounty.org/blog/top-100-xss-dorks/](https://www.openbugbounty.org/blog/top-100-xss-dorks/)

For example:-

To search for websites vulnerable to SQL injection, bug hunters can use dorks such as **“inurl:.php?id=” or “intext:’Warning: mysql\_fetch\_array()’”**.

Similarly, to find sites susceptible to cross-site scripting (XSS), dorks lik**e “inurl:.php?cat=” or “intext:’\<script>alert(1)\</script>’”** can be employed.

# **Step 4: Exploring Vulnerabilities with Google Dorks (Example with XSS)**

Let’s walk through how you found a reflected XSS vulnerability using the Google Dork:

`inurl:.php?cat=`

When you used this dork in Google Search, it helped you find websites that have URLs structured like:

**http://example.com/products.php?cat=electronics**

This is how i find the XSS bug in above figure.

Here, the `cat` parameter might be vulnerable if the website doesn't properly filter or escape user input. To check for an XSS (Cross-Site Scripting) vulnerability, you can test it by injecting a simple script into the `cat` parameter, like this:

**http://example.com/products.php?cat=\<script>alert('XSS')\</script>**

If the website displays a popup with “XSS” (or anything you’ve input in the script), then you know it’s vulnerable to reflected XSS. This means the website is unintentionally reflecting back the injected script without properly sanitizing it, allowing malicious code to be executed.

In your case, using this dork revealed a website where you successfully triggered an XSS popup, confirming that the site had a reflected XSS vulnerability. This discovery highlights how powerful Google Dorks can be in finding security flaws.

# Step 6: Reporting Vulnerabilities Responsibly

When you discover a vulnerability like XSS, it’s important to report it through the right channels. Many websites and organizations have bug bounty programs where you can submit your findings and potentially earn rewards. Popular bug bounty platforms include:

\- HackerOne ([https://www.hackerone.com](https://www.hackerone.com))

- Bugcrowd ([https://www.bugcrowd.com](https://www.bugcrowd.com))

- Synack ([https://www.synack.com](https://www.synack.com))

- Open Bug Bounty ([https://www.openbugbounty.org](https://www.openbugbounty.org))

- Intigriti ([https://www.intigriti.com](https://www.intigriti.com))

These platforms connect security researchers with companies looking for vulnerabilities. When submitting your report, be clear and concise, including the exact steps you took to find the vulnerability. Always practice responsible disclosure by allowing the company to fix the issue before sharing it publicly.

# **Step 7: Keep Learning and Improving Your Skills**

Bug hunting and cybersecurity are constantly evolving fields, so continuous learning is key. Stay up-to-date by:

\- **Reading security blogs** and following experts on social media.

- **Engaging in online forums** like Reddit’s r/Netsec or Bugcrowd’s forums.

- **Participating in Capture the Flag (CTF) challenges**, which help you practice security concepts in a gamified way.

- **Taking online courses or certification**s that can deepen your knowledge.

The more you learn, the better you’ll get at identifying vulnerabilities and understanding new attack techniques.

# Conclusion:

Bug hunting with Google Dorks is a great way to kickstart your journey in cybersecurity. By mastering the art of using Google Dorks, responsibly reporting vulnerabilities through bug bounty platforms, and continuing to improve your skills, you can make a real impact in the world of cybersecurity. Not only will you be helping companies secure their systems, but you’ll also be honing your own expertise and potentially earning rewards along the way.
