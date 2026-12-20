# CAT Reloaded CTF -CATF 2025-write up

- **Source URL:** https://medium.com/@nayzakfr/cat-reloaded-ctf-catf-2025-write-up-7f05086d233b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905080450/https://medium.com/@nayzakfr/cat-reloaded-ctf-catf-2025-write-up-7f05086d233b
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10603 (id 10603)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CAT Reloaded CTF -CATF 2025-write up

## بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ

this is my first time participating in a CTF , I'm so glad i did, and got out of my comfort zone, i really loved it .

although i did not solve any of the challenges due to my lack of skill’s 

“definitely not a skill issue”.

i did enjoy the atmosphere, and my team that i met there were very intelligent and very helpful, we placed 60th.

i liked the staff so much they are lovely people 

i am more confident of my skills right now because of the CTF ,

and I'm sure ill do better next CTF that's all i am going to post some of my failed attempts .

### **vibe coded c :**

for this challenge i tried path traversal because the web site had no option to put any input in it there was three pages and all had no comment function and i couldn't sign in or sign up so that ruled out sqli and privilege escalation therefore :-

***I*** tried 

[http://terget/?file=../../../../flag.txt](http://16.170.229.137:8081/?file=..%2F..%2F..%2F..%2Fflag.txt)

[http://terget/../../../../flag.txt , http://terget/../flag.txt](http://16.170.229.137:8081/?file=..%2F..%2F..%2F..%2Fflag.txt)

and other path traversal methods i forgot

## answer was :

**curl — path-as-is http://HOSTNAME///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////../../flag.txt.js**


### index of secrets :

i don't know anything about the Forensic (DFIR) so i was just giving it a shot

the challenge was finding the deleted file or the hiding file called flag.txt

first thing i did was put it in RAR viewer and looked for it manually

**my findings :**

i found dir called system indexes i searched in it a bit had to files i searched in them but didn't understand anything i tried ctrl+f and searched index then i searched flag and logs 

the flag was a shortcut to the flag.txt “flag.txt.lnk”

i used exiftool to see the metadata for the “flag.txt.file”

and i found a couple of interesting things 

1. the path to the flag.txt.txt (couldnt find the desktop dir so it was no use)

2.the terget file zie was 0 which meant the file is deleted i think?

i got the file to a windows machine to see if i can reach the desktop dir from here

thats all i found in the users dir

solve :

put the **C:\ProgramData\Microsoft\Search\Data\Applications\Windows\Windows.edb** 

in **Win Search DB Analyzer** the

**windows.edb**is a database file used by the Windows Search service to

store its index of your files, emails, and other content and there we find the flag.txt.txt in the location i found => C:\Users\wh1pl4sh\Desktop\flag.txt.txt

### flagtionary :

i tried some common sqli but couldn't solve the answer was

curl -s -X POST [http://127.0.0.1:9000/api/search](http://127.0.0.1:9000/api/search) \

-H “Content-Type: application/json” \

-d “{\”word\”:\[\”f’OR/\*\*/1=1 — \”,\”xx\”\]}”

### underground maze:

i signed up and inside i found 2 things 

1. i can execute code inside so there xss or so i thought

2. there is an admin account so i need to escalate my role from user to admin

i tried various method but didn't document them and eventually just gave up

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — -

### in conclusion :

Although I did not manage to achieve any flags this time round in Cat Reloaded CTF, the learning experience itself is invaluable. Every challenge that I at least tried opened my eyes to a better realization of where I am lacking and where I need to improve on. What is more significant though was that I acquired more confidence in what I can accomplish and a good problem-solving attitude. That is just the start — now that I am ready and set to work hard, harder, and come back in the next CTF stronger. Next time, those flags are mine. — Nayzak
