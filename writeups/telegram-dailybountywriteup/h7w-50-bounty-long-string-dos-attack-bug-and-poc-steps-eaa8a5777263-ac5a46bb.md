# €50 bounty — Long String DOS Attack Bug and POC Steps

- **Source URL:** https://medium.com/h7w/50-bounty-long-string-dos-attack-bug-and-poc-steps-eaa8a5777263?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241107022826/https://medium.com/h7w/50-bounty-long-string-dos-attack-bug-and-poc-steps-eaa8a5777263
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7772 (id 7772)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# €50 bounty — Long String DOS Attack Bug and POC Steps

Read For Free — [https://nexguardians.com/long-string-dos-attack-bug-and-poc-steps/](https://nexguardians.com/long-string-dos-attack-bug-and-poc-steps/)

Check out my previous articles on P4 bugs — [Part 1](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-1/) , [Part 2](https://nexguardians.com/p4-bug-and-their-poc-steps-part-2/), [Part 3](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-3/), [Part 4](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-4/), [Part 5](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-5/), [Part 6](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-6/)

Hi everyone, I am socalledhacker, i am a security researcher , penetration tester, certified ethical hacker and a web3 noob. In past months, I have discover lots of bugs but in today’s article we are going to discuss about low hanging fruits or P4 vuln’s as they are very easy to find and also present in almost every website. So let’s start with our first vulnerability.

# Long String DOS Attack

Recently, I got a bounty for a bug which is DOS, this is the first time I got bounty for DOS bug usually companies mark DOS as out of scope. I found this bug in a self hosted program so due to program policy i can’t disclose the program name but let’s say the program name is example.com

Now while testing different features and functions i got nothing but my instincts says that there is a bug in this program so i keep pushing the boundaries usually I don’t look for bugs like DOS but i thought let’s give it a shot.

So there is a feature in the site, which is like password protect our shop, by this function we can put password on our shop which will make…
