# Beyond Web Caching Vulnerabilities

- **Source URL:** https://medium.com/@0xAwali/beyond-web-caching-vulnerabilities-c617d8cdbb85?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251218030431/https://medium.com/@0xAwali/beyond-web-caching-vulnerabilities-c617d8cdbb85
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7024 (id 7024)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Beyond Web Caching Vulnerabilities

Hi In this write-up , I’m going to explain web caching vulnerabilities in more details and put some concepts together .

*Before diving into web caching vulnerabilities , let’s first see how caching works in a web application using a CDN, such as Akamai , Cloudflare etc*


## 💬 Just

*Cache server is CDN OR Front-End server Web server is Back-End server OR Framework etc*


1️⃣ User send a request to web server

2️⃣ Cache server receive a request AND generate cache key AND check if there any match if **no**

3️⃣ Cache server modify a request AND send it to web server

4️⃣ Web server receive a request AND replay a response to cache server

5️⃣ Cache server check if a response **CACHEABL**E **OR NOT**

6️⃣ Cache server replay a response to user

1️⃣ User send a request to web server

2️⃣ Cache server receive a request AND generate cache key AND check if there any match if **yes**

3️⃣ Cache server sometimes modify some metadata e.g. cache timing 

4️⃣ Cache server replay a response to user

*So now , if you notice that your request has a cache key that exists on the cache server , you will not interact with the web server instead , you will interact with the cache server .*


**⚠️ Therefore , before starting to test web cache vulnerabilities , you need to make sure that every request has a different cache key**

*Cache Buster :*

*technique used to force the cache server to load the most recent version of a response from web server*

**⚠️ So to implement cache buster , you need to know what is a cache key**

*Cache Key :*

unique identifier for a request in the cache server e.g.


## 1️⃣ Akamai

## 2️⃣ Cloudflare

## 🎁 **Cache buster by using burpsuite** session handling

**⚠️ Invoke the extension handler : Randomizer**

```
from burp import (IBurpExtender, ISessionHandlingAction)
import re
import string
import random
# String which is replaced with random token
randomNUMBER = "#RANDOMNUMBER#"
class BurpExtender(IBurpExtender, ISessionHandlingAction):
    def registerExtenderCallbacks(self, callbacks):
        self.callbacks = callbacks
        self.helpers = callbacks.getHelpers()
        callbacks.setExtensionName("Randomizer")
        self.callbacks.registerSessionHandlingAction(self)
        self.out = callbacks.getStdout()
        self.randomNUMBER = re.compile(randomNUMBER)
        random.seed()
    ### ISessionHandlingAction ###
    def getActionName(self):
        return "Randomizer"
    
    def performAction(self, currentRequest, macroItems):
        request = self.helpers.bytesToString(currentRequest.getRequest())
        NUMToken = str(random.randint(111111111,999999999))
        request = self.helpers.stringToBytes(self.randomNUMBER.sub(NUMToken, request))
        currentRequest.setRequest(request)
```
## 🔁 Web Caching Vulnerabilities Researches !

*Dynamical Cache Response :*

*Response becomes cacheable based on user information e.g. CSRF token OR user input such as query parameters OR headers etc*

## 🛢️ *Response* Cacheable **OR NOT**

*A response becomes cacheable based on certain configurations OR the default behavior of the CDN itself e.g. HTTP Error Responses*


## 1️⃣ Akamai

## 2️⃣ Cloudflare

## 3️⃣ Fastly

## 🎁 Burpsuite AND Reshaper extension

**⚠️ Configure burpsuite to add custom columns e.g.**

*Age Cf-Cache-Status X-Cache*


**⚠️ Configure reshaper extension to highlight cacheable response**

## 🎁 CDN debugger

*Fortunately some CDNs using headers to debug request AND response e.g.*

*1️⃣ Akamai*

*Pragma: akamai-x-check-cacheable,akamai-x-cache-on*
*2️⃣ Fastly*

*Fastly-Debug: 1*

**⚠️ based on your response data , you will know whether the response becomes cacheable or not .**

*Vary header is a response header tells our that a particular header or headers from the request used to make the cache key .*


## **⚠️** Cache Duration Doesn’t Matter !

*If your response is cached for five seconds or less , you can use Burp Suite Intruder with NULL payloads to build a POC .*


## 🌐 Portswigger Web Security Academy !

**In case you want to test and explore all web caching vulnerabilities after reading this write-up , I recommend portswigger web security academy**

## 🪲 Web Caching Vulnerabilities

*after identifying dynamic cacheable responses and analyzing which ones you will test first , you will proceed with this .*


## 1️⃣ Send a request to burpsuite intruder 

2️⃣ Start fuzzing headers to get unkey headers

## 🎁 Your Headers

*while fuzzing headers let your wordlist contains :*

*1️⃣ Title case X-Forwarded-Host*

*2️⃣ Uppercase X-FORWARDED-HOST*

*3️⃣ Lowercase x-forwarded-host*

*4️⃣ Convert — to \_ X\_Forwarded\_Host*

*5️⃣ Space before : X-Forwarded-Host :*

*6️⃣ Double Header X-Forwarded-Host X-Forwarded-Host*


## ⚠️ No unkey headers !

*Sometimes web applications include marketing campaign parameters that are used to track a campaign’s success but not using in cache key e.g. ( utm\_.\* | gclid | gdftrk | \_ga | mc\_.\* | trk\_.\* | dm\_i | \_ke | sc\_.\* | fbclid )*


*Fortunately Akamai let us know the cache key e.g.*

*1️⃣ Akamai*

*Pragma: akamai-x-get-true-cache-key*

## 3️⃣ Start fuzzing query to get unkey parameter

## ⚠️ No unkey query parameter !

## 4️⃣ Handling GET method with a body !

## ⚠️ No Fat GET !

### ⚠️ ***Here’s how it works***

## 5️⃣ Handling unencoding of special characters ?!

## ⚠️ Nothing works !

## ⚠️ Don’t worry , I will write in detail whether unkey header OR unkey query works .

## 6️⃣ Can I use ../ OR ..%2F OR %2E%2E%2F etc ?!

### ⚠️ Static Cache Response OR Dynamic Cache Response !

*Some web administrator configure CDNs to cache e.g. path/\* so we can use this to cache something not cacheable e.g. user info OR self-XSS*


## 🎁 There is a path traversal , now what ?!

*You can use it to cache sensitive information OR exploit self-XSS*


## ⚠️ Nothing works again ?!

## ⚠️ THIS IS NOT THE END , I’ve JUST Started ❗

## ⚠️ I have sensitive response OR self-Bugs so what ?!

## ⚠️ Cache Deception

*technique used to trick the cache server to cache uncacheable response e.g. sensitive response OR self-Bugs*


## ⚠️ Tricks require the knowledge !

## 1️⃣ Akamai

## 2️⃣ Cloudflare

## ⚠️ Dynamic status

*Response not suitable for caching but try to trick cache server to be cacheable .*


## 7️⃣ Can I use .js OR file.js OR /.js OR /file.js etc ?!

*a lot of RESTful APIs return user information in their responses*


## ⚠️ Cloudflare Cache Deception Armor

## 🤔 What if Content-Type NOT exist ❓

*How cloudflare will handle our reponse if Content-Type header NOT exist ? I’m gonna let it to you*


## ⚠️ NO .js OR file.js OR /.js OR /file.js etc so what ?!

## ⚠️ **Delimiter**

*Specify boundaries between different elements in URLs e.g. ; OR %00 OR %0d OR %0a OR %09 etc .*


## ⚠️ Delimiter Discrepancies

***Discrepancies in how the cache and origin server use characters and strings as delimiters can result in cache deception*** .


## ⚠️ Delimiter discrepancies ***lead to cache deception***

*if there is a delimiter I can trick a cache server to cache uncacheable response .*


## 8️⃣ Can I use ; OR %00 OR %0d OR %0a etc ?!

## 𝕏 \_ayoubfathi\_ ChatGPT ATO 🔥

## ⚠️ Delimiter discrepancies AND Path traversal

*If there’s a delimiter but I can’t trick the cache server into caching content based on static extensions , can I still trick the cache server ?!*


## ⚠️ How delimiter discrepancies AND path traversal ?

## ⚠️ Delimiter discrepancies AND Path traversal lead to cache deception

*if there is a delimiter discrepancies AND Path traversalI can trick a cache server to cache uncacheable response .*


## 9️⃣ Can I use ../ OR ..%2F with ; OR %00 OR %0d etc ?!

## 👀 Web Caching Vulnerabilities Testing Steps❗

*Follow these steps while solving portswigger web security academy labs*


## 1️⃣ Start fuzzing headers to get unkey headers

*Is there any hidden header ?*


## 💬 Rate Limited

*Limit you concurrency e.g. 1 request for a second AND add 50 headers for every request etc*


## 2️⃣ Start fuzzing a cookie header

*Is there any hidden a cookie parameter ?*


## 💬 Rate Limited

*Limit you concurrency e.g. 1 request for a second AND add 50 parameters for every request etc*


## 3️⃣ Start fuzzing query to get unkey parameter

*Is there any hidden query parameter ?*


## 💬 Rate Limited

*Limit you concurrency e.g. 1 request for a second AND add 50 parameters for every request etc*


## ⚠️ Skip Handling GET method with a body

## ⚠️ Skip Handling unencoding of special characters

## 4️⃣ Cache server configured to cache path/\* ?!

*Try to see how cache server cacheable e.g. path/\* OR \*.staticExtension etc*


## 5️⃣ Can I use ../ OR ..%2F OR %2E%2E%2F etc ?!

*Is there any path traversal ?*


## 💬 Bypass WAF

*URL encoding , Double URL encoding , Unicode etc*


## 6️⃣ Can I use .js OR file.js OR /.js OR /file.js etc ?!

*If there endpoint return user information and there cache server , can I trick cache server AND web server to let it cacheeable ?*


```
user.FUZZ
user/.FUZZ
user/;.FUZZ
```
## 7️⃣ How Cache AND Web server handle %00 — %FF ?!

*If there endpoint return user information , I’m gonna see how cache AND web server handle %00 — %FF !*


## ⚠️ Try useing something different than JS extension

## 💬 Rate Limited

*Limit you concurrency e.g. 1 request for a second*


```
user\xFUZZ
user\xFUZZ.js
user%FUZZ
user%FUZZ.js
user%25%FUZZ
user%25%FUZZ.js
user%25%25%FUZZ
user%25%25%FUZZ.js
user%FUZZ%FUZZ
user%FUZZ%FUZZ.js
```
## ⚠️ There are unkey headers !

*What is gonna happen if there is unkey header used by web server AND there is cache server ?!*


## 1️⃣ Cross-Site Scripting XSS

*Usually unkey header with cache server lead to Stored-XSS if there isn’t sanitizing OR arbitrary file loading*


## 2️⃣ Stored Open Redirection

*Sometimes unkey headers with cache server lead to Stored Open Redirection*


## 💬 Redirection AND Delimiter Discrepancies

*If you are BB hunter you gonna face targets using XFH while Redirection*


## 3️⃣ Denial Of Service DOS

*The most well-known cache poisoning class in BB , Is popular because it’s easy , just make a resources inaccessible e.g. cacheable error status codes OR empty response etc by using an unkeyed header .*


## ⚠️ Header SIZE Discrepancies ?!

*What if web server using header size smaller than cache server ?*


## ⚠️ Cache server OR Web server ?!

*Sometimes adding invalid haeder e.g. \: OR Connection: Host OR Upgrade: BB etc in request will cause error but it will cache too so which responsible for the error ? I’m gonna let it to you*


## ⚠️ NO unkey headers but there is unkey ***query*** !

*What is gonna happen if there is unkey query e.g. \_method used by web server AND there is cache server ?!*


## ⚠️ Execlude query string from a cache key ?!

*Yes , some CDNs allow you to exclude query strings. e.g*


## 1️⃣ Akamai

## 2️⃣ Cloudflare

## 1️⃣ Cross-Site Scripting XSS

*Exclude query parameter can lead to Stored-XSS if there isn’t sanitizing*


## 2️⃣ Denial Of Service DOS

*what if \_method parameter NOT in cache key ?!*


## 🤔 OUT OF THE BOX ?! CONNECT Topics Together

*I DON’T HAVE MY OWN ENVIRONMENT TO TEST OR TRY so all these are theoretical BUT it should works based on what I Learned ❗*


## 1️⃣ HTTP Version AND Cache Key

*While reading the documentation , it wasn’t clear whether the HTTP version is used in the CDN’s cache key or not . However if CDNs ignore the HTTP version , it could lead to a DOS .*


## 2️⃣ Parsing HTTP Header Discrepancies ?!

*After HTTP request smuggling attacks , many researchers shared information on how Front-End and Back-End systems parse HTTP headers , So any discrepancie between themcould lead to a DOS .*


## 3️⃣ HTTP/2 Downgrading ?!

*HTTP/2 downgrading could lead to a DOS .*


## 📚 Resources AND Practice Labs

## 1️⃣ Web Cache Poisoning

*1️⃣.1️⃣ https://portswigger.net/research/practical-web-cache-poisoning*

1️⃣.2️⃣ *https://portswigger.net/research/web-cache-entanglement*


## 🌐 Online Practice Labs

*1️⃣ https://portswigger.net/web-security/all-labs#web-cache-poisoning*


## 2️⃣ Web Cache Poisoning Denial of Service

*2️⃣.1️⃣ https://cpdos.org/*

2️⃣.2️⃣ *https://portswigger.net/research/responsible-denial-of-service-with-web-cache-poisoning*

2️⃣.3️⃣ *https://youst.in/posts/cache-poisoning-at-scale/*

2️⃣.4️⃣ *https://zhero-web-sec.github.io/research-and-things/nextjs-and-cache-poisoning-a-quest-for-the-black-hole*


## 3️⃣ Web Cache Deception

*3️⃣.1️⃣ https://www.usenix.org/conference/usenixsecurity20/presentation/mirheidari*

3️⃣.2️⃣ *https://www.usenix.org/conference/usenixsecurity22/presentation/mirheidari*

3️⃣.3️⃣ *https://portswigger.net/research/gotta-cache-em-all*


## 🌐 Online Practice Labs

*1️⃣ https://portswigger.net/web-security/all-labs#web-cache-deception*
