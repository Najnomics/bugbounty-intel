# Hey, I just finished OAuth 2 in Action by Justin Richer and Antonio Sanso — and from a security…

- **Source URL:** https://medium.com/@test.my.hack.v1/hey-i-just-finished-oauth-2-in-action-by-justin-richer-and-antonio-sanso-and-from-a-security-c3515d6409fc?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@test.my.hack.v1
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 14720)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Hey, I just finished *OAuth 2 in Action* by Justin Richer and Antonio Sanso — and from a security perspective, it’s genuinely excellent.**

If you’ve ever integrated with Google, GitHub, Facebook, or any modern API and wondered “how does this login/authorization magic actually stay safe?”, this book is the one that finally explains it properly.

### Why this book hits different for security folks

Most OAuth material online is either “how to talk to Google’s API” or dry RFC dumps. This one is different. The authors (especially Justin, who’s been deep in the IETF OAuth working group) walk you through the *why* behind the protocol, then show you how to build the pieces yourself, and finally spend a whole section on the common ways people screw it up.

The core idea is simple but powerful: OAuth is a **delegation protocol**. Think of it as the web’s version of a valet key. You can give an app limited access to your stuff without handing over your actual password. The app gets a token that represents the rights the user actually approved — nothing more.

They spend early chapters explaining why the old “just share your password with the third-party app” pattern was a disaster (credential theft, over-permission, no revocation, etc.).

### **What is OAuth 2.0?**

OAuth 2.0 is a delegation protocol, a means of letting someone who controls a

resource allow a software application to access that resource on their behalf without

impersonating them. The application requests authorization from the owner of the resource and receives tokens that it can use to access the resource. This all

happens without the application needing to impersonate the person who controls

the resource, since the token explicitly represents a delegated right of access. In

many ways, you can think of the OAuth token as a “valet key” for the web. Not all

cars have a valet key, but for those that do, the valet key provides additional security

beyond simply handing over the regular key. The valet key of a car allows the owner

of the car to give limited access to someone, the valet, without handing over full

control in the form of the owner’s key. Simple valet keys limit the valet to accessing

the ignition and doors but not the trunk or glove box. More complex valet keys can

limit the upper speed of the car and even shut the car off if it travels more than a

set distance from its starting point, sending an alert to the owner. In much the same

way, OAuth tokens can limit the client’s access to only the actions that the resource

owner has delegated.

For example, let’s say that you have a cloud photo-storage service and a photoprinting

service, and you want to be able to print the photos that you have stored in

your storage service. Luckily, your cloud-printing service can communicate with your

cloud-storage service using an API. This is great, except that the two services are run

by different companies, which means that your account with the storage service has no

connection to your account with the printing service. We can use OAuth to solve this

problem by letting you delegate access to your photos across the different services, all

without giving your password away to the photo printer.

Although OAuth is largely indifferent to what kind of resource it is protecting,

it does fit nicely with today’s RESTful web services, and it works well for both web

and native client applications. It can be scaled from a small single-user application

up to a multimillion-user internet API. It’s as much at home on the untamed wilds

of the web, where it grew up and is used to protect user-facing APIs of all types, as

it is inside the controlled and monitored boundaries of an enterprise, where it’s

being used to manage access to a new generation of internal business APIs and

systems.

And that’s not all: if you’ve used mobile or web technology in the past five years,

chances are even higher that you’ve used OAuth to delegate your authority to an application.

In fact, if you’ve ever seen a web page like the one shown in figure 1.1, then

you’ve used OAuth, whether you realize it or not.

In many instances, the use of the OAuth protocol is completely transparent, such

as in Steam’s and Spotify’s desktop applications. Unless an end user is actively looking

for the telltale marks of an OAuth transaction, they would never know it’s being used.1

This is a good thing, since a good security system should be nearly invisible when all is

functioning properly.

### The practical security gold

#### What I appreciated most as someone who cares about security:

- They build a simple but complete OAuth environment (client → protected resource → authorization server) so you actually *see* how the pieces fit.
- There’s an entire section (chapters 7–10) dedicated to common vulnerabilities:
- Client-side issues (CSRF, stolen credentials, open redirectors, authorization code theft)
- Protected resource mistakes (token replay, weak validation)
- Authorization server problems (session hijacking, redirect URI manipulation, client impersonation)
- Bearer token risks and how to harden them
- They cover the important modern extensions: JWT + JOSE, token introspection & revocation, dynamic client registration, and how OpenID Connect sits on top of OAuth for authentication.
- They also go into Proof-of-Possession tokens and TLS token binding — the stuff that starts to move beyond pure bearer tokens.

*The tone is pragmatic. They acknowledge that OAuth is flexible (which is both its strength and its danger). Just because the protocol allows something doesn’t mean you should do it. Best practices and anti-patterns are called out clearly.*

### Who should read it

- Backend / API developers who need to protect services
- Frontend or mobile developers integrating OAuth clients
- Security engineers who want to understand (and audit) real-world OAuth deployments
- Anyone who’s tired of cargo-cutting “just use the Google/Facebook SDK” without knowing what can go wrong

*The code examples are in Node.js/Express, but the concepts transfer cleanly to any language. The focus is on the protocol mechanics, not framework magic.*
