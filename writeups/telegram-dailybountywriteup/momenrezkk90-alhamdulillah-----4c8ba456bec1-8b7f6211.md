# Alhamdulillah ❤️

- **Source URL:** https://medium.com/@momenrezkk90/alhamdulillah-%EF%B8%8F-4c8ba456bec1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251025020615/https://medium.com/@momenrezkk90/alhamdulillah-%EF%B8%8F-4c8ba456bec1
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8349 (id 8349)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Alhamdulillah ❤️**

🚨 **Exploit: File Upload Vulnerabilities Leading to DoS and XSS** 🚨

**Discovered two vulnerabilities in the file upload system: DoS and XSS** 🔍

During my analysis of a website, I identified **two major vulnerabilities** that could severely impact the server:

## 1️⃣ DOS Attack

The website lacked proper validation for file size, image dimensions, and upload limits.

- I was able to upload excessively large files without any restrictions, which could quickly consume the server’s storage or even crash it entirely.
- Additionally, the server was storing all uploaded files without cleaning up unused or duplicate files. This behavior meant that every new upload increased the server’s load, potentially leading to resource exhaustion over time. 📂💥

## 2️⃣ XSS Exploit Using PDF PoC

I also uncovered an XSS vulnerability by exploiting the server’s file validation mechanism:

- The server accepted files with a `.pdf` extension and verified them using **magic bytes** only.
- I bypassed this check by embedding a small, valid portion of magic byte data at the beginning of the file. Below that, I inserted an XSS payload.
- Result? The XSS payload was executed successfully and reflected on the website. 💻⚡

## Biggest Challenges:

🔍 **Comprehensive analysis of the upload system:**

- I spent a significant amount of time reviewing how the site processed file uploads and identifying potential weak points.
- It required testing various file types and repeatedly experimenting with different ways to bypass the validation.
- Focusing on small details, like how the server handled magic bytes, was challenging and time-consuming but essential for success.

## Key Takeaways:

🔍 **File upload handling must be robust and thorough:**

1. Validate **file extensions, sizes, and dimensions**.
2. Perform a complete scan of the file content, not just rely on magic bytes.
3. Set strict limits on the **number and size** of files that can be uploaded.
4. Regularly clean up old or unused files to prevent resource exhaustion.

**Alhamdulillah**, after persistent efforts, the vulnerabilities were discovered, reported, and the report was accepted ❤️.

## Conclusion:

Small oversights, like inadequate validation or misconfigurations, can lead to significant vulnerabilities. Patience, continuous experimentation, and detailed analysis are the keys to finding and resolving such issues. 🚀
