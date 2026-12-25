# Hacking My College panel using University Website Like a Pro

- **Source URL:** https://medium.com/@RaunakGupta1922/hacking-my-college-panel-using-university-website-like-a-pro-9dd075133dce?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241004183339/https://medium.com/@RaunakGupta1922/hacking-my-college-panel-using-university-website-like-a-pro-9dd075133dce
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7086 (id 7086)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Hacking My College panel using University Website Like a Pro😎

Hello! I’m **Raunak Gupta**, a **Security Researcher, Bug Bounty Hunter, and Computer Science student** from India. 

Today, I’m excited to share the story of how I successfully gained access to my college panel through a vulnerability in the university’s system.

All The Sensitive Data is blurred Due To Privacy Reason


A few months ago, I was casually browsing my university’s website to check my second-year computer science results and I notice there two interesting panel first is **University Panel** & second is **College Panel** on my university website, After I saw it I was like why its here widely open because generally such panels are hidden.

I quickly checked University Panel on website I found nothing interesting there, After that I check college Panel and found password reset page

Then I thought why not testing this functionality 😬

There was two input fields ***College Login ID*** & ***Password*** I tried some random words like admin, user, teacher and student which didn’t work for me then I directly jump to **Forgot Password** page.

on **Forgot Password** page it was asking for **College Code** which was easy for me to find as **College Code** is 4 digit brute-forceable code.

After finding correct **College Code** I enter the code on forgot password page and move to the next page which was leaking some sensitive data like User ID (Basically College Login ID) and associated Mobile Number with College. Firstly I enter some default OTP Password like 000000, 999999 and blank OTP which are some times setup by developers to avoid the hassle. It still didn’t work out for me.

Then I enter the wrong OTP and tried to Intercept the request using **BrupSuite** (Which is a Web-App pentesting Tool & works like proxy aswell)

and here is the catch HTTP request which is carrying my wrong OTP password have some interesting parameters in it, like

***logid=***\<contains college login id>

***pass=***\<OTP Password being leaked here>

***smsmobile=***\<leaked mobile number associated with college>


and from here I got all the sensitive data which is required me to set a new password for my **College Panel.**

After entering correct leaked OTP I set new password and got access to College panel like a pro 😎

Now lets understand the workflow.

Check out the video POC [Here!!!](https://www.youtube.com/watch?v=I7qX0WLDhEs&t=10s)

```
• Basic Attack Scenario.
1. Visit to University Website
2. Navigate to college panel 
3. click on reset password
4. add your university code (which is easly brute-forceable 4 digit code)
5. Intercept the request and check the http request for interesting parameters.
6. Few Paramters are leaking the OTP password 
7. Enter the OTP password and then set new password
8. Login with New Password.
9. Boom!! you got access to the College pannel 
( which is leaking all college students emails, address, phone number, roll no, etc )
```
Thanks for reading this article make sure you follow me on my social for more amazing ***HACKING*** stories.
