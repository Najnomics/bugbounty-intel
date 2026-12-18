# Mutillidae Writeup

- **Source URL:** https://medium.com/@mohammedthoufeeq_25137/mutillidae-writeup-64974503ee9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230311122849/https://medium.com/@mohammedthoufeeq_25137/mutillidae-writeup-64974503ee9
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1943 (id 1943)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mutillidae Writeup

Lab 14— Reverse Connection

Question

The pwd command prints the working directory. After establishing a reverse shell connection, run the pwd command. What directory did the exploit land inside of?

a. /var/log/apache2

b. /etc/passwd

c. /var/www/mutillidae

d. /var/www/html

e. /usr/share/apache2

The objective of this lab is to establish a reverse shell connection to a web server and determine the working directory of the exploit after running the pwd command.

First, the user needs to generate a reverse shell using an online generator.

Once the reverse shell is generated, the user should set up a listener in their computer using netcat by executing the command “nc -lvnp 1234”.

Next, the user can inject the payload into the input field on the DNS lookup page. Once the payload is executed successfully, the user will be able to log in to the web server.

To determine the working directory of the exploit, the user needs to execute the pwd command after establishing the reverse shell connection. The output of the pwd command will display the current working directory of the exploit.

After executing the pwd command, the output shows “/var/www/mutillidae” which is the correct answer to the question.
