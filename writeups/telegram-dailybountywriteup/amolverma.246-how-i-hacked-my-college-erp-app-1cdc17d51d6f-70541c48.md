# How I Hacked my College ERP App !

- **Source URL:** https://medium.com/@amolverma.246/how-i-hacked-my-college-erp-app-1cdc17d51d6f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142747/https://medium.com/@amolverma.246/how-i-hacked-my-college-erp-app-1cdc17d51d6f
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3367 (id 3367)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Hacked my College ERP App !

Seeing the good response on my last writeup , it motivated my lazy ass to wake up and write another one ,this time I have tried to structure my writeup to not only be informative but also be beneficial for both developers and my fellow hackers ! The bugs that are explained here are in the sequence of my Intuition and methodology that I used during my assessment.

## **So let’s dive in , to the hack !**

**Note : But Before diving in, I am obliged to put a disclaimer that I took the permission to hunt on the app and I hold no responsibility for your similar actions performing similar assessments without permission from the authorities!**


I found 4 major bugs in the App —

1. Storage of HardCoded Secret

2 . Login Bypass — This led me to bypass the authentication process and I could login to any student’s account

3\. IDOR (Insecure direct object references) — This is a major one , by this I could see anything in the database . I could see any student’s details , fees details ,attendance details , library details, marks details etc ! The App had information about students from 6 different affiliated college . I could retrieve all of their information !

4\. No Rate-Limit — I discovered the server had no rate limit on the requests made to it , it looks like a small bug but its the most lethal when combined with the above ones .

### **Bug-1 Storage of HardCoded Secret :**

The first rule of finding a bug is to look for secrets or hardcoded passwords , usernames , token and other sensitive information in source code .I did exactly that during my static analysis assessment and found a ‘**Bearer**’ token .

**A Bearer Token is a token that is used to authenticate the user into the app .Its basically a token that we recieve from the server to let us in the app, after authenticating the user**


Now this might seem a small win but it is biggest one .This led me to question , **\*Is the App really logging anyone in ? Or its just for show ?\*, hold that in mind .** Let’s move forward to next vulnerability !

### **Bug-2 Login Bypass :**

This is a interesting one , at my first try when I tried to login to another account the app , rejected all my efforts . But then I tried the technique called ‘Response Manipulation’ it beared the fruit , I was searching for !

Let me explain ,

When a user puts his username and password and clicks on ‘Login’ .It sends those credentials to the server to know that if they actually reside in the database or not . If it does, server sends back the client with 200 Status code or success message and if not server responds with 405 status code or an error message .Client will receive this information from server and logs the user in or show an error if credentials are wrong .

But hear me out , what if we could change this response recieved from server and change the 405 Status code/error message to 200 Status code/success message manually , while trying to login in victim’s account ? I did exactly that and boom ! I logged in to victim’s account !

Now I could do anything on victim’s name that the app allowed ! Let’s keep moving forward , up next is ….

### **Bug -3 IDOR:**

During the static analysis of the source code I found out , few API routes, they were basically to retrieve fees details , marks details , attendance details and library details of the user . But it lead me to retrieve anyone’s details , how ?

Simple, I changed the value in the URL parameter (for example changing from my College Roll no. to victim’s Roll no. in **Stud\_ld** ) in API Routes and it lead to —

**Student Profile Detail’s Leakage (Contains every single information of that user) -**

**Fees Detail’s Leakage -**

**Library Detail’s Leakage -**

**Similarly , I could perform Marks and Attendance Detail’s Disclosure as well ! This much detail when combined with Social Engineering , could literally be used to impersonate anyone !**

### **Bug — 4 No Rate-Limit Bug :**

This bug arises when there is no restriction on the number of requests made to the server ,this sounds a very small bug , but what if we could Brute Force the StudentRollNo sequentially in the parameter of API Routes?

Thats right folks , it would leak the entire Database of 6 Colleges !!!!

## **Now Let’s Connect the dots ,shall we ?**

Let’s assess everything and come to an conclusion . Remember the weird question I raised earlier ?

**\*Is the App really logging anyone in ? Or is it just for show ?\***


Let’s come to the moment of truth . All of these bugs arised due to one single problem, and that is because……

\*Drum Rolls Please\*

**“The College ERP App does not have a Login Feature !”**


Shocked ? Mesmerized ? I was too , but again let me explain , **the credential that we found in Bug -1 is the only thing that is being used to retrieve the information from the server , and not your password** . So why is there a login page ? Okay , I will explain it , but for that we need to see the working of the app —

1. The App first verifies and checks your Roll No and Password .
2. If it’s right ,it receives the information about the student from database by use of **hardcoded Bearer Token** and logs you in ,and that information is saved in the app until you logout again.
3. Then the App retrieves the Fees , Library etc details by use of that **Hardcoded Credential .**

Can you find the flaw in this ? Damn Right , **NO HARDCODED CREDENTIAL MUST BE USED HERE** to retrieve any information about that Student from the server ! When the Student Logs in , the server must produce an unique token , that is exclusive to that Student ,retrieve information through it and destroy it when the Student Logs out ! It‘s important that , the Authentication and Authorization of an App is done foremost while developing .

To secure this app now , all of the code have to be written from scratch ! That’s why we need to be aware of our actions and act accordingly .

In 1st year , I had a kick to perform all of this , that kick led into reality .It was a good experience overall , I enjoyed this assessment !

**That’s it for now , If you liked my work follow me on —**

LinkedIn — [https://www.linkedin.com/in/zingus/](https://www.linkedin.com/in/zingus/)

Signing out ,

**-Mr.Shebang aka Dingus !**
