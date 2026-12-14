# Login & Signup Vulnerabilities

- **Source URL:** https://medium.com/@MohammedMHassan/login-signup-vulnerabilities-bc8286378577
- **Fetched from:** https://medium.com/feed/@MohammedMHassan
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15048 (id 15048)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
- How can a single line of code leeds to series of vulnerabilities one by one?
- we know that when develpors are creating websites they must but in considration human erros such as invalid inputs and so on, but what if error handling leeds to a series of vulnerabilities? thats what will i explain in this article based on a wesite i worked on.

### Note: the vulnerability still not fixed till know so i can not disclouse the site name or any related date so i will point to the site as (**vulnsite**)

### The First Vulnerability

- The website i worked on is selling products so it has a mechanism for login and sigup, so you must creat a profile to have benifits such as buying something or so and here comes the problem
- as a usual user you will signup with your private mail and create a password like:

username or email: noramluser@mail.com

Password: myPassword

- but for a penetration tester you must have a differnt POV so, why not try to creat my account using admin\`s mail???
- but how to find the admin\`s mail?

### For Example

- if the website is : Vulnsite.com so the admin\`s mail maybe → admin@Vulnsite.com
- Nice but how will i be sure that the admin\`s mail is → admin@Vulnsite.com
- Here comes the vulnerability, when i tried to register using → admin@Vulnsite.com i got an error handling message (Email already exists)
- We\`ve reached the middle of the road as we know the admin\`s mail but we needs to know the password also to login using the admin\`s account
- As we don\`t know the password so we will try different passwords to see if we will reach the rate limit and get blocked or not, and guess what?? there was no any rate limit over wrong password mechanism
- In this case a trivial Bruteforce works well so, take the request which is responsable for login , open burpsuite and send the request to the intruder and simply do a bruteforce over the Password and watch the responds till you find the different one and then Congratulations you Toke over the admin\`s account.

### The Second Vulnerability

- PreAccount Takeover
- The was no a confirmation message on the Signup mechanism so, if you know someone\`s mail you can easily create an account using his mail.

### The Third Vulnerability

- Mail pomping and Spam
- There was no rate limit over the reset password mechanism so
- Hacker can send dozens of reset password mails which makes the SMTP be exhausted and cost the company thousands of dollars as 1000 mail are about 0.10 dollars, and this will but the company mails in the spam and also can make mail pomping for the user mail as the hacker can send thousands of mails to the victim mail.

### The Fourth Vulnerability

- Reset password mail Expiry period
- The reset password mail expires after 24 hours so the hacker can use old link of the rest password to rest the password of the victim while the victim is loggedout.
- In this article we\`ve known how a single line of code can leed to a series of vulnerabilities which may range from low to cretical and their impacts which are
- Admin account takeover
- Customer account takeover
- Customer mail pomping SMTP
- Exhausted cost the company alot of money
- Company mail goes to spam
- Developers must focus on the way they are handling Human erros and do not underestimate defense mechnisms such as rate limit and so on.
