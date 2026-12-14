# Why Microsoft Won’t Remove “Do Not Require Kerberos Pre-authentication”

- **Source URL:** https://medium.com/@gjethva10/why-microsoft-wont-remove-do-not-require-kerberos-pre-authentication-0fcbf9dc1c8e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260516173224/https://medium.com/@gjethva10/why-microsoft-wont-remove-do-not-require-kerberos-pre-authentication-0fcbf9dc1c8e
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13704 (id 13704)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Why Microsoft Won’t Remove “Do Not Require Kerberos Pre-authentication”

## The AD setting that should have died 15 years ago

There’s a checkbox in Active Directory that kept me up at night.

It’s called **“Do not require Kerberos preauthentication.”**

It breaks Kerberos security. It enables AS-REP roasting. It has no legitimate use in modern Windows environments.

And Microsoft will never remove it.

Here’s why.

## What does this setting actually do?

Normally, when a user requests a Kerberos ticket, the Domain Controller says:

*“Prove you’re really who you say you are first.”*


That’s pre-authentication. It prevents offline password cracking attacks.

But when this checkbox is enabled, the Domain Controller hands out a ticket without verifying the user’s identity first.

Anyone can request an encrypted ticket for that user and crack it offline.

That’s AS-REP roasting.

## The attack in one command

From any Linux machine on the network:

`impacket-GetNPUsers liberty.local/test.asrep -no-pass`
If the user has pre-authentication disabled, you get a hash. Crack it with John or Hashcat. You now have a valid domain password.

No user interaction. No email. No phishing. Just a network request.

So why does this setting still exist?

Because Microsoft can’t break their paying customers.

And some customers are running systems you wouldn’t believe.

## The HP-UX problem

## First, what is HP-UX?

HP-UX is an operating system made by HP for their big servers. Like how Windows Server runs on Dell/HP servers, HP-UX runs on HP’s own servers.

## Where was it used?

Big companies used HP-UX servers to run critical business systems.

## Why couldn’t they just replace it?

Loss per hour: millions of dollars.

## The FDA-certified nightmare

It’s not just factories.

Hospitals have MRI and CT machines running Windows 2000 Embedded or Windows XP Embedded.

To update the OS or any security component:

- FDA requires full recertification of the device
- Takes 12–18 months
- Costs hundreds of thousands of dollars
- The manufacturer may no longer support that model

So hospitals keep the old OS. Keep the old Kerberos stack. And keep pre-authentication disabled on service accounts.

A $3 million MRI machine, running Windows 2000, legally required to stay unpatched.

That’s the FDA-certified nightmare.

## So when the HP-UX server couldn’t talk to Windows AD:

The IT team had two choices:

ChoiceResultFix Kerberos properlyTakes weeks. Requires upgrading HP-UX. Risk of breaking everything.Check that checkboxTakes 30 seconds. Works immediately. Production keeps running.

What do you think they chose?

## And 20 years later:

- That HP-UX server is still there (because replacing it costs millions)
- That checkbox is still ticked (because no one touched it)
- That account is still AS-REP roastable (because no one audits it)

That’s why Microsoft won’t remove the setting.

Because somewhere right now, a factory in Ohio, a bank in London, or an airline in Tokyo is running an HP-UX server from 2003.

And if Microsoft removes that checkbox, that server stops authenticating.

And that factory stops making cars.

And Microsoft gets sued into oblivion.

## Microsoft tried this before (it didn’t go well)

SMB1.

Microsoft tried to kill it for years. Finally disabled it by default in Windows 10/Server 2016.

## Result?

Thousands of companies with old NAS devices, scanners, and manufacturing equipment broke overnight.

IT teams scrambled to re-enable SMB1.

Microsoft got blamed.

They learned their lesson.

## The hard truth Microsoft accepts

*“We can’t break paying customers. Even if they’re doing something insecure. Even if it’s been 20 years.”*


Because if Microsoft breaks a factory, that factory might:

- Sue Microsoft
- Move to Linux
- Never upgrade Windows again

## Microsoft’s position

*“We are not removing the legacy feature. Old systems still depend on it. But here is the defense to protect yourself. Use it.”*


## The bottom line

This setting isn’t special. Almost every AD attack — AS-REP roasting, Kerberoasting, DCSync, LLMNR poisoning, NTLMv1 — exists for the same reason. Factories, hospitals, banks, and airlines all run on these old settings. Microsoft gives you the audit tools and the documentation. But they won’t change the product. Audit the settings. Fix them.

**Your security is your responsibility.**
