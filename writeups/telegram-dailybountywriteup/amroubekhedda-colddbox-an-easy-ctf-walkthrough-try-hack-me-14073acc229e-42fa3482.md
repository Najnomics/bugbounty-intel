# ColddBox

- **Source URL:** https://medium.com/@amroubekhedda/colddbox-an-easy-ctf-walkthrough-try-hack-me-14073acc229e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260407220459/https://medium.com/@amroubekhedda/colddbox-an-easy-ctf-walkthrough-try-hack-me-14073acc229e
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12723 (id 12723)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# ColddBox : An Easy CTF Walkthrough \[Try Hack Me\] :

A well-detailed guide for beginners on an easy Try Hack Me room .

.بِسْمِ اللَّـهِ الرَّحْمَـٰنِ الرَّحِيمِ

In the name of ALLAH, the most gracious, the most merciful.

Before we go through the write up I request you to give a complete try, so you can learn from your mistakes along the way, and if you are ready LET’S GO :

## Setting up :

Firstly we lunch the machine the get the IP address then add it to our [/etc/hosts](https://thelinuxcode.com/etc-hosts-file-complete-guide-for-linux/) file as follow :

We run the following command on our terminal :

Then we add the IP address and the host name as follow :

We save the file then we start our work !!

## Enumeration :

let’s start by an Nmap scan :

`nmap -v -p- <ip-address>``nmap -v -sCV -p <founded-ports> <ip-address> -oN scan.nmap`
We found an Apache server that uses WordPress 4.1.31 and an SSH service , We’ll mark that for later on .

After taking a look on the web app we didn’t found any thing weird only a static WordPress page :

So we run the following command to fuzz the app for hidden directories :

`gobuster dir -u http://coldbox.thm -w /path/to/your/wordlist -t 100 -o initial-fuzz`
I used the [directory-list-2.3-medium.txt](https://github.com/daviddias/node-dirbuster/blob/master/lists/directory-list-2.3-medium.txt) wordlist and we get the following :

From we can see two interesting end points (hidden and wp-admin), let’s discover them one by one :

From here, we can see that there are two users: “hugo” and “philip.” Let’s make a note of that!

looking at the wp-admin we found only an admin login page, So lets move on to the next step .

Let’s use the following command to enumerate the WordPress for any users :

`wpscan --url http://coldbox.thm -e u`
and we found four users !

Lets try to brute force the service using the following command :

`wpscan --url http://coldbox.thm --passwords /usr/share/wordlists/rockyou.txt`
And we found the following combination :

## Foothold :

Using the above credentials we were able to login to the admin panel :

So we headed to the appearance > Editor > 404 Template Then we add our PHP [*reverse-shell*](https://www.revshells.com/) payload to the 404 template page as follow (BTW In this case I used PHP PentestMonkey reverse-shell) :

After that we setup our netcat listener using :

`nc -lvnp 1234`
Then we go back the main page, We press on the “The colddBox is here” text, after that we can see a “p” parameter added to the link above :

We change that parameter to any number and ….

TADA !! we get our reverse shell !!

## Horizontal Privilege Escalation :

Transferring [LinPeass](https://github.com/peass-ng/PEASS-ng/tree/master) to the target machine as follow :

On the attacking machine we run :

And on the target machine we run :

After analyzing the result we found the c0ldd credentials :

so let’s ssh as c0ldd using the above credentials :

And we get the user flag :

## Vertical Privilege Escalation :

We start by looking on our sudo privileges :

And from here we can see that we’re able to run vim as root !!

So after reading *this* short article we progress as follow :

We run :

`Sudo vim`
Then run the following command on vim :

And …

We get the root privileges and flag .

And that’s it for today guys I hope you enjoy the walkthrough learn from it, and until next time Asalamo alaikom .
