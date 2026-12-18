# Bug Bounty Hunting 101

- **Source URL:** https://medium.com/@haythamkarouata/bug-bounty-hunting-101-mass-ftp-anonymous-login-hunt-9c4b20782664?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230313195543/https://medium.com/@haythamkarouata/bug-bounty-hunting-101-mass-ftp-anonymous-login-hunt-9c4b20782664
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2002 (id 2002)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting 101: Mass FTP anonymous Login Hunt

**Hello fellas, as usual, the method discussed below is for educational purposes only, please do not use it for illegal activities.**

First, I had to gather a huge list of target ips (135 ips) using [**LEPUS**](https://github.com/gfek/Lepus.git) tool to get the target’s network range. Basically when you run **lepus** against a target, **lepus** creates a folder called findings where it stores the information it gathered about the target, the information includes the target’s network ranges as well, for example, in my scenario I opened findings checked the target.com folder and I found **networks.csv**, when I clicked on it I found ip ranges that belong to the target ( for example: (1X.1X.X.X/24) ).

Second, I used censys (on terminal) to get the list of the ips that belong to that range but I filtered the ips to have **ips with FTP ports open only** and stored them in a file called **FTPips.txt** like this:

censys search ‘ (1X.1X.X.X/24) and labels=\`file-sharing\` ‘ | grep 

“ip” | egrep -v “description” | tr -d \”\, | tr -d \ \ | cut -d “:” -f2 > 

FTPips.txt


Last but not least I used the simplest bash loop to brute force each ip found with **H**[**ydra**](https://github.com/vanhauser-thc/thc-hydra) and check if it accepts anonymous login like this:

for IP in $(\<FTPips.txt); do(hydra -l anonymous -p anonymous ftp://”$IP”); done


Then, I waited for the for terminal to finish and I hit “**control f”** on it, enter “valid password found” so I could see if it found an ip that allows anonymous login, If you find an IP that accepts the login, upload a reverse shell and try to make your way to chase RCE. In my scenario I want to change a config file that already exist in the target system to achieve RCE. Anyways, Good luck and thanks for reading.
