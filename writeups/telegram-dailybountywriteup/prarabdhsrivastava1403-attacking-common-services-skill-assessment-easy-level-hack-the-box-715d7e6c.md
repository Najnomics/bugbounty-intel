# Attacking Common Services (skill assessment→Easy Level) Hack The Box Writeup/Walkthrough by…

- **Source URL:** https://medium.com/@prarabdhsrivastava1403/attacking-common-services-skill-assessment-easy-level-hack-the-box-writeup-walkthrough-by-40cb4ae57d70?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250414233536/https://medium.com/@prarabdhsrivastava1403/attacking-common-services-skill-assessment-easy-level-hack-the-box-writeup-walkthrough-by-40cb4ae57d70
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9365 (id 9365)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Attacking Common Services (skill assessment→Easy Level) Hack The Box Writeup/Walkthrough by Prarabdh Srivastava

“*Welcome back, cyber worriers ! Today we’re unlocking the ‘Attacking Common Services’ skill assessment (Easy Level) section — together.” I will guide you step by step according to my methodologies , Tactics and Techniques to make you understand in easy way.*

*So without any further delay let’s get started.*

S*tep 1: Use NMAP for Reconnaissance first initial phase in Penetration Testing*

*Breakdown of Output:*

*We see clearly that FTP (-p 21) , SMTP (-p 25,587) , MYSQL (-p 3306) is open Attacking services on this particular IP\<10.129.203.7>*

*If you see filtered STATE while running NMAP use firewall bypass methods. One method i have used above i.e — source-port 443*

S*tep 2: Let see how we can enumerate each common services*

*I have tried FTP but it’s fail because FTP service demand Username & Password which i don’t have then you might asked me about “anonymous login” Right!! I didn’t get anything. Don’t worry we have something interesting in our nmap bucket.*

*Try SMTP to get valid user E-mail .Here I’m using simple tool i.e smtp-user-emun that helps to show you valid users on a particular domain “inlanefreight.htb” according to question.*

*Command:* smtp-user-enum -M RCPT -U users.list -D inlanefreight.htb -t 10.129.202.104

*Breakdown of Command:*

*# smtp-user-enum : Is the tool that finds valid users E-mail on a particular domain.*

*# -M RCPT : Is the enumeration mode & RCPT checks if a recipient email address exists without sending an actual email.*

*# -U users.list : This is used to specify list of users that’s why -U \<upper case> “Downloaded from module Resources”.*

*# -D inlanefreight.htb : assign particular domain.*

*# -t 10.129.202.104 : Is the Target IP\<Address>*

*At the end we were successful in finding existing Users E-mail i.e “fiona@inlanefreight.htb”*

S*tep 3: Now, use hydra for brute-force password Attack*

*I know that you all are familiar with hydra*

*Command:***hydra -l fiona@inlanefreight.htb -P /usr/share/wordlists/rockyou.txt smtp://10.129.202.104**

*Breakdown of Command:*

*# Target: smtp://10.129.202.104 (“an email server use pop3,smtp”)*

*# Username: fiona@inlanefreight.htb*

*# Password List: /usr/share/wordlists/rockyou.txt (“common passwords list”)*

*Our Password of User “fiona”is* 987654321

S*tep 4: Digging into mysql*

*I decided to dive deeper into mysql because port 3306 is open. This is not a rocket science what’s your opinion share me in a Comment. You know “Why did hacker date the MySQL server?" because it had a lot of “relations”! FUNNY JOK !!*

*Command:* mysql -u fiona -p’987654321' -h 10.129.202.104 — ssl=0

*Few tactics need to remember while enumerating MYSQL*

*$Tactic 1: Know the version of Operating System*

*Command:* SELECT @@version\_compile\_os; *(In our case its is Windows)*

*$Tactic 2: Check Secure file privilege (if it is Empty then we can Read/Write in MYSQL)*

*Command:* show variables like “secure\_file\_priv”;

S*tep 5: Finally at the end find “flag.txt”*

*Here we seen clearly that we have both read/write permission on MYSQL “Why hack the hard way when the easy way is just one the way”* T*his method is so easy, even my toaster could exploit it “Just guess the correct path” where flag.txt file is saved on windows OS.*

*Command:* SELECT LOAD\_FILE(“C:/Users/Administrator/Desktop/flag.txt”);

*Here is you flag !*

*“If you find this useful don’t forget to share it with a fellow learner Tag someone who’s learning hacking they will thank you later. Don’t forget to follow for the next walkthrough!”*
