# scotthelme-how-my-internet-spaceship-got-pwned

- **Source URL:** https://scotthelme.co.uk/how-my-internet-spaceship-got-pwned/
- **Fetched:** 2026-12-18
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

I've been playing EVE Online since January 2006. My main is coming up on 21 years old, has a little over 483 million skill points and, for a good few years, I was a Fleet Commander for a large alliance in Providence. I don't get on anywhere near as much as I used to, but I still have a soft spot for internet spaceships, so when an email from EVE landed on Saturday morning, I sighed and opened it.

We're writing to inform you that a security incident exposed information that links your EVE Online characters to your account, email address and real name.

Well, that's not great!

### What happened?

The notice was pretty clear about what was taken and roughly how it was taken. On Saturday 5 December, a third party "obtained an internal credential for our login service from one of our websites" and used it to "collect account information at scale". The information taken included email addresses, account usernames and character names for most accounts, with full names and dates of birth also exposed for some accounts, particularly those created before June 2019. Fenris spotted it on Wednesday 9 December and shut it down the same day. Passwords and payment details weren't involved, and they've seen no sign of anyone touching characters, assets or ISK.

For me, having my name attached to my characters isn't a big deal, my name is hardly a secret. For a lot of EVE players though, this is a *really* big deal. First, I want to talk about that one phrase in the notice, because it's pretty much my day job.

from one of our websites

A credential obtained from a website could quite easily be a credential that the website is inadvertently sending to everyone who visits it. I spend a lot of my time looking at the JavaScript that websites send to their visitors, so naturally, I went looking for a login credential in the JavaScript that EVE's websites send to theirs.

I was worried that this sounded like the same style of issue that caused the [Manchester Airports Group](https://scotthelme.co.uk/no-hacking-required-manchester-airports-group-data-breach/?utm_source=chatgpt.com) breach that I recently uncovered, and I wasn't wrong.

### Found it!

I couldn't find the exposed credential on EVE's websites today, which is what you'd expect if they'd closed the hole, so what I needed was the JavaScript they'd been serving *before* the breach.

I pulled together a little history of the JavaScript files that the EVE, EVE Vanguard and Fenris websites had served, and started searching through them. A lot of these sites are built on Next.js (as their `x-powered-by` headers tell us), so I knew roughly what I was looking at.

Most of it was exactly what you'd expect, but there was one file that stood out. On `developers.eveonline.com`, the JavaScript file that contains the site's layout, which is loaded on every single page, including the homepage, contained the configuration that the site uses to log people in with their EVE account. Here's the bit that caught my eye, with the secret redacted by me:

```
let i1 = "https://login.eveonline.com",
    i2 = `${i1}/v2/oauth/authorize`,
    i3 = `${i1}/v2/oauth/token`,
    i6 = `${i1}/oauth/verify`,
    i4 = "wwwdevelopers",
    i8 = "kdSF•••••••";   // 11 characters, redacted
```
A little further down, those values get handed to the sign-in provider:

```
providers: [{
  authorization: {
    params: {
      scope: "user developers cisservice.customerRead.v1 mammonservice.userDataRead.v1 vgs.marketAccess.v1",
      ...
    }
  },
  clientId: i4,
  clientSecret: i8,
  client: { client_id: i4, client_secret: i8 },
  ...
}]
```
That's a client ID and a client secret for `login.eveonline.com`, which is EVE's login service, in a JavaScript file that every visitor to one of their websites downloaded. Hmm...

### How long was it there?

Once I knew what I was looking for, I could work out when it was there, and the answer is a long time. Up until early January 2025, `developers.eveonline.com` was the old jQuery site. By 14 January 2025 it had been relaunched on Next.js, and the very first version of the new site already had the secret in it. There was never a version of the new site that I could find that didn't have it.

After that, I found 41 copies of that file between January 2025 and December 2026, and every single one of them contained the same secret, with no evidence that it had ever been changed. A new version of the site was still serving it on the evening of 7 December 2026, two days after Fenris say the credential was taken, and by the morning of 10 December it was gone, which lines up with Fenris saying they shut things down on 9 December.

So, that's around 23 months between my first and last observations of a login service secret being served to anyone who visited the site.

### So, is this the one?

I didn't test the secret, but I was reasonably confident that this was the cause of the problem, so I reached out to Fenris to ask them to confirm what I'd found. To their credit, they not only responded promptly, they also responded without any nonsense, confirming this was the credential, and providing this statement I can share:

*On 9 December, we identified a security incident in which a third party used an internal credential inadvertently exposed on one of our websites to collect EVE Online account information. We closed the vulnerability and replaced the credential that day.
For most accounts, the information included email addresses, account usernames, and character names. Some records also contained full names or dates of birth. Taken together, these details could link characters to one another and, in some cases, to players’ real identities. EVE Vanguard uses the same accounts and is also affected.
Passwords and payment information were not exposed, and we have found no evidence of account takeovers. We have added further security protections, begun notifying affected players, and notified the Icelandic and UK data protection authorities.
We sincerely apologize for the incident. Further information and guidance for players is available in our* [*official announcement*](https://www.eveonline.com/news/view/important-eve-online-security-update-11-december-2026?utm_source=scotthelme.co.uk)*.*

I think it's worth giving them some serious praise here for being so transparent in their response to me, and so quick, at a time when it's often almost impossible to reach companies hit by breaches.

### Why do EVE players care so much?

In most games, someone knowing which characters belong to the same player would be a shrug at best. In EVE, it can be the whole game.

Spying, scamming and infiltrating rival corporations are all allowed in EVE, and people take it very seriously. I saw this when I was flying as an FC, where every big fleet battle had people wondering who was reading our comms, and a good spy in the right place could decide an op before anyone even undocked. Spies were just a fact of life, and their cover was everything.

Right now, as far as anyone has said, the data is only with whoever took it. If it stays that way, the damage depends on what they decide to do with it. If it ever gets dumped publicly, though, outing a spy whose characters are linked in the data becomes a simple lookup...

### How does a secret end up in JavaScript?

A client secret like this belongs on the server. In a typical server-side OAuth authorisation code flow, the login service sends you back to the site with a code, and the site's server swaps that code for a token, proving who it is with the client secret. The browser should never need to see the secret at all.

The problem is that modern frameworks blur the line between code that runs on the server and code that runs in the browser. The same config file can be imported by both, and the bundler has no idea which of the strings in there are supposed to be secret.

Next.js has a specific trap here that's worth knowing about. Most people know the rule that environment variables only make it into the browser if their name starts with `NEXT_PUBLIC_`, but that rule doesn't apply if you put your variables in the `env` key of `next.config.js`. Straight from the Next.js docs:

Next.js will replace `process.env.customKey` with `'my-value'` at build time.

And:

environment variables specified in this way will **always** be included in the JavaScript bundle, prefixing the environment variable name with `NEXT_PUBLIC_` only has an effect when specifying them through the environment or .env files.

On first draft of this article, I didn't know if this was how it had happened, but Fenris were kind enough to provide further information for me:

We can clarify that the credential was not hard-coded. The site’s next.config.mjs listed it in the env block, and the build read its value from an environment variable.

Next.js copies every env entry as a literal string into any JavaScript bundle whose code uses it, whether or not the name starts with NEXT\_PUBLIC\_. A browser-side component in the site header imported a helper from the same module that configured our login provider, so the secret was compiled into a JavaScript file that every visitor downloaded.

It was there from the site’s launch in January 2025 until 9 December 2026, about 23 months. Our source code held only the variable’s name, never the secret itself, so our secret scanning had nothing to match.

This is a really interesting detail and highlights an important gap in how we typically approach secret scanning. The developers hadn't hard-coded the secret, they'd stored it in an environment variable, which is generally considered good security practice. Their source code scanning didn't find the secret because, quite simply, it wasn't in the source code! It was the build process that introduced the secret into the JavaScript being served to visitors.

This is why it's so important to look not only at the code you're writing, but also at the code you're actually shipping. What ends up in a visitor's browser can be quite different from what's sitting in your Git repository, and it's that final output that an attacker gets to see.

### Go and check your own site

This takes a couple of minutes, so you really should. Build your app and search the files that get sent to the browser, something like `grep -rniE "client_?secret|clientSecret" .next/static` for Next.js, or whatever your `dist` or `build` folder is for anything else. Even easier, open your live site, open the dev tools, and search all of the sources for `secret`.

If you find a real secret in there, rotate it. Just moving it out of your JavaScript isn't enough, it's already out there and you have no idea who has a copy. Then have a look at what that client is actually allowed to do. If a credential used by a website can read data about every customer you have, that's a problem even if you keep it safely on the server!

### How many other sites are doing this?

Of course, once I'd found one, I wanted to know how common this problem is! At [Report URI](https://report-uri.com/?utm_source=scotthelme.co.uk) we are constantly crawling the web, looking for new threats, and archiving what we find. This allowed me to turn this finding into a YARA rule and let it loose on our archive.

That rule came back with 243 findings across 150 sites... Automated sweeps like this aren't great at telling a dangerous secret from a harmless one, so our Threat Intelligence agent went through every single one of them and analysed the code around it. Here's where they landed:

- **25 sites** had something serious. A credential that can get a token without any user logging in, a service account's username and password, or a third-party app secret that should only ever be on a server.
- **48 sites** had API keys and secrets for internal or third-party APIs that should be fixed, where the impact depends on what they can reach.
- **63 sites** had the secret for a login client where a user still has to log in, so they're exposed but less useful.
- **14 sites** were fine. Test data, placeholder values, or keys that are designed to be public.

That's 136 of the 150 sites flagged by the rule with potentially problematic credential exposures, and one in six had findings classified as serious. Whilst this doesn't tell us how widespread the problem is across the web as a whole, it does tell us that what happened to EVE is far from an isolated incident.

There were Salesforce credentials, in one case with a named user's username and password sitting right next to them. There were Facebook and Microsoft app secrets being used in the browser to swap login codes for tokens, which is exactly the step that's supposed to happen on a server. And there were four sites making the exact same mistake as EVE, with the server's sign-in configuration, secrets and all, compiled into the JavaScript.

I'm not naming any of these sites, and they're all getting a private heads-up first, but I'm yet again stuck in the same problem of basically none of them responding to me.

### My spaceship is fine

My characters are all still where I left them, docked up, and nothing has gone missing. What's gone is the separation between my characters and the person flying them, and I can't rotate my real name. For me, that's not a big issue, but for someone spending a year becoming a corporate spy, it might be a bad day.

P.S. Eve is an awesome game and you should try it out: [eveonline.com](https://www.eveonline.com/?utm_source=scotthelme.co.uk)
