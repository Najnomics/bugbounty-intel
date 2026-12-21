# H@cking Hospital For Mass PII Leak

- **Source URL:** https://medium.com/meetcyber/h-cking-hospital-for-mass-pii-leak-85c3d89db434?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905091548/https://medium.com/meetcyber/h-cking-hospital-for-mass-pii-leak-85c3d89db434
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9559 (id 9559)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# H@cking Hospital For Mass PII Leak

## My introduction

hiyya I am Raunak Gupta, a Security Researcher and Bug Bounty Hunter for fun and profit.

All The Sensitive Data is blurred Due To Privacy Reason


## Target Overview

That was the official website of a well-known multi-specialty hospital in India, offering healthcare services, patient registration, doctor appointments, medical records access, and other hospital-related information through its online portal.

## bug summary

So there was a search functionality where I can search for specific doctor and get their profile, which give summary of doctor

As usual my proxy always stay open while hunting so I can check all the API calls being made to backend, I search a random keyword in search field and then checked the API call.

I got no data in response as usual because keyword I provided was not valid

**Now stop for a second and think what test you can on this API call ? there are two parameters**

Sqli ? Command Injection ? LFI ?

if all these bugs came in your mind then congrats nothing worked I tried all but then magic happened I removed value of doctor parameter and boom I got all doctor PII including there phone number, email, address, social media profiles (Bonus Tip: sometimes adding ‘\*’ in the fields also give complete data, its totally depend on the framework web is developed)

The hospital I hacked have over 5000+ employs including doctors, nurses, compounder and many more. I quickly reported it thinking of now its time for 3 digit bounty

## The Result

It was a duplicate 😭😭

but its fine it was my first MASS PII leak, so I enjoyed 😁

## Connect with me

LinkedIn: [https://www.linkedin.com/in/raunak-gupta-772408255/](https://www.linkedin.com/in/raunak-gupta-772408255/)

My discord server: [https://discord.gg/8SSx5Ma9ve](https://discord.gg/8SSx5Ma9ve)
