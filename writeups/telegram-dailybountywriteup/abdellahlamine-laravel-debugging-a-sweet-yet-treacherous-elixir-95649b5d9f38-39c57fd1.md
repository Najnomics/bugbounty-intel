# Laravel Debugging

- **Source URL:** https://medium.com/@abdellahlamine/laravel-debugging-a-sweet-yet-treacherous-elixir-95649b5d9f38?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905141724/https://medium.com/@abdellahlamine/laravel-debugging-a-sweet-yet-treacherous-elixir-95649b5d9f38
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10346 (id 10346)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Laravel Debugging: A Sweet Yet Treacherous Elixir

\# story time :

so i was preparing to go to bed early today 11:54 PM , i had some urgent things to do tomorrow, but then i was like just wait maybe i could read a few articles before bed, open meduim , and found this girl article about how she found a bug , i’ve already seen here articles , some are good , most are basic , but i have suspections that she is a fake account! , driven by Curiosity i googled her name , all i see is links to her articles, scrolled until page 3 of google and i see this website

i like these websites just to se what they are using and stuff , so i switched targets. i was just curious to see what the website looks like

ok nothing interesintg, i see the /meeting\_live path and when i tried to go to the / path i get a permission denied! this was already strange as main path is usually the root where the website lives , i was thinking dir fuzzing , but i’ve already closed my vm machine so no kali

with no other options , i just slapped the target into urlscan.io

still nothing intereting execpt for the ip of the site , this could be bocked usually by wafs as they don’t allow direct access with ip to websites.

i tried anyways, and what i got was teh following

laravel debugging , we are getting somewhere, now am still not sure , if this the same target as i stated with , because this ip could be shared vps , so i picked the path ‘/meeting\_live/’ and added it at the end of the ip.

sure enough nothing happens , but i noticed that the execption pannel had a huge array

the part in red revealed to me a subdomain, and it was a subdomain of the main domain we started with , so we are still in scope! cool

- at this point , i knew i should go find some way or google `laravel debugging panel exploit` but am sleepy as hell
- i was just playing around at this point and notice a folder icon in the upper panel

- when i clicked on it it gives me a list of request that have been made into the website and the ipis they originated from

- this is huge! wait i can also filter on GET POST !
- you know what this means ! filter for POST! -> i can access data that have been sent on post requests !!

- slapped that filter in there for POST only , and there were only 4 post requests

- i clicked on the first one , and look what we get

- a 302 status code , this mean the creds have succeeded in login!!
- i tried the creds and they worked !

- i can see the dev team members, remove them , leave , change in the DB etc, change my passowrd or do whatever i want

\# takeaways:

- never leave debugging mode open on prod or any subdomain without any good protection!

\> and that’s it thanks for reading , follow to get more ! have a nice day
