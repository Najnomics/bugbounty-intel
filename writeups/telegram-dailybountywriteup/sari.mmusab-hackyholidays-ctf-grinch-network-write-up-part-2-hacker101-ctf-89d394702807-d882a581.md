# Hackyholidays CTF (Grinch Network) Write-Up | Part 2| Hacker101 CTF

- **Source URL:** https://medium.com/@sari.mmusab/hackyholidays-ctf-grinch-network-write-up-part-2-hacker101-ctf-89d394702807?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250314021201/https://medium.com/@sari.mmusab/hackyholidays-ctf-grinch-network-write-up-part-2-hacker101-ctf-89d394702807
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9054 (id 9054)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Hackyholidays CTF (Grinch Network) Write-Up | Part 2| Hacker101 CTF

6 min readJust now

We will cover following 4 flags.

Let’s continue.

# FLAG 4 Secure Login

There is a login page. When we try to login via admin:admin we see “Invalid Username” Error.

We can guess username and password by dictionary attack.

As you see on the Turbo Intruder window we saw another error which is “Invalid Password” in login page when we try to submit username as “access”.

**Now we will run dictionary attack again just by changing password.**
