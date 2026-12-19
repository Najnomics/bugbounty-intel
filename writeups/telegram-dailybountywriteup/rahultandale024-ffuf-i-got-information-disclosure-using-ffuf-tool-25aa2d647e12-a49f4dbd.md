# FFUF | I got information disclosure using ffuf tool

- **Source URL:** https://medium.com/@rahultandale024/ffuf-i-got-information-disclosure-using-ffuf-tool-25aa2d647e12?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260103082610/https://medium.com/@rahultandale024/ffuf-i-got-information-disclosure-using-ffuf-tool-25aa2d647e12
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12194 (id 12194)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# FFUF | I got information disclosure using ffuf tool

3 min read6 days ago

while hunting on university site i got information disclosure

target **student.university.edu**

`ffuf -u https://student.university.edu/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.html -mc 200,301`
/'\_\_\_\  /'\_\_\_\           /'\_\_\_\       

/\ \\\_\_/ /\ \\\_\_/ \_\_ \_\_ /\ \\\_\_/

\ \ ,\_\_\\ \ ,\_\_\/\ \/\ \ \ \ ,\_\_\

\ \ \\\_/ \ \ \\\_/\ \ \\\_\ \ \ \ \\\_/

\ \\\_\ \ \\\_\ \ \\\_\_\_\_/ \ \\\_\

\/\_/ \/\_/ \/\_\_\_/ \/\_/ v2.1.0-dev

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ :: Method : GET

:: URL :[https://student.university.edu/catalog/prop/FUZZ](https://student.university.edu/catalog/prop/FUZZ)

:: Wordlist : FUZZ: /usr/share/wordlists/dirb/common.txt

:: Extensions : .php .html

:: Follow redirects : false

:: Calibration : false

:: Timeout : 10

:: Threads : 40

:: Matcher : Response status: 200,301

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_catalog \[Status: 301, Size: 240, Words: 14, Lines: 8, Duration: 409ms\]

favicon.ico \[Status: 200, Size: 14846, Words: 19, Lines: 1, Duration: 364ms\]

on main site i got catalog and favicon.ico . catalog looks interesting

`ffuf -u https://student.university.edu/catalog/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.html -mc 200,301`
/'\_\_\_\  /'\_\_\_\           /'\_\_\_\       

/\ \\\_\_/ /\ \\\_\_/ \_\_ \_\_ /\ \\\_\_/

\ \ ,\_\_\\ \ ,\_\_\/\ \/\ \ \ \ ,\_\_\

\ \ \\\_/ \ \ \\\_/\ \ \\\_\ \ \ \ \\\_/

\ \\\_\ \ \\\_\ \ \\\_\_\_\_/ \ \\\_\

\/\_/ \/\_/ \/\_\_\_/ \/\_/ v2.1.0-dev

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ :: Method : GET

:: URL :[https://student.university.edu/catalog/FUZZ](https://student.university.edu/catalog/FUZZ)

:: Wordlist : FUZZ: /usr/share/wordlists/dirb/common.txt

:: Extensions : .php .html

:: Follow redirects : false

:: Calibration : false

:: Timeout : 10

:: Threads : 40

:: Matcher : Response status: 200,301

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_about.html \[Status: 200, Size: 6264, Words: 931, Lines: 133, Duration: 360ms\]

archive \[Status: 301, Size: 248, Words: 14, Lines: 8, Duration: 361ms\]

bin \[Status: 301, Size: 244, Words: 14, Lines: 8, Duration: 349ms\]

catalog.html \[Status: 200, Size: 727, Words: 50, Lines: 28, Duration: 358ms\]

feedback.html \[Status: 200, Size: 2880, Words: 297, Lines: 80, Duration: 410ms\]

help.html \[Status: 200, Size: 28045, Words: 3234, Lines: 569, Duration: 760ms\]

index.html \[Status: 200, Size: 725, Words: 50, Lines: 28, Duration: 341ms\]

index.html \[Status: 200, Size: 725, Words: 50, Lines: 28, Duration: 363ms\]

old \[Status: 301, Size: 244, Words: 14, Lines: 8, Duration: 408ms\]

prop \[Status: 301, Size: 245, Words: 14, Lines: 8, Duration: 354ms\]

in above directory bin , old was 403 forbidden prop was interesting

Press enter or click to view image in full size

`ffuf -u https://student.university.edu/catalog/prop/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.html -mc 200,301`
/'\_\_\_\  /'\_\_\_\           /'\_\_\_\       

/\ \\\_\_/ /\ \\\_\_/ \_\_ \_\_ /\ \\\_\_/

\ \ ,\_\_\\ \ ,\_\_\/\ \/\ \ \ \ ,\_\_\

\ \ \\\_/ \ \ \\\_/\ \ \\\_\ \ \ \ \\\_/

\ \\\_\ \ \\\_\ \ \\\_\_\_\_/ \ \\\_\

\/\_/ \/\_/ \/\_\_\_/ \/\_/ v2.1.0-dev

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ :: Method : GET

:: URL :[https://student.university.edu/catalog/prop/FUZZ](https://student.university.edu/catalog/prop/FUZZ)

:: Wordlist : FUZZ: /usr/share/wordlists/dirb/common.txt

:: Extensions : .php .html

:: Follow redirects : false

:: Calibration : false

:: Timeout : 10

:: Threads : 40

:: Matcher : Response status: 200,301

\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_format \[Status: 200, Size: 3237, Words: 483, Lines: 233, Duration: 498ms\]

help.html \[Status: 200, Size: 1570, Words: 234, Lines: 38, Duration: 352ms\]

index.html \[Status: 200, Size: 346, Words: 13, Lines: 24, Duration: 395ms\]

index.html \[Status: 200, Size: 346, Words: 13, Lines: 24, Duration: 431ms\]

pwd \[Status: 200, Size: 2097, Words: 2, Lines: 55, Duration: 368ms\]

sample.html \[Status: 200, Size: 6740, Words: 444, Lines: 241, Duration: 418ms\]

test.html \[Status: 200, Size: 2703, Words: 232, Lines: 50, Duration: 371ms\]

TODO \[Status: 200, Size: 537, Words: 101, Lines: 20, Duration: 319ms\]

i opened one by one but pwd hits different . i opened in browser encoded password

Press enter or click to view image in full size

I made a poc and sent to there email i didn’t received any reply from them 24 hours later bug has been patched .

Press enter or click to view image in full size
