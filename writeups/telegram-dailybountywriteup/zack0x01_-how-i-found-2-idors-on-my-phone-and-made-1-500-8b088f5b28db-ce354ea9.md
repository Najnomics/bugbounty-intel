# How I Found 2 IDORS on My Phone and Made $1,500

- **Source URL:** https://medium.com/@zack0x01_/how-i-found-2-idors-on-my-phone-and-made-1-500-8b088f5b28db?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240529124637/https://medium.com/@zack0x01_/how-i-found-2-idors-on-my-phone-and-made-1-500-8b088f5b28db?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6239 (id 6239)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hey Hackers, this is zack0x01. In today’s article, I’ll share how I found two instances of Insecure Direct Object References (IDORs) on my phone, leading to a bounty of $1,500.

I was relaxing on the beach of a beautiful island in Bali with my friends when I received a notification from the HackerOne program. It informed me that one of my reports had been closed as informative.

Excited to delve deeper into bug hunting, I couldn’t wait to return home and explore more vulnerabilities within this program , so i used my phone :).

## **Understanding the Target**

To get started, I typically use a Google dork like \`”site:target.com about”\` or simply search \`”target.com”\` on Google to gain insights into the company’s website. Once on the app’s main page, I explored its functions to identify areas for testing.

## **Testing Application Functions**

My initial focus was on the login function, where I attempted to bypass authentication using various OAuth techniques such as Google or Facebook authentication. Additionally, I disabled email permission sharing to the app. After this, I attempted to add a victim’s email without verification. For more details on this bypass technique, you can refer to this \[blog article\]([https://medium.com/@Land2Cyber/10-techniques-for-bypassing-authentication-in-web-applications-27b2ceee6a76](https://web.archive.org/web/20240529124637/https://medium.com/@Land2Cyber/10-techniques-for-bypassing-authentication-in-web-applications-27b2ceee6a76)).

As I was only using my phone, I couldn’t access Burp Suite, so I proceeded with testing without it.

## Content Discovery

To discover more endpoints, I logged into my VPS using Termux or “JuiceSSH — SSH Client” and utilized tools like Gauplus, Waybackurls, and Waymore. I used commands like:

cat subs.txt | waymore | tee ends00.txt

cat subs.txt | gauplus | tee ends01.txt

cat subs.txt | waybackurls | tee ends03.txt


Additionally, I employed Katana, another useful project available \[here\]([https://github.com/projectdiscovery/katana](https://web.archive.org/web/20240529124637/https://github.com/projectdiscovery/katana)).

After removing duplicate URLs and identifying active ones, I stumbled upon an API URL that led me to sensitive information like email addresses and names.

remove duplicate urls and look for active one:

cat ends\* | sort | uniq | httpx | tee Aends.txt


while checking the endponts that i’ve found i notice and API url was something like :https://target.com/api/settings/settings?classKey=231, i went to chrom browser and opened the urls and i’ve found the reponse containing something like :

{“useopenedge”:false,”email”:”[email@victimemail.com](https://web.archive.org/web/20240529124637/mailto:email@victimemail.com)”, “firstname”:”john” , “lastname”:”doe”, “billphonenumber”:”444–654–2544"}

and when you modfiy ?classKey= you get an other user data , without any authentification ,i could’ve report it right away , but i kept looking for other urls they might disclose some other information too: 

so using this command :

cat Aends.txt | grep “/api” | tee apis.txt


i find all the api paths , while opening them some share 404 and some are just text files

## Using AI to find all API json responses :

To streamline the process, I utilized a bash script that crawled through URLs and filtered for JSON responses. Here’s the script:

#!/bin/bash

\# Function to check if a string is valid JSON

is\_valid\_json() {

echo “$1” | jq . >/dev/null 2>&1

}

\# Create a file to store the results

touch json\_results.txt

\# Loop through each URL in apis.txt

while IFS= read -r url; do

# Send a GET request to the URL and store the response in a variable

response=$(curl -s “$url”)

\# Check if the response is valid JSON

if is\_valid\_json “$response”; then

echo “URL $url has a valid JSON response:” >> json\_results.txt

echo “$response” >> json\_results.txt

else

echo “URL $url does not have a valid JSON response.” >> json\_results.txt

fi

done \< apis.txt


After running the script, i got all the api with a json format and I discovered more private data like full addresses and zip codes , ssn , settings configurations .

## POC Time

I decided to create a website with a search engine where users could input a user ID and retrieve all their data. Combining the API endpoints I found, I developed this application and uploaded it to \`mydomain.com/poc\` to demonstrate its impact.

the result was something like :

I also utilized ChatGPT to assist in creating the report, which I submitted on 20/05/2024.

The report was reviewed and rewarded the following day with a bounty of ( ( 750$ X 2 ) 1,500$.

Severity => medium

Thank you i hope you enjoyed it :)
