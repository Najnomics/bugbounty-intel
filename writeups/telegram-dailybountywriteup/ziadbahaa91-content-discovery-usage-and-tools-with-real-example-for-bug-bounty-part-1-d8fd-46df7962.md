# content discovery usage and tools with real example for bug bounty(part 1)

- **Source URL:** https://medium.com/@ziadbahaa91/content-discovery-usage-and-tools-with-real-example-for-bug-bounty-part-1-d8fd18394bde?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230101052527/https://medium.com/@ziadbahaa91/content-discovery-usage-and-tools-with-real-example-for-bug-bounty-part-1-d8fd18394bde
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/783 (id 783)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# content discovery usage and tools with real example for bug bounty(part 1)

# Hello hackers today we will talk about the interesting and useful topic for bug hunters and penetration testers this topic is about how to identify sensitive directories on any target using several tools and techniques.

# first of all

# How content discovery helps us in our recon to the target?

# simply content discovery helps us to get the hidden and sensitive directories and it help us to view more important information about the target we test.

# This is some tools we use for content discovery:

# 1-dirsearch

# You can install dirsearch easily by this github repository.

## maurosoria/dirsearch: Web path scanner (github.com)

# what is dirsearch?

# Dirsearch is a Web path scanner tool built with python we use it to brute-force for paths on our target.

# How to install dirsearch?

Choose one of these installation options:

- Install with git: `git clone https://github.com/maurosoria/dirsearch.git --depth 1` (RECOMMENDED)
- Install with ZIP file: [Download here](https://github.com/maurosoria/dirsearch/archive/master.zip)
- Install with Docker: `docker build -t "dirsearch:v0.4.3" .` (more information can be found [here](https://github.com/maurosoria/dirsearch#support-docker))
- Install with PyPi: `pip3 install dirsearch` or `pip install dirsearch`
- Install with Kali Linux: `sudo apt-get install dirsearch` (deprecated)

# How to use dirsearch ?

# .The easy usage of this tool is to write.

## python3 dirsearch.py -e php,html,js -u https://target -w /path/to/wordlist

# this command works to:

1-run python script

2 -e switch to determine the extension files you look for in the target.

3 -u switch to determine the URL of the target.

if you want to learn more about advanced usage of dirsearch you can easily use the github repository usage guide.

# 2-feroxbuster

# what is feroxbuster?

# feroxbuster is content discovery tool written in Rust.

# How to install feroxbuster?

if you are kali user you can install this tool by this command

sudo apt update && sudo apt install -y feroxbuster


if you use any other distribution of linux you can use this command

curl -sL [https://raw.githubusercontent.com/epi052/feroxbuster/master/install-nix.sh](https://raw.githubusercontent.com/epi052/feroxbuster/master/install-nix.sh) | bash


if you are a windows user you can use the follow command

Invoke-WebRequest [https://github.com/epi052/feroxbuster/releases/latest/download/x86\_64-windows-feroxbuster.exe.zip](https://github.com/epi052/feroxbuster/releases/latest/download/x86_64-windows-feroxbuster.exe.zip) -OutFile feroxbuster.zip

Expand-Archive .\feroxbuster.zip

.\feroxbuster\feroxbuster.exe -V


# How to use feroxbuster?

./feroxbuster -u [http://127.1](http://127.1) -x pdf -x js,html -x php txt json,docx

## this command works to:

## 1-run the tool

## 2 -x switch to determine the extension files you look for in the target.

## 3 -u switch to determine the URL of the target.

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —

# Now we can use our example to explain more about dirsearch , we will solve the following lab in portswigger.

## Lab: Information disclosure in version control history | Web Security Academy (portswigger.net)

# After we access our lab we will see the following page :

now it’s time to use dirseacrh to discover hidden and important paths.

we will write the following command to make the tool start working.

dirsearch -u [https://0a7c00ef0353b4dfc0837412007d00cd.web-security-academy.net/](https://0a7c00ef0353b4dfc0837412007d00cd.web-security-academy.net/)


Let’s analyse the result

first, we should know a little about http response codes.

200: The request succeeded.

400: bad request.

401: unauthorized request.

403: forbidden request.

404: page is not found.

You can read more about http status code by the following article

[HTTP response status codes — HTTP | MDN (mozilla.org)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)

here we have a directory called .git which may have important information to test

then when we try to access this

[Index of /.git (web-security-academy.net)](https://0a7c00ef0353b4dfc0837412007d00cd.web-security-academy.net/.git)

we can download this files using wget command

wget -r [https://0a4e000a03506291c1bbecf4009a00a3.web-security-academy.net/.git](https://0a4e000a03506291c1bbecf4009a00a3.web-security-academy.net/.git)


after downloading the .git directory

we can write this command to get the commit :

$git log

then we will use this command to get admin password

$ git show 7fb18d2c0eb6f25144685d6ba3b31be236daae23

now we can see admin password which is ytnpxh1on8v5hpzwsxbb

now it’s easy to login as a admin and delete Carlos account using administrator credentials

now the lab is solved successfully after using content discovery and we discover information disclosure vulnerability

I hope it help you to get some basic information about content discovery next i will write a write up about fuzzing tools thanks for reading.
