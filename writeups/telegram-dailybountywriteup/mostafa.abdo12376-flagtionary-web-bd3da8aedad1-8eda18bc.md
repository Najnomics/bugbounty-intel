# Flagtionary — Web

- **Source URL:** https://medium.com/@mostafa.abdo12376/flagtionary-web-bd3da8aedad1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250828195237/https://medium.com/@mostafa.abdo12376/flagtionary-web-bd3da8aedad1
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10682 (id 10682)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Flagtionary — Web

بسم الله الرحمن الرحيم

My name is Mostafa Abdelbaky. I work as a software engineer and love CTFs and bug hunting. **This is my first writeup.**

Today, I will tell you about CTF challenge on **CAT CTF 25 this** challenge called Flagtionary and second version called Flagtionary-Revenge.

**Team**: W3 1Nn0v473

*—* **Score**: 946 points

— **35th place**

**Player**: CyberDarsh

— **Score**: 542 points

First, preview challenge site which is a site to memorize the abbreviations by mapping them together (ex, TS -> Type Script)

While it is white-box challenge so I have access to the [source code](https://drive.google.com/drive/folders/1tYLGqvx-dkhpAo_ZFXVaV35AROm1Qc2-?usp=sharing).

**Our target is to retrieve the flag, which can be done by sending the “flag” word to the SQL query.**


After analyzing the code we will notice that we have the following obstacles.

1. This condition returns 400 response code if the input contains single quote `' OR`our input len is not 2 (this will prevent us from sending “flag”)

```
if "'" in word or len(word)!=2 :
  return abort(400)
```
2\. This function used to ensure that the input doesn’t include blacklisted data (which is “flag” word)

```
def blacklist_check(self,data):
  """Checks if any word of the blacklist exists in the user provided data"""
  if any(bad in item for bad in self.black_list for item in data):
      return False
  return True
```
3\. This function used to forbid sql queries

```
def security_check(self,data):
  """Checks if any SQL keyword appeared in the user provided data"""
  if not isinstance(data,str):
      data = " ".join(data)
  data = data.upper()
  if any(term in data.split() for term in self.sql_terms):
      return False
  else:
      return data
```
While analyzing the code we will noticed that the following function:

```
def prepare_query(self,query, data):
    if not isinstance(data, str):
        data = " ".join(data)
    query = query.replace("?",f"'{data}'")
    return query
```
Used to concatenate the data object if it isn’t a string (ex, list)

Note: Frameworks often receive data from web forms where multiple selections (checkboxes, multi-selects) submit as arrays (list). Converting to a space-separated string is a common approach.


but it isn’t reasonble in this app at all

Any way, after thinking we will notice that we can bypass first obstacle by sending list with 2 elements so

1\. len will be 2

2\. If we included `'` as a part of element the condition will not detect it

Great, now we can send data as following:

\[“first\_element”, “second\_element”\] instead of “word” using broxy 

(ex, burpsuit, caido, …)

Now we can send “flag” but it will be blocked by blacklist\_check() function

Focus more on the remaining obstacles and notice that security\_check() function check sql terms using this line

`if any(term in data.split() for term in self.sql_terms):`
Which splits the data with spaces **data.split()** and check if the splited parts included on sql\_terms so if we sent

`["fl'||'ag", "x"]`
This will treated on the sql as `'fl'||'ag' -> flag`

Lets try it 

boom! 

It worked and we have the flag!

But don’t forget!

This challenge has another version of it Flagtionary-Revenge

After looking at it we will notice that the only difference that this line:

`if any(term in data.split() for term in self.sql_terms):`
becames

`if any(term in data for term in self.sql_terms):`
Which closed the vuln that we used to inject the || to concatenate the flag word.

After thinking and tries I tried this simple payload.

`["'=0 -- ", ""] #'=0 --`
Query:

`SELECT meaning FROM dict WHERE word=''=0 -- '`
This is equivalent to

`SELECT meaning FROM dict WHERE (word = '') = 0`
SQLite evaluates: 

`(word = '') = 0`

to → `(false) = 0` # (if the word not empty)

to → `true` (since false equals 0 in SQLite)

so the condition will return true if the word not empty.

so it will return true for flag!!

lets try it

booooom its worked!!!
