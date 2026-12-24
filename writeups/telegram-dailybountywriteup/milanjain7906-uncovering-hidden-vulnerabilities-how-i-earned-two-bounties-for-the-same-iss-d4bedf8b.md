# Uncovering Hidden Vulnerabilities

- **Source URL:** https://medium.com/@milanjain7906/uncovering-hidden-vulnerabilities-how-i-earned-two-bounties-for-the-same-issue-f55cf960110d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241005124121/https://medium.com/@milanjain7906/uncovering-hidden-vulnerabilities-how-i-earned-two-bounties-for-the-same-issue-f55cf960110d
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7470 (id 7470)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hey everyone! I hope you’re all doing well. After a long break, I’m back to share an exciting experience I had while bounty hunting. Today, I’ll tell you how I managed to secure two bounties for the same issue.

**The Hunt Begins**

I started my exploration on a specific domain — let’s call it domain.com. After conducting some basic reconnaissance, I decided to dive into Google dorking to uncover more hidden treasures. I crafted a search query aimed at locating files, using the following dork:

`site:targetdomain.com ext:doc | ext:docx | ext:odt | ext:pdf | ext:rtf | ext:sxw | ext:psw | ext:ppt | ext:pptx | ext:pps | ext:csv`
# **A Hidden Gem**

Through this search, I stumbled upon an intriguing PDF file that was meant for internal users, containing sensitive company information:

`https://xxxxx.com/files/guidelines-for-operations.pdf`
I promptly reported this vulnerability, and the team fixed it, rewarding me with my first bounty!

# **Digging Deeper**

Not one to stop there, I decided to continue my hunt. I turned my attention to the Wayback Machine to explore archived versions of the site. You can learn more about this tool [here](https://github.com/tomnomnom/waybackurls)

Using the following command, I extracted historical URLs:

`wayackurl -u xxxx.xom -o wayurlxx.txt`
Next, I searched for more PDF files:

`Cat wayurlxx.txt | grep ".pdf"`
# **A Familiar Discovery**

To my surprise, I found another PDF that looked strikingly similar to the one I had already reported, but this one had a different endpoint:

`https://xxxxx.com/files/InternalControlPolicy.pdf`
After reporting this file, the team initially classified it as a duplicate. However, after further discussion, they recognized my findings and implemented a fix, rewarding me with a second bounty!

# **Conclusion**

This experience not only reinforced my passion for vulnerability hunting but also showcased the importance of thorough exploration. Each investigation can lead to unexpected discoveries, even if they seem similar at first glance. I encourage fellow hunters to dig deep — you never know what you might find!

**Follow me for more**
