# My First Valid Bug in Hacker One (VDP)Programs Using Google Dorking

- **Source URL:** https://medium.com/@es0557533/my-first-valid-bug-in-hacker-one-vdp-programs-using-google-dorking-913926fb8489?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250410041044/https://medium.com/@es0557533/my-first-valid-bug-in-hacker-one-vdp-programs-using-google-dorking-913926fb8489
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9308 (id 9308)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My First Valid Bug in Hacker One (VDP)Programs Using Google Dorking

**Today, I’m excited to share how I found my very first bug in a Vulnerability Disclosure Program (VDP) through HackerOne.**

The journey started by carefully selecting a **target within the wild scope** — in this case, *target.com*. I focused on targets that explicitly allowed in-depth testing, including subdomains and associated infrastructure.

starting recon with google Dorks

# searching for Files :

site:[example.com](http://example.com/) ext:doc | ext:docx | ext:odt | ext:rtf | ext:sxw | ext:psw | ext:ppt | ext:pptx | ext:pps | ext:csv


# searching For OpenRedirect :

inurl:(url= | return= | next= | redirect= | redir= | ret= | r2= | page=) inurl:& inurl:http site:example\[.\]com


# Searching For SSRF Prone Parameters

inurl:http | inurl:url= | inurl:path= | inurl:dest= | inurl:html= | inurl:data= | inurl:domain= | inurl:page= inurl:& site:example\[.\]com


# Searching For LFI Prone Parameters

inurl:include | inurl:dir | inurl:detail= | inurl:file= | inurl:folder= | inurl:inc= | inurl:locate= | inurl:doc= | inurl:conf= inurl:& site:example\[.\]com


# Searching For XSS

inurl:q= | inurl:s= | inurl:search= | inurl:query= | inurl:keyword= | inurl:lang= inurl:& site:example.com


But HackerOne still HackerOne
