# How I Bypassed Enterprise File Restrictions with Just One Character

- **Source URL:** https://medium.com/@default_Ox/how-i-bypassed-enterprise-file-restrictions-with-just-one-character-f514080bed2f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251223181757/https://medium.com/@default_Ox/how-i-bypassed-enterprise-file-restrictions-with-just-one-character-f514080bed2f?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11874 (id 11874)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Bypassed Enterprise File Restrictions with Just One Character

**By default\_0x**

*Disclaimer: This vulnerability was reported to the vendor via their official bug bounty program. It has been remediated/is being disclosed in accordance with responsible disclosure guidelines. Testing was performed only on accounts I owned.*

## The Fortress

We often imagine enterprise security as a high-tech fortress, guarded by complex algorithms and AI. But sometimes, the biggest gates are opened by the smallest keys.

Recently, I was auditing a major **Enterprise Help Desk Platform** (portal.target.com). My goal was specific: break the file upload system. I wanted to see if I could smuggle a “banned” file type past their defenses.

## The “Unbreakable” Wall

The target didn’t rely on simple frontend checks. They had a hard-coded, system-level policy called **“System Restricted File Types.”**

When you look at their security settings, it feels intimidating. It’s a massive list of blocked extensions: exe, php, bat, cmd, js, and dozens more.

*“For security reasons, the system restricts agents and customers from attaching the following file types…”*

$$The intimidating list of blocked extensions$$

I tried the obvious stuff first. I uploaded a shell.php. **Blocked.** I tried malware.exe. **Blocked.** The filter seemed solid.

## The “Aha!” Moment

When a developer builds a file filter, they usually choose one of two paths:

1. **Allowlist:** “Only allow JPG and PDF.” (Very secure, hard to break).
2. **Blocklist:** “Block PHP and EXE.” (Easier to break, because you just need to find something they forgot). This target was using a **Blocklist**.

I started fuzzing. I tried double extensions (file.php.jpg), null bytes (file.php%00.jpg), and weird capitalization (file.PhP). The system caught them all.

Then, I stopped thinking about *files* and started thinking about *code*. How does a server read a filename? It reads strings. And sometimes, specific characters make code behave unexpectedly.

I decided to try the percentage symbol (%).

## The One-Character Bypass

I created a harmless dummy file named sample.pdf. I opened Burp Suite to intercept the upload traffic and modified the filename to:

sample.pdf%.exe%

My theory was simple:

- **The Guard (Validator):** Might see the %, get confused, and fail to match the .exe extension against the ban list.
- **The Cleaner (Sanitizer):** Might run *after* the guard, stripping out the “weird” % characters and letting the file in.

I sent the request.

**200 OK.**

## The Result

I rushed to the ticket to check the attachment. The file was there. I had successfully uploaded a restricted file type.

But there was a catch. The server had renamed it:

sample.pdf%.exe% $\rightarrow$ sample.pdf\_.exe\_

$$Insert Screenshot: The uploaded file appearing in the ticket with the underscore extension$$

At first glance, you might think, “It didn’t work, the extension is broken.” But here is why this is a **critical bug**:

1. **The Guard Failed:** The “System Restricted” policy promised to block .exe files. It failed. I bypassed the primary security control.
2. **The Public Threat:** This didn’t just work for me as an employee; it worked on the **public customer portal**. Any unauthenticated user could upload “banned” files to the company’s server.
3. **The Logic Gap:** The server accepted the file *because* of the %, then renamed it. If I could find a character that the server *didn’t* rename (or if I combined this with another vulnerability), I could execute code.

## The Breakdown: Why It Happened

The vulnerability exists because of a classic **Order of Operations** error.

**How it should work:**

1. Sanitize filename (remove %).
2. Check against Blocklist (Block .exe).
3. Save File.

**How it actually worked:**

1. Check against Blocklist (Scanner sees %, gets confused, says “Safe”).
2. Sanitize filename (Removes %, replaces with \_).
3. **Save File (file\_.exe\_).**

## The Takeaway

Security isn’t just about the rules you set; it’s about the *order* in which you apply them.

**For Hunters:** When a door is locked, don’t just push harder. Try changing the shape of the key. sometimes, a single character is all it takes to slip through the cracks.

Follow for more -: [https://x.com/default\_0x](https://web.archive.org/web/20251223181757/https://x.com/default_0x)
