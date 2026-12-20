# How GitLab Avoided €20M+ in Legal Fines With One Quick Fix

- **Source URL:** https://medium.com/@justas_b1/how-gitlab-avoided-20m-in-legal-fines-with-one-quick-fix-the-one-small-mistake-that-almost-cefb4b581c0e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251021165654/https://medium.com/@justas_b1/how-gitlab-avoided-20m-in-legal-fines-with-one-quick-fix-the-one-small-mistake-that-almost-cefb4b581c0e
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10801 (id 10801)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How GitLab Avoided €20M+ in Legal Fines With One Quick Fix: The One Small Mistake That Almost Everyone Missed

It all started when I was looking at Gitlab’s disclosed issues. I noticed that a [“log leak”](https://gitlab.com/gitlab-org/gitlab/-/issues/489459) had severity of “2” which means “High”. But logs can only be read by admins, so why is severity so high?

If we dig deeper we can see that severity of “2” has a fix “deadline” of **30 days**.

If GitLab went through the trouble of patching this vulnerability, it **suggests that the logs containing PATs were accessible to users who otherwise shouldn’t have those tokens**. In other words:

High-privilege users (admins/SREs): Already control those PATs -> **The fix wouldn’t make sense.**

Lower-privilege users: Shouldn’t have access to other users’ (especially admins’) tokens.

## Finding More Log Leaks

Looking at source code, I found [this](https://gitlab.com/gitlab-org/gitlab/-/blob/c9fa3a10ccbd4c830237e7e2faa757fde49515a9/workhorse/internal/helper/exception/exception.go#L17):

```
var ravenHeaderBlacklist = []string{
	"Authorization",
	"Private-Token",
}
```
It’s a blacklist of headers that that should be redacted when saving Sentry logs.

It is then later used in:

```
func CleanHeaders(r *http.Request) {
	if r == nil {
		return
	}
	for _, key := range ravenHeaderBlacklist {
		if r.Header.Get(key) != "" {
			r.Header.Set(key, "[redacted]")
		}
	}
}
```
This basically parses request headers, **removing sensitive information** before sending headers over to Sentry, a **third party** integrated service. It should be noted that not every Gitlab instance has Sentry integration.

### Notice anything?

There are **only 2 headers** in that blacklist, which means:

Any header with private info (other than PAT or Bearer), is sent over to third party server. [Which means:](https://www.consilium.europa.eu/en/policies/data-protection-regulation/)

**Severe sanctions** are provided for against controllers or processors who violate data protection rules. Data controllers can face fines of up to €20 million or 4% of their global annual turnover.


A potential fine of twenty million euros. Under GDPR, a **transfer of personal data to a third party** occurs the moment the third party **receives personal data**, whether or not it’s stored.

But what about U.S?

Take a look at [https://cppa.ca.gov/regulations/pdf/ccpa\_statute.pdf](https://cppa.ca.gov/regulations/pdf/ccpa_statute.pdf)

Search for “1798.155.”:

And let’s not forget — [https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/index.html](https://www.hhs.gov/hipaa/for-professionals/compliance-enforcement/index.html)

Getting to my point — **real IP addresses (x-real-ip header)** are generally considered private/personal information under laws like the EU’s GDPR and California’s CCPA.

Let’s do some math: Gitlab is used by tens of thousands of companies:

A conservative **estimate - 20% of them have Sentry integration**. Gitlab lets companies to either host their own sentry or use **third party service — sentry.io**

So, for convenience sake, lets guess that 10% of companies have third party sentry integration. Which equals to f\*ck ton of privacy violations.

But why so many laws, and fines?

So that wonderful lawyers could sue any company at any moment and **to protect user privacy.**

Replace the word “**x-real-ip**” with the word “**x-csrf-token**”.

## Constructing Makeshift Sentry

To quickly test this out, we have to install Gitlab locally and add sentry integration. For POC purposes, we will use a [simple python server](https://github.com/justas-b1/testing_sentry/blob/main/fake_sentry.py) that receives requests sent to Sentry. Basically, it acts as a dummy sentry Server.

It receives certain requests, decodes Gzip, and outputs their contents to file. Simple.

After installing and seeing what’s actually sent over I noticed that simple logs don’t have sensitive headers…

But code says otherwise.

After digging for a few more hours, I found out that there are different logging types — info, error, and fatal. The last two are a lot less frequent but they do, in fact, **send all types of private headers** via web request.

We know from XSS exploitation that a CSRF token could be used to **takeover victims account**, one problem is that CSRF tokens only last for \~4–5 hours.

What if attacker could cause 500 errors on specific endpoints, **I.E target specific users**, like admins or other high level employees. To access their private projects/groups. A realistic [insider threat](https://www.coinbase.com/blog/protecting-our-customers-standing-up-to-extortionists).

Attacker would have to have access to company’s Sentry logs via Sentry.io dashboard, have a Gitlab account in same instance and do some light social engineering (nothing major).

## The Chain

By chaining multiple unpatched vulnerabilities, a malicious user could steal a victim’s CSRF token, perform ATO and escalate privileges (from high level employee that has access to Sentry logs to admin). The vulnerabilities include:

1. Sensitive information exposure in Sentry logs
2. CSRF token reuse/any CSRF token can be used on any form (CSRF tokens are valid 4+ hours)
3. Gitlab-ci.yml remote include infinite loop (**makes the attack for more realistic**, without this, the attacker would have to wait for server/Gitaly to crash) + it’s targeted to single person.

That brings us to…

## Proof of Concept

POC Video

And ATO using that CSRF. Adding secondary email. Using [POC Code.](https://github.com/justas-b1/testing_sentry/blob/main/ato_csrf.html)

## The Flow

Victim visits vulnerable endpoint **->** attacker gets access to victims CSRF token via Sentry.io dashboard and modifies CSRF html file **->** victim visits html page (can be hosted on high trust domains or Gitlab pages) **->** Secondary email added and potential ATO.

How adding secondary email translates to ATO:

1. Victim visits html CSRF page and attacker controlled secondary email is added to victims account
2. Attacker confirms secondary email
3. Using confirmed secondary email, attacker changes victims password (requires primary or verified secondary GitLab email address on /users/password/new)
4. Attacker can then change secondary email to primary and remove victims original email

## More Details

1. Install latest Gitlab version locally, (omnibus installation).
2. Enable sentry on gitlab.rb file:

`sudo mousepad /etc/gitlab/gitlab.rb`

```
gitlab_rails['sentry_enabled'] = true 
gitlab_rails['sentry_dsn'] = 'http://public@localhost:9001/1' 
gitlab_rails['sentry_clientside_dsn'] = 'http://public@localhost:9001/1' 
gitlab_rails['sentry_environment'] = 'development'
```
3\. Start the [fake\_sentry.py](https://github.com/justas-b1/testing_sentry/blob/main/fake_sentry.py) server (faster than installing actual sentry).

4\. Log file should be automatically created in the same directory as the server file.

5\. As account A (attacker), create 2 different Gitlab projects.

6\. In project A, create a .gitlab-ci.yml file (replace http://gitlab.local with URL of your own Gitlab instance):

```
include:
  - 'http://gitlab.local/group/projectB/-/raw/main/.gitlab-ci.yml'
job_a:
  stage: build
  script:
    - echo "Job from Project A
```
7\. In project B, create a .gitlab-ci.yml file:

`include: - remote: 'http://gitlab.local/group/projectA/-/raw/main/.gitlab-ci.yml'`
8\. As account B (victim), visit [http://gitlab.local/group/projectB/-/ci/editor](http://gitlab.local/group/projectB/-/ci/editor), infinite include loop should start, it lasts for about 30 seconds or so. And results in 500 error in backend **(victim doesn’t see the 500 error).**

9\. The error is logged in Sentry along with sensitive headers, **such as X-CSRF-Token and X-Real-IP**, which could potentially be used to identify the user associated with the CSRF token.

## Severity — CVSS:3.1/AV:N/AC:H/PR:H/UI:R/S:C/C:H/I:H/A:H **7.6 (High)**

Attacker needs to already have high privileges for this work, and complexity is high. Nevertheless, it is possible.

## The Fix

Triage and fix were quick as always.

One of the many reasons why Gitlab is used by giants like **NVIDIA, Lockheed Martin, NASA, Alibaba, Sony, Goldman Sachs, and others.**

## Conclusion

Don’t log sensitive info.
