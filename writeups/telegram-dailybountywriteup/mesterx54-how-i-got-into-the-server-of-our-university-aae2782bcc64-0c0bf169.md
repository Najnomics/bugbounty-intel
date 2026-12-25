# how i got into the server of our university.

- **Source URL:** https://medium.com/@mesterx54/how-i-got-into-the-server-of-our-university-aae2782bcc64?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240916074910/https://medium.com/@mesterx54/how-i-got-into-the-server-of-our-university-aae2782bcc64
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7060 (id 7060)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# how i got into the server of our university.

welcome amazing hackers . mesterx54 is here this is my story about how i got an RCE and SQLI on our university website . without waising your time let’s begine …

1. the story begane when i start learning web pentesting in my first 3 months . one of my friends told me that our universith has a website if i can do pentest on it . let’s say that i’m noob hacker and i forgot about the illegal things and . i took that as a challenge and i said to him let’s see what i h’ve got . haha f\*\* noobs .
2. i went to the website then i opend my shodan ext . then i realized that the website has multiple vulns .Wow , my wappalyzer shows that website using wordpress & PHP & mysql databes . let’s just say that’s cool to everyone love these tech and languages . okay right…

so i start manually searching for a critical bug i came across a login registration page . so i remember that the website is using mysql as a database . ilet’s search for an SQLI bug . i don’t know what’s this bug i just heard that this bug most founded in post inputs . bcz i’m noob here.

## i came across this registration page … 👇👇

i fell all of these forms . and put single quote ‘ into username input and i noticed that is showing me a blank page and server wwon’t respond . hohoho the war begane

let me just open my burp suite pro version and fire my active scanner with active scan++ extension ..

**after 1 min the burp showing me an sql injection as i expected before.**

in this moment i felt like :

let’s start with terminal and sqlmap tool . with this command

sqlmap -u “example.com/xxx/” -p username — risk 3 — batch — dbs — os-shell

i don’t know even what’s batch and risk mean 🤣🤣

sqlmap did the job and extract the dbs names and opened a shell . BOOM

maybe i got an rce . let’s try one command like cat .

guess what ?? im into the server . yes yes . i did it finally .🕓

i went back to my sqlmap dump results . i open one file i see thee admin wordpress usernames and passwords students university emails etc…

admin wordpress md5 hash . it’s easy liike you know to get the password after that i went to the admin wordpress dashboard and pute the admin username and the extracted md5 password and POP , i’m into the admin dashboard and i can see the messages and the comments and the blogs and everything i want . the server is mine and the databes is mine and the wp dashboard is mine NOW .. i’m the boss of the university ….

i capture the photos and send them to my friends . hahaha your univ is mine . now . i fell like 👇👇👇

# note: i didn’t do anything that cause harm or something bad till now i’m only admin and i have the credintials . bcz that’s elligale as you know . and i took that as a challenge nothing else .

i hope the best for you all . and keep learning and be patience .. and thank allah for everything .❤☪
