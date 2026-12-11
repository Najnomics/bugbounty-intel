# CSRF Leads to Delete User Account

- **Source URL:** https://medium.com/@omarbakrey90/csrf-leads-to-delete-user-account-fc362078be2f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221104193945/https://medium.com/@omarbakrey90/csrf-leads-to-delete-user-account-fc362078be2f
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/724 (id 724)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CSRF Leads to Delete User Account

Hey there, this is my first write-up so don’t expect it to be “professional” or something like this :”D

First, the attack scenario so simple that i didn’t imagine i may find it in real target; so let’s see what’s going on..

As usual, target.com has two functions: **Change Email** and **Change Password;** I tested them but seems like there’s no CSRF since the *CURRENT PASSWORD* is required.

After playing around for a while i found a ***DELETE*** button that stands alone, no pre-requirements; looks like CSRF, right? so i launched Burp to see..

As expected, CSRF token is needed; let’s play with our token and see:

- Delete the token ==> 403 Forbidden.
- Change it to another account token ==> 403 Forbidden.

Well, how to get it?

I remembered: when i was testing *target.com/signin/requestPassword* I’ve seen csrf token many times, so why not?

I requested a new password, changed ***Delete CSRF token,*** sent the request; and yeah! it worked (“:

COOL, Now we need to make sure that **ORIGIN** and **REFERER** headers will not cause any problem:

- Origin: [http://attack.com](http://attackfindchips.com) ==> 200 Ok //Greate
- Referer: [http://attack.com/](http://attackfindchips.com/) ==> 403 Forbidden. //Bad News
- Referer: [http://attack$target$.com/](http://attackfindchips.com/) ==> 200 Ok. //Report it ryt now (“:

Thanks for Reading! (“:
