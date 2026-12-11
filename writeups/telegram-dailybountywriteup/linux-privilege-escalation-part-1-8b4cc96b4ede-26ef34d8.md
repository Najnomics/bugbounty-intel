# Linux Privilege Escalation Part 1

- **Source URL:** https://binamrapandey.medium.com/linux-privilege-escalation-part-1-8b4cc96b4ede?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143518/https://binamrapandey.medium.com/linux-privilege-escalation-part-1-8b4cc96b4ede
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/484 (id 484)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Linux Privilege Escalation Part 1

After we gain an initial foothold on the machine, the next step is to escalate the privilege of that machine. So in this writeup, we will learn some basic ways to escalate privilege in Linux machines.

## 1. Readable /etc/shadow file

The “**shadow**” file in Linux is a system file that stores encrypted user passwords and is accessible only to the root users in most cases. But sometimes due to misconfiguration even normal users can access that file in that case attacker can copy that “**root**” user hash and try to crack it.

In the given image you can see that everyone can read the “shadow” file. So you can read that file and crack the hash.

1\. cat /etc/shadow

2. Copy the hash.

3. Crack it using hashcat.\[Only copy hash, no need to copy after `:`\]


Use this command “john — wordlist=/usr/share/wordlists/rockyou.txt hash.txt”


## 2. Writeable /etc/shadow file

Sometimes you may able to write into the “**shadow**” file. In this case, you can generate a new password hash and replace the “**root**” user’s password hash with the new hash.

Password hashes of /etc/shadow file are hashed using the “**sha-512**” hashing algorithm. So you need to use the same format to hash your new password.

Format of /etc/shadow file 

“username**:**encrypted\_password**:**last\_password\_change**:**minimum**:**maximum**:**warning**:**disabled**:**disabled\_date”

1. Generate a new password hash with a password of your choice:
`mkpasswd -m sha-512 newpasswordhere`
2. Edit the /etc/shadow file and replace the original root user’s password hash with the one you just generated.
Note: Only replace the encrypted password, not other things.

3\. Now switch into root user. “**su root**”


These are how you can perform Privilege Escalation in Linux using /etc/shadow file. Will write more soon.

Thanks for reading.

Twitter:- [@BinamraPandey](https://twitter.com/BinamraPandey)
