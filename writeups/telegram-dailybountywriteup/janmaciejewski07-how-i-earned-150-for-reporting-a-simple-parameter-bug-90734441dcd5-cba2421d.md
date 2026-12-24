# How I Earned $150 for Reporting a Simple Parameter Bug

- **Source URL:** https://medium.com/@janmaciejewski07/how-i-earned-150-for-reporting-a-simple-parameter-bug-90734441dcd5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250323205245/https://medium.com/@janmaciejewski07/how-i-earned-150-for-reporting-a-simple-parameter-bug-90734441dcd5
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7598 (id 7598)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# *How I Earned $150 for Reporting a Simple Parameter Bug*

As someone who has always been interested in cybersecurity, I know that vulnerabilities come in all shapes and sizes. From complex SQL injections to simple logic flaws, every bug has the potential to cause significant issues for a website or application. Recently, I stumbled upon one of the latter — a small but impactful bug that earned me a $150 bounty.

# A Little Bit of Luck and No Skill at All

At the time, my cybersecurity skills were minimal. I decided to visit HackerOne and picked a site to test — let’s call it *example.com*. I started experimenting, testing inputs for vulnerabilities like XSS, but nothing worked. However, when I changed a parameter on the login page, it triggered an error:

*“We’re sorry, something is not working right. Please try again later.”*


Interestingly, this error message was also reflected in the URL:

*example.com/…?error\_description=something+is+not+working+right+Please+try+again+later*.

My curiosity took over, and I wondered if I could change the error message by modifying the URL parameter. So, I gave it a shot — and it worked!

# Sweet Little Bounty $$$

Excited, I reported the bug on **HackerOne** with a big smile on my face. I was worried it might be a duplicate, but luckily, it wasn’t. A few days later, the report was triaged. After a few months, I received a total of **$150**: $50 for the initial report, a $50 bonus, and another $50 bonus for a retest.

And that’s how I earned my first **$150** through **bug bounty programs**.
