# Regular Expressions (RegEx)

- **Source URL:** https://medium.com/@mahmoudayman201571/regular-expressions-regex-418b81378334?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251105134939/https://medium.com/@mahmoudayman201571/regular-expressions-regex-418b81378334
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11612 (id 11612)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Regular Expression (RegEx)

3 min readOct 27, 2025

**الحمد لله الذي أنشأ وبرى، وخلق الماء والثرى، وأبدع كل شيء وذرى،أشهد أن لا إله إلا الله وأن محمدًا عبده ورسوله المبعوث رحمةً في أُم القُرى**

I’m Mahmoud Aboyousef and my nickname is **Notme201571**

Today I’ll share about Regular Expressions and walk through some labs on [appsecmaster.net](https://appsecmaster.net). We’ll cover:

- What are regexes ?
- Regex syntax and structure
- Tips and mistakes
- Common bypass techniques
- How to mitigate regex vulnerabilities ?

**What are regexes ?**


It’s a pattern-matching language used to search, validate, and manipulate text based on specific patterns. Powerful but dangerous if misused!

**Regex Syntax and Structure**


```
.          # Any single character
\d         # Digit (0-9)
\w         # Word character (a-z, A-Z, 0-9, _)
\s         # Whitespace
[abc]      # Any of a, b, or c {"acb" works}
[^abc]     # none of a, b, or c {"abc" doesn't work but "hello" works}
..
^          # Start of string or line
$          # End of string or line
\A         # Start of string only
\z         # End of string only
\b         # Word boundary
..
*          # Zero or more
+          # One or more  
?          # Zero or one
{3}        # Exactly 3
{3,}       # 3 or more
{3,5}      # Between 3 and 5
```
```
let us take an example regex for email validation :
 r'^[a-zA-Z0–9._%+-]+@[a-zA-Z0–9.-]+\.[a-zA-Z]{2,}'
what does this do?
1.it ensures that before the "@" you can type any letter [a-zA-z],
number [0-9] or even special character [._%+-] --> 
2. then @ 
3. then any letter or number [a-zA-Z0-9.-]
4. then dot "." 
5. then any word consists of 2 or more letters [a-zA-z]{2,}
user1@gmail.com    ✅
user2+5@gmail6.com ✅
user3@gmail.f      ❌
```
**Tips and mistakes**


1. don’t forget to escape the dot “.” by using “\.”
2. don’t forget to use the dollar sign “$” at the end of the string
3. if you are validating a url or specific value use “\A” instead of “^” for the beginning and “\z” instead of “$” for the end of the string

### 4. The ^ $ vs \A \z Disaster (RegEx Flow 4)

```
import re
# ❌ VULNERABLE - Newline attack 
 pattern_weak = r'^https:\/\/test\.com$'
 attacker_input = "https://test.com\nevil.com"
 print(re.match(pattern_weak, attacker_input))  # MATCH! Security breach!
it matchs the regex but redirect to evil.com and may causes critical vulnerabilities
like CORS Misconfiguration Or Host header attack which lead to ATO and more
..
why this happen? 
 because ^ and $ check for the line not the string and as you see the first line
 matchs the regex "https://test.com" which redirect to test.com but the whole
 string redirect to evil.com
# ✅ SECURE - No newline bypass
pattern_strong = r'\Ahttps://test\.com\z'  
print(re.match(pattern_strong, attacker_input))  # None - Safe!
To simplify it
 "^" and "$" are line oriented can 
 "\A" and "\Z" are string oriented 
```
**Common bypass techniques**


### **1 . RegEx Flow 1**

```
Vulnerable RegEx:
 r'^[a-zA-Z0-9]+\.(jpg|jpeg)'
Explaination:
 The input should start with any letter "^[a-zA-Z0-9]" then add a dot ".jpg" or ".jpeg"
Mistakes:
 The mistake is no ending required "$" so any kind of ending matches the regex
Bypass:
 image.jpg.malicious
Mitigation:
 r'^[a-zA-Z0-9]+\.(jpg|jpeg)$'
```
### 2 . RegEx Flow 2

```
Vulnerable RegEx:
 r'^https:\/\/.*appsecmaster\.net$'
Explaination:
 The input should start with "https://" then an unscaped dot "." then
 any letter because of "*" then appsecmaster then ".net" 
Mistakes:
 1. The dot hadn't escaped so any character can replace it "c r - + * ? $ "
 2. The asterisk sign "*" is mishandled 
Bypasses:
 https://evil.com/appsecmaster.net  > evil.com
 https://evil.com?appsecmaster.net  > evil.com
 https://evil.com?redirect=appsecmaster.net  > evil.com
 https://evilappsecmaster.net       > another domain (evilappsecmaster)
 https://evilxappsecmaster.net      > another domain (evilxappsecmaster.net)
Mitigation:
 r'^https:\/\/(?:[A-Za-z0-9-]+\.)*appsecmaster\.net$'
```
### 3 . RegEx Flow 3

```
Vulnerable RegEx:
 r'^https:\/\/www.appsecmaster\.net$'
Explaination:
 The input should start with https:// then "www" then an unscaped dot "." 
 then appsecmaster then a scaped dot "." then "net"
Mistakes:
 The mistake is the dot hadn't escaped so any character can replace it "x f - + * ? $ "
Bypasses:
 https://www-appsecmaster.net
 https://wwwfappsecmaster.net
 and so on 
Mitigation:
 r'^https:\/\/(www\.)?appsecmaster\.net$'
```
