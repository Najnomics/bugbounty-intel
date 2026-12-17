# Attacking Web Applications with Ffuf | Skills Assessment — Walkthrough

- **Source URL:** https://medium.com/@Mx0o14/attacking-web-applications-with-ffuf-skills-assessment-walkthrough-5af4160fe75b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251010100007/https://medium.com/@Mx0o14/attacking-web-applications-with-ffuf-skills-assessment-walkthrough-5af4160fe75b
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6276 (id 6276)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Attacking Web Applications with Ffuf | Skills Assessment — [Walkthrough](https://en.wikipedia.org/wiki/Walkthrough)

H**ello friend, how are you? I hope you are well.**

**After a hiatus of a year or more, I will return to writing again. I hope you have a great time.**


### First, let’s spawn the target system! :

When you click on it, it will display the IP and port for the website.


**Let’s proceed with solving all the questions.**


## Question 1 :

- Run a sub-domain/vhost fuzzing scan on ‘\*.academy.htb’ for the IP shown above. What are all the sub-domains you can identify? (Only write the sub-domain name)

### **Solve :**

When we try to access **academy.htb**, we see that there is nothing available.

So, to connect to `academy.htb`, we would have to add it to our `/etc/hosts` file. We can achieve that with the following command:

`sudo sh -c 'echo "SERVER_IP  academy.htb" >> /etc/hosts'`
In our case, we will use it as follows:


And now we are ready to start!


## Sub-Domain Fuzzing :

In the `SecLists` repo, there is a specific section for sub-domain wordlists, consisting of common words usually used for sub-domains. We can find it in `/SecLists/Discovery/DNS/`. In our case, we would be using a shorter wordlist, which is `subdomains-top1million-5000.txt`.

`ffuf -w /SecLists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://FUZZ.academy.htb:PORT/`
- -u →Target URL
- -w → Wordlist file path

As **we can see, there are no results available. This just means there are no PUBLIC sub-domains, as there is no public sub-domain DNS record.**

— And this prompts us to try **VHosts fuzzing**.

## VHosts fuzzing :

`ffuf -w Seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H "Host: FUZZ.academy.htb"`
- -u →Target URL
- -w → Wordlist file path
- -H → Header “Name: Value”, separated by colon.

Most of our results will register with a **200** code, we need another way to filter.

Filtering Results


We can use **-fs →** Filter HTTP response size.

`ffuf -w Seclists/Discovery/DNS/subdomains-top1million-5000.txt:FUZZ -u http://academy.htb:PORT/ -H "Host: FUZZ.academy.htb" -fs 985`
**Great! Here we have obtained the answer.**

A : **test, archive, faculty**

## Question 2:

- Before you run your page fuzzing scan, you should first run an extension fuzzing scan. What are the different extensions accepted by the domains?

### Solve :

First, we need to add **“test,” “archive,” and “faculty”** to the **/etc/hosts** file.

Most websites, which is `index.*`, so we will use it as our file and fuzz extensions on it.

`ffuf -w SecLists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://test.academy.htb:PORT/indexFUZZ``ffuf -w SecLists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://archive.academy.htb:PORT/indexFUZZ``ffuf -w SecLists/Discovery/Web-Content/web-extensions.txt:FUZZ -u http://faculty.academy.htb:PORT/indexFUZZ`
*When we execute this command on the following URL: http://faculty.academy.htb:PORT/indexFUZZ, it will give us the answer to the second question.*


A: **.php, .php7, .phps**

## Question 3:

- One of the pages you will identify should say ‘You don’t have access!’. What is the full page URL?

### Solve :

*During this step, as we are trying to locate a specific page with a certain string of text, but we don’t know its exact location on the target, we need to perform a recursive page fuzz. This type of fuzzing is recursive because we don’t have the precise location of the page, and it’s focused on searching for a specific “page”.*

*Since this type of search can be time-consuming, especially with increased threads, it’s recommended to find something else to do for at least 5 minutes. Additionally, to identify the exact location of the page, you will need to perform a recursive scan on each discovered subdomain, and for each of the extensions you have found.*


The format of the command for a recursive FUZZ is as follows:

`ffuf -w SecLists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://academy.htb:PORT/FUZZ -recursion -recursion-depth 1 -e .php,.php7,.phps` We must filter this with -**fs**

*Perform the same process with the remaining extensions and subdomains “ test-archive-faculty”, and eventually, you should obtain an interesting result related to faculty.academy.htb. During the recursive fuzzing of the subdomain, faculty.academy.htb/courses/ was discovered. As a result, ffuf added a job to the queue to search for pages within the courses/ subdirectory.*


`ffuf -w SecLists/Discovery/Web-Content/directory-list-2.3-small.txt:FUZZ -u http://academy.htb:PORT/FUZZ -recursion -recursion-depth 1 -e .php,.php7,.phps -fs 287`
*The index.php7 page can be ignored since it is size 0, meaning there is no text there. The linux-security.php7 page, on the other hand, looks interesting. It is of size 774 and so far is the only non-zero size page discovered in the fuzz.*


Here is the solution to the third question


A**: http://faculty.academy.htb:PORT/courses/linux-security.php7**

## Question 4:

- In the page from the previous question, you should be able to find multiple parameters that are accepted by the page. What are they?

### Solve :

*At this point, you may have observed that each subsequent question builds upon the previous one. This is especially evident in this question, where you are expected to determine the parameters accepted by the php7 page from the previous question.*

*To achieve this, conduct a parameter fuzzing on the page.*


`ffuf -w SecLists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://faculty.academy.htb:PORT/courses/linux-security.php7 -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded'`
- -x → HTTP method to use (default: GET)
- -d → POST data
- -H → Add Header

Tip: In PHP, “POST” data “content-type” can only accept “application/x-www-form-urlencoded”. So, we can set that in “ffuf” with “-H ‘Content-Type: application/x-www-form-urlencoded’”.

Next, add a filter at the end of the command. In this particular case, the filter size is **774**:

`ffuf -w SecLists/Discovery/Web-Content/burp-parameter-names.txt:FUZZ -u http://faculty.academy.htb:PORT/courses/linux-security.php7 -X POST -d 'FUZZ=key' -H 'Content-Type: application/x-www-form-urlencoded' -fs 774`
Here is the solution to the fourth question


A: **user,username**

*If we attempt to access these parameters using a GET request, it will be denied or it may indicate that this method is no longer used.*


Now we need to perform Value Fuzzing and pass it through a POST request.


## Question 5:

- Try fuzzing the parameters you identified for working values. One of them should return a flag. What is the content of the flag?

### Solve :

*For the final question, we need to perform a value fuzzing. Since the discovered parameters in the previous questions relate to user credentials, we need to find a suitable wordlist for username brute-forcing. SecLists offers several useful options in its Usernames subdirectory. To save time, start with a shorter wordlist for academic exercises. If unsuccessful, you can move on to a larger wordlist. You should be able to crack this using the following two commands sequentially.*


`ffuf -w SecLists/Usernames/xato-net-10-million-usernames.txt:FUZZ -u http://faculty.academy.htb:PORT/courses/linux-security.php7 -X POST -d 'username=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded'`
### which indicates that the content length to filter by is 781. Therefore, the revised statement would be:

`ffuf -w SecLists/Usernames/xato-net-10-million-usernames.txt:FUZZ -u http://faculty.academy.htb:PORT/courses/linux-security.php7 -X POST -d 'username=FUZZ' -H 'Content-Type: application/x-www-form-urlencoded' -fs 781`
*And now that we have obtained the username, let’s gather the flag.*


`curl http://faculty.academy.htb:PORT/courses/linux-security.php7 -X POST -d 'username=harry' -H 'Content-Type: application/x-www-form-urlencoded'`
Here is the solution to the last question


A**: HTB{w3b\_fuzz1n6\_m4573r}**

Feel free to leave comments about my writing to improve it ❤
