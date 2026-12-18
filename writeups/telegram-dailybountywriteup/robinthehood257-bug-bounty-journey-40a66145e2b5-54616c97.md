# BUG BOUNTY JOURNEY

- **Source URL:** https://medium.com/@robinthehood257/bug-bounty-journey-40a66145e2b5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221219103726/https://medium.com/@robinthehood257/bug-bounty-journey-40a66145e2b5
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1140 (id 1140)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# BUG BOUNTY JOURNEY

**BBJ-101:**

#Intro to Web Application>>

# Part Two:

In the last article we took a broad overview of what what applications are, how they work, which protocols they use and what types of tools and technologies involved in this context.

Today we’re going to dive into more specific topics with more focus on the ones related to *Bug Bounty* as well as *Penetration testing****.*** Even if you’re interested in any of them you would be able to follow along.

just one more thing! >>

||\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_||

*“side note before we start, I’d be glad if you followed me on social media to make some connection space where we share knowledge and expertise, ideas and write- ups, or just enjoying more collaborative engaging with the community with those likes and sharing stuff. So I’ll be share my links at the bottom of this article”.*

*— — — — LET’S DIVE IN>>*

**HTTP Requests :**

**HTTP Request Anatomy:**

- ***A request line:***

*which where the browser specify the method to be used. in the case above; a GET method. this is the most common method used by browsers/users,here basically your browser/you tell the server to GET (retrieve) the data specified after this method. Lastly the line ends with an specification of the protocol name and version.*

*“note that GET methods retrieve data as read-only! this means you can’t modify the data that you’ll get from the server as a response. you can think of it like a low permission method it’s main job is to get the data requested (specified in the URI) and render it on a user browser whenever that user is allowed to interact with it”.*

*There are many methods that could possibly be used with different permissions, but we’ll get on that later on.*

- ***A set of header fields:***

*Headers are metadata that are sent in the request to provide further information about the request. as you can see in the image above, this section tells the server where to find that data with Host: header which indicate the domain namely the website.*

*Other headers include:*

- ***Accept:*** *indicates the file types accepted and expected by the browser.*
- ***Accept-Language:*** *indicates which language will be accepted and expected by the browser.*
- ***Accept-Encoding:*** *indicates the Encoding type accepted and expected by the browser.*
- ***User-Agent:*** *which obviously indicate to browser kind. There are also other* ***headers*** *that we might see, but for now let’s just stick with those.*
- ***A body, which is optional:*** *this section is crucial because it could contain any content from username and password (in login scenario), or any other user input. in real world the values in section are usually* ***hashed*** *or encrypted.*

**HTTP Response:**

**HTTP Response Anatomy:**

- ***Status line:*** *here the line starts with the protocol name and version, then it describe the request status, if it was successful you’ll see the code* ***200*** *with* ***OK*** *status. If not, there must be an error, then you probably see* ***300s*** *or* ***400s ..****etc followed by their status(e.g “****301*** *Moved Permanently”, “****404*** *Not Found”,* ***“502*** *Bad Gateway”) ;more on those status later.*
- ***Header:*** *just a bunch of headers as same as request headers.*
- ***Body, optional:*** *this section is separated from headers section by an empty line.It contains the body of the response; in this case an HTML element.*

tbc…

*Twitter: @Robinhood257*

*FaceBook: Robin TheHunter | Link: shorturl.at/fSU02*

*ctrl+c, ctrl+v them to get along.*

**See You Next Time.**
