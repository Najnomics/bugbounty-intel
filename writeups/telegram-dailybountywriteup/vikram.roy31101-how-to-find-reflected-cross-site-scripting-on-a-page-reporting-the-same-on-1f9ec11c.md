# Finding Reflected Cross site Scripting  & Reporting the same.

- **Source URL:** https://medium.com/@vikram.roy31101/how-to-find-reflected-cross-site-scripting-on-a-page-reporting-the-same-on-platforms-dbb413bf1254?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905084353/https://medium.com/@vikram.roy31101/how-to-find-reflected-cross-site-scripting-on-a-page-reporting-the-same-on-platforms-dbb413bf1254
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10134 (id 10134)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi this is Demsec, this is my first post on “How to find Reflected Cross site Scripting on a page & Reporting the same on platforms like HackerOne OpenBugbounty etc. (No Ai/Chatgpt used)”

Over the 1.5 years of my bug bounty journey I have developed key XSS testing strategies that I’m sure will help all of you find them because there are still “a lot” of them in the wild that have been undiscovered.

I will be breaking the different phases of Finding, exploiting and reporting the most common XSS bug Reflected Cross Site Scripting :-

1. Finding Input Fields :- A general rule of thumb is that to find XSS bugs you need to find all input fields that exist on the website/platform you’re currently researching on. The basic idea is to look for input fields that have not been sanitised allowing for easy html rendering (The First XSS bug to look for & the easiest one to detect is The Reflected Cross Site Scripting). Once we find these input fields we must “observe” that if we are able to have any “reflections” on the page of the data entered within the input field that there are reflections within the page context (A similar or duplicate output of the input text within the page context).
2. Testing phase :- Inorder to find whether the website is vulnerable assuming since we are able to see these reflections within the page context from where we had inputted text we now send different “payloads” to confirm our findings (Will discuss this below). The first type of payload that is generally used consists of using of “polyglots” (Polyglots are a combination html text that help in closing out html elements inorder to have our payload execute.) An example of the use of polyglot in our payload context is :-

`word"><s>payload</s>`
We can see the random text “word” followed by “> this is a polyglot to help close the html element if there is any such as if there were to be an element such as \<b>word\<b “>\< This would close it.

Another part of the testing phase is as you can see the use of \<s> tags (Strikethrough). These tags are used as a way to inject html into the html context of the page inorder for us to see html rendering of the same concluding our successful testing phase of finding a “potential” Reflected XSS if there were to be any (Please note).

Quick Note :- Why would you use \<s> tags and not just use the script tags. The reason is “time” It is a heavily controversial topic but XSS is one of those bugs that require quick hunting and reporting since they are usually the “first bugs” targetted by security researchers on platforms such has H1, bugcrowd etc.

3\. Exploiting Phase :- Since we have now concluded that there are reflections, and there is html rendering we are able to then not only confirm that our polyglot closes the html context but the site also renders the payload without any WAFs blocking therefore, we can then modify the payload so as to execute javascript which will then be a medium to high severity bug based on reporting of the findings.

`word"><ScRiPt>prompt(1)</ScRipT>`
If the Above payload renders perfectly and the javascript is executing there will be a popup with a prompt with “1" indicating a successful payload and a valid Reflected XSS finding.

4\. Reporting :- Once we’re able to find a valid finding we then must either report the same or responsibly disclose if not listed on any platforms.

The key takeaway is while there are 2 ways to communicate this valid finding either through reporting to a triage team or through contacting the “right” authority of that organization, we must be proficient in contacting through both of these mediums, since these are the only ways we can communicate our valid findings. Then there are some who cannot get past the helpdesk therefore it must be our agenda to talk to the right authorities within that organization and to the right person.

In terms of Report writing we must be able to verify our findings every 80 minutes and use AI to help us create “Templates” which would allow us to then report our findings in the best way and the quickest way possible or to write them manually with as much POC as we can gather that is relevant to our findings.

If through my guide I was able to help my dear friend find a Reflected XSS or if there are any doubts regarding the same you can contact me through my socials and do check out my repositories listed below they will definitely help you in your journey :-

GitHub : https://github.com/Demgainschill

H1 : https://hackerone.com/demsec?type=user

https://www.reddit.com/u/Flipup556/s/NPBYYPvtpK

Nugget: Check out my GitHub repository “Gargantula” allowing users to create various payloads from a single payload type. (Highly recommended)

Till next time I hope this makes your day and was valuable information to embark you my dear friend on your journey.
