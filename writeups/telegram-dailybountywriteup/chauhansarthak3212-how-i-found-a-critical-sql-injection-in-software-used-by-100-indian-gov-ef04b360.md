# How I Found a Critical SQL Injection in Software Used by 100+ Indian Governments…

- **Source URL:** https://medium.com/@chauhansarthak3212/how-i-found-a-critical-sql-injection-in-software-used-by-100-indian-governments-48fcd2e9f166
- **Fetched from:** https://medium.com/feed/@chauhansarthak3212
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15051 (id 15051)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How I Found a Critical SQL Injection in Software Used by 100+ Indian Governments Bodies(CVE-2026–136706)

### *What started as casual code reading on a Sunday ended up with a CERT-In advisory and my first CVE*

I wasn’t looking for a vulnerability when this started. I was reading through DIGIT’s codebase mostly out of curiosity. It’s one of the bigger open-source e-governance platforms in India, used by municipal corporations for everything from property tax to trade licenses to grievance redressal. Since it’s MIT-licensed and the whole repo is public on GitHub, I figured it would be a decent codebase to study if I wanted to understand how a real government-scale Java/Spring system is built.

That curiosity turned into a rabbit hole pretty fast.

### Where it started

I was going through egov-user, the microservice that handles citizen and employee accounts, and landed on a file called UserTypeQueryBuilder.java. It’s the class responsible for building the SQL query behind the /user/\_search API. Most of the fields in that query builder were done the right way — parameterized queries, placeholders, the works. Standard stuff.

Except one field wasn’t.

When the search request set fuzzyLogic: true, the code took the name field straight from user input and just glued it into the query string.

selectQuery.append(“ userdata.name like “ + “‘%”)

.append(userSearchCriteria.getName().trim())

.append(“%’”);

I stared at that for a solid minute. Every other condition in that exact same method used parameterized placeholders. This one field, for whatever reason, didn’t. Somebody had written the safe version right next to it and then broken the pattern for this one case.

My first reaction was skepticism, not excitement. Codebases this size have weird-looking code all the time that turns out to be harmless once you trace the full call path. I didn’t want to be the person who files a report based on a five-second read of one method and gets it wrong.

### Making sure it wasn’t a dead end

A few things had to be true for this to actually matter:

Does this method actually get called with attacker-controlled input?

Is there any sanitization happening somewhere upstream that I’m missing?

Does this endpoint even require authentication?

The answer to the third question is what made this serious. I found that /user/\_search was explicitly listed in the API gateway’s mixed-mode-endpoints-whitelist. There’s a filter class that checks whether an incoming request has an auth token. If it doesn’t, and the endpoint is on that whitelist, the gateway just lets the request through anyway — no token, no login, no problem for an attacker.

So: anyone who could send an HTTP POST to this endpoint, from anywhere on the internet, could potentially inject arbitrary SQL into the query. No credentials required.

At that point it stopped being “interesting code smell” and started being “I need to actually prove this works.”

### Proving it, not just assuming it

This part mattered a lot to me. I’ve seen enough bug reports where something looks like SQL injection on paper but turns out not to be exploitable once you check how the ORM handles it, or the database driver quietly escapes things in a way the code doesn’t make obvious. I didn’t want to send a report based on a theory.

I set up a local PostgreSQL instance in Docker, recreated the relevant parts of the eg\_user schema, loaded in some fake test records (nothing real), and wrote a Python script that reconstructed the exact SQL string the Java code would produce for a given input. Then I ran actual injection payloads against it.

The boolean-based bypass worked first try- a crafted name value that closed the LIKE string literal early and appended an OR condition returned every row in the table regardless of the name filter. Then I tried a UNION-based extraction payload and got back usernames, password hashes, mobile numbers, Aadhaar numbers, and PAN numbers in the response directly.

For good measure I also ran a time-based blind check using PostgreSQL’s pg\_sleep function. The idea is simple: if you can get the database to sleep for a specific number of seconds on demand, that proves you’re executing arbitrary SQL even when no data comes back in the response. The response took just over two seconds, consistently, across multiple runs. That was the confirmation I needed.

At that point I was confident. This wasn’t a theoretical finding — it was a working, reproducible SQL injection against a system that, in production, holds real citizen data. Aadhaar numbers, PAN numbers, phone numbers, email addresses. The stuff that actually matters if it leaks.

There was a second issue in the same file too. The sort parameter was also being concatenated directly into the ORDER BY clause with no whitelist validation. On its own it’s lower severity, but it uses the same root cause, and I included it in the report since it was right there.

### Reporting it

I reported the finding to eGovernments Foundation through GitHub’s Private Vulnerability Reporting feature on their DIGIT-Core repo. I was deliberate about what I included: full reproduction steps, the exact vulnerable code with line references, the local validation results, and a suggested fix.

For the main vector, the fix is straightforward:

// Replace this:

selectQuery.append(“ userdata.name like “ + “‘%”)

.append(userSearchCriteria.getName().trim())

.append(“%’”);

// With this:

selectQuery.append(“ userdata.name like ?”);

preparedStatementValues.add(“%” + userSearchCriteria.getName().trim() + “%”);

\[END CODE BLOCK\]

Then I waited. About a month went by with no response on the GitHub side. That’s not necessarily a bad sign on its own — maintainers of large public-sector projects often have slower triage pipelines than a well-funded startup with a dedicated security team. But a month of silence on something this severe is long enough that waiting indefinitely isn’t really responsible either.

So I submitted the same report to CERT-In, India’s national CERT, for coordinated disclosure. I was upfront in that report that I’d already reported it to the vendor and hadn’t heard back. CERT-In’s own process is built for exactly this situation.

### What CERT-In’s process actually looked like

I’ll be honest, I didn’t fully know what to expect going in. I’d read that CERT-In runs a coordinated disclosure process with a 120-day window, but I hadn’t been through it before.

The actual experience was straightforward. They acknowledged the report within a few days, with PGP-signed replies throughout. At one point they asked me to share the vendor’s contact details so they could reach out directly, since the vendor hadn’t responded to me. I gave them the vendor’s security email and the GitHub advisory submission path.

From there, CERT-In handled the vendor coordination themselves. A while later I got an update saying the vendor had confirmed a fix in DIGIT v2.9.3, along with a request for me to independently verify that the fix actually worked before they moved forward.

### Verifying the fix

I didn’t just take the vendor’s word for it. I pulled the actual UserTypeQueryBuilder.java from the v2.9.3 tag on GitHub and diffed it against what I’d originally flagged.

The fix was real. The name field now uses a proper parameterized placeholder, and the sort field got a column whitelist combined with strict validation on the sort direction. Any value that doesn’t match the whitelist gets rejected outright and defaults to a safe fallback. The vendor also went one step further and excluded sensitive columns like the password hash and Aadhaar number from the sortable column list entirely, which closes a subtle side-channel where an attacker could use sort ordering to extract information about those fields indirectly. That detail was beyond what I’d asked for in my original report, which was a good sign.

I re-ran all my original attack payloads against the new logic locally. Every one came back clean. The bypass returned zero rows. The UNION payload returned nothing. The time-based check ran in under a millisecond instead of sleeping for two seconds.

I reported all of that back to CERT-In and confirmed the fix was effective.

### Where it landed

CERT-In published their official vulnerability note, CIVN-2026–0570, and the finding was assigned CVE-2026–136706. It’s scored 9.3 (Critical) under CVSS 4.0, CWE-89. The CVE record was assigned by CERT-In directly in their role as a CVE Numbering Authority, and the CIVN credits the discovery to me by name.

It’s my first CVE. I’m not going to pretend that doesn’t feel good, because it does. But the bigger thing I took away from this process is less about th vulnerability itself and more about how much the process matters. It would have been easy to find this, feel satisfied, and either sit on it or post about it without giving the vendor a real chance to fix it. The actual work was in validating it properly before reporting, being patient but not infinitely patient with the vendor, and taking CERT-In’s fix-verification request seriously instead of rubber-stamping it.

### A few things I’d tell someone trying this for the first time

If something looks wrong in a codebase, don’t report it on vibes. Trace the full path, check for upstream sanitization, and if you can, build a local environment to actually prove it. A working proof of concept is worth more than a well-written theory.

A month of vendor silence isn’t a failure on your part. It’s a normal reason to escalate, not a reason to give up or go public early.

When a national CERT asks you to verify a fix yourself, do it properly. It’s a small amount of extra work and it means you can say “confirmed” with confidence instead of “probably.”

Don’t publish raw exploit payloads alongside a fresh CVE. The advisory being public doesn’t mean every unpatched instance in the wild has already updated.

The official advisory and CVE record are both public now:

CERT-In Vulnerability Note CIVN-2026–0570:

[https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES01&VLCODE=CIVN-2026-0570](https://www.cert-in.org.in/s2cMainServlet?pageid=PUBVLNOTES01&VLCODE=CIVN-2026-0570)

CVE-2026–136706:

[https://www.cve.org/CVERecord?id=CVE-2026-136706](https://www.cve.org/CVERecord?id=CVE-2026-136706)

Thanks to CERT-In’s Responsible Vulnerability Disclosure Coordination Team for running this whole process professionally from start to finish, and to eGovernments Foundation for shipping the fix once it reached them.

*If you’re a security researcher working through your first disclosure and have questions, feel free to reach out in the comments.*
