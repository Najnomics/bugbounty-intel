# How I Bypassed Team Invites on an Intigriti Target (And Why They Ghosted My Proof)

- **Source URL:** https://medium.com/@mxfizz07/how-i-bypassed-team-invites-on-an-intigriti-target-and-why-they-ghosted-my-proof-dc93592c18e5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261206095043/https://medium.com/@mxfizz07/how-i-bypassed-team-invites-on-an-intigriti-target-and-why-they-ghosted-my-proof-dc93592c18e5
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14631 (id 14631)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Bypassed Team Invites on an Intigriti Target (And Why They Ghosted My Proof)

Hello guys …… after so long sooo yaaaa dont worry it wont be a long writeup but yeah will be intresting .

so My Short intro : i m a student , web + android bughunter, content creator , a kid with a plan 💸 ..ah thats all , ik i m not here for interview hehehe anyways …. lets start !!!


a normal day .. looking for a saas related web-app target … and got one on intigriti …so ill be exposing intigriti scam at last end note Stay tune

i looked into my notes , noted down the targeyt scopes and start my recon

basically i hate recon … but yeah i had to do it 😣 so i feed ai my target everything and tell him to do threat modelling ! why this : just bcz instaed manually looking into target and understand i use this trick to automate

and i get juicy results abt targt so yeah i then setup my burp and start random intercepting requests …

Basically target was a calenderly type where u invite people , attend meeting schedule etc

**BUG 1**. > there was a feature of invting users to team : i created acc A , from my admin i invited and checked the flow and as expected there was a token responsible for the invitation

i created acc B and using invite link of acc A tried to get into admins > team and yeah there was no ownership check , no expire token , unlimited users can get into without admins permission if the invite link is leaked .

## Get Mufij Topinkatti’s stories in your inbox

Join Medium for free to get updates from this writer.

**BUG 2**. > so the scene was in admins team there are 2 users acc A and acc B so what i tried is from admin i removed acc B which got invited from the acc A link ok …. i again logged into acc B and used that invite link again and i was again able to enter the team bcz link wasnt expiring no server side validation .

I validated properly and submitted report with proper evidence .

exposing intigriti scam > They marked from Triage to Not-applicable


after this reply i went to there official docs collected everyevidence that proved them wrong and they ghosted …..😂

this is not first time have happened one bug after providing evidence they ghosted me .. this is the only way i thought i should fight back and help my community aware of this .

Thanks guys if u were till here …. would be sharing more , follow for more !!!


and sorry if i made any mistake in this writeup !!

#hacker #selftaught #bugbounty #scam #tips #bugbounty2026
