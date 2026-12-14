# Portswigger Web Security Academy

- **Source URL:** https://medium.com/@Kinqdathacker/portswigger-web-security-academy-file-path-traversal-simple-case-walkthrough-d04418d04b76?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502082225/https://medium.com/@Kinqdathacker/portswigger-web-security-academy-file-path-traversal-simple-case-walkthrough-d04418d04b76
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8467 (id 8467)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Portswigger Web Security Academy : File path traversal, simple case walkthrough

A path traversal vulnerability in the display of images

A **path traversal vulnerability** occurs when an attacker can access arbitrary files on a web server by manipulating file paths.

In this lab, the vulnerability is found in the display of product images. To exploit it, begin by opening one of the product images in a new tab.

You’ll notice the image URL contains a `filename` parameter. Start by appending `../etc/passwd` to the URL to test for path traversal. If that doesn't work, continue adding more `../` sequences to traverse further up the directory structure.

After a few attempts, you'll likely encounter an error.

Once this error occurs, return to the lab page. If you’ve successfully triggered the vulnerability, you should see a “Congratulations” message confirming that you’ve solved the lab.
