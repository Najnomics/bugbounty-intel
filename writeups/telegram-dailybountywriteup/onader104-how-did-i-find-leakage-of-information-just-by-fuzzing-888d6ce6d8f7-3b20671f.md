# how did i find leakage of information just by fuzzing?

- **Source URL:** https://medium.com/@onader104/how-did-i-find-leakage-of-information-just-by-fuzzing-888d6ce6d8f7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817090137/https://medium.com/@onader104/how-did-i-find-leakage-of-information-just-by-fuzzing-888d6ce6d8f7
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6826 (id 6826)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# how did i find leakage of information just by fuzzing?

Hello guys My name is Nadler and this is my first write up for my first 2 bugs and valid reports in hackerone. hope you enjoy it and i will give a tips to get your first bug in the end of the write up, lets begin.

now let’s say the target is called example.com and this target has internal services i might not have access for it.

# **First bug:**

the first one was kinda obvious after some subdomains enumeration i found a domain that called auth-service.example.com and it gave me a 200 response in JSON data. kinda sus right? then i turned on my favourite directory search tool and it’s called dirsearch. it gave me a result that looks like this => auth-service.example.com/user/1 . it gave me a leakage of information of admin’s email and what cooperate he is in inside the internal service it was a obvious bug but the second is the interesting one.

# **Second bug:**

now its the same domain we have. the dirsearch now gave me a new result as well and it is auth-service.example.com/forgot-password . the first thing that came in my mind that this is a API that has the information that the forget password function uses so it fetches the data in this endpoint to create the link that has the forget password. it has forget password token and the email of the victims and some other tokens and data that might effect the victim .i knew that by getting deep in the application.

while going deep in the application for a week i found a normal site with authentication and it has the forget password button. i pressed it and i made a forget password request and tadaaaaaaaaaa. the token got refreshed so that means this token can lead to 0 ATO ;)

i reported both and it was VDP the first bug was medium and the second one was high

thanks for reading my first write up and my first finding ever in this field. when i found that it got triaged my happiness was unbelievable i hope every starter gets to feel this soon. it was 70% luck finding so i am still not satisfied and i want more findings and more deep knowledge in the app. my tip is put a goal to focus in one program only for a month even if you are sad tired any feelings you have just hunt and sit on the computer and try your best i was in a tutorial hell and i was always mad after 5 days of not finding anything then switch to other application. i hope you find your first bug and if you find it with this strategy type in the comment nothing gets me happier than people get benefit from my write ups or my videos

Thanks for reading :)
