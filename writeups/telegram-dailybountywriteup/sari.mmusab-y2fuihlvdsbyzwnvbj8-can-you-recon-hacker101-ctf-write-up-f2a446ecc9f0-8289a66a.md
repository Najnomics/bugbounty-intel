# Y2FuIHlvdSByZWNvbj8/ | can you recon? | Hacker101 CTF Write-Up

- **Source URL:** https://medium.com/@sari.mmusab/y2fuihlvdsbyzwnvbj8-can-you-recon-hacker101-ctf-write-up-f2a446ecc9f0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250503052644/https://medium.com/@sari.mmusab/y2fuihlvdsbyzwnvbj8-can-you-recon-hacker101-ctf-write-up-f2a446ecc9f0
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8848 (id 8848)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Y2FuIHlvdSByZWNvbj8/ | can you recon? | Hacker101 CTF Write-Up

# FLAG 0 , 1 AND 2

**In this CTF we have a file upload interface. When we try to upload file we see this request on Burp Suite.**

**There are some important part in this upload request as filename and Content-Type. Content-Type tells to site that what kind of MIME type is uploading. Filename is the filename of file that we upload. In a real life site has to change filename to avoid possible vulnerabilities. As you guess in this scenario we will exploit this vulnerability.**

**First we will try to upload php file to run command on the server.**

**We upload “*lfi.php*” which is php file and filename is “*deneme.php*”.**

**But site didn’t accept a php file.**
