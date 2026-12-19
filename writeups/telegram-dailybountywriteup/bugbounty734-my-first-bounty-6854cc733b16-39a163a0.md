# MY FIRST BOUNTY

- **Source URL:** https://medium.com/@bugbounty734/my-first-bounty-6854cc733b16?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251203103624/https://medium.com/@bugbounty734/my-first-bounty-6854cc733b16
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11985 (id 11985)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# MY FIRST BOUNTY

This is the story of how I discovered my first bounty.

A very short one. so grab a bottle and get ready because what I am about to share with you is more than gold in bug bounty….just kidding😂😂😂 but read to the end, you might find something useful.

So, right about the ending of september, I was just dorking around — “forgot what I was dorking for but certainly not for bug bounty targets” — when I stumbled upon this self hosted bug bounty program.

I was very surprised when I saw it in my search results but decided to take a look anyway. After a little bit of poking around, I decided to hack on this program and also, use it to learn and practice all the techniques that I discover.

This was an easy and good choice in my opinion since I thought self hosted programs = easy money. But damn bro, after a month of hacking on it, no bug. Company was hardened as hell, at least, that was what I thought. All my expectations were down to 0 because I tried everything I know but couldn’t find any bug.

So, around october ending, I decided to take a step back and analyze my progress so far. Note that, I was still learning at this point and gathering techniques from twitter.

After a whooping 2 days of trying to figure out what I was doing wrong, it finally clicked. The reason is simple and I do not know if most beginners fell into this trap like I did but the solution,in fact, is much simpler than I thought.

Guess it, I spent 2 weeks doing just subdomain enumeration and vhost enumeration, 3 weeks attacking just the authentication and the remaining dorking. I decided to look back thorugh my note for what I had actually done, I tried to colled what I did on each day but couldn’t find it. Long story short is, I wasted time.

The truth is, I didn’t do anything during that period. I was stuck in this loop of recon recon recon. So on november 1st, I decided to take on the challenge of actually hacking on the company for the next 30 days. I won’t do any subdomain enumeration or recon or even attack the authentication system. Just straight up dive into the application.

After about 2 days of just looking at the application for a logic flaw, I found a bypass for their free trial limit but this was closed as NA. Note, the method was so simple and limited I expected this.

On that same day of the report being closed as NA, I found another one, this one was access to internal api endpoints. And guess what, this was actually accepted as a valid bug and paid out in full.

3 days after that one, I found another bug which is yet to be paid out. Also, since this is a self hosted system, I wait for payment before submitting the next bug and I have 4 valid bugs waiting to be reported.

Now I have given a long article without talking about the solution to my problem, which is “Set goals for any session and time it.” During the last 30 days, every time I sit down to hunt, I have a goal, which is the bug class that I am looking for at that particular session. This helped me work faster, complete more, track my output and also find my first bounty.

To every beginner, know that, the company wasn’t as secured as I thought, I just wasn’t hacking, stuck in the loop of never ending recon. Recon is good, but get straight into the hacking when you are done collecting the necessary info that you need to start.

Thanks for reading, hope you learned something new today from this long writeup and good luck. Remember, “the only way to actually find bugs is to look for them”.

If you want a deep dive into the first bug, subcribe or whatever, just note my profile or follow me on twitter, when I am tired from hacking the whole day, I will write another explaining it just like today.

x profile: [https://x.com/b8192051](https://x.com/b8192051)
