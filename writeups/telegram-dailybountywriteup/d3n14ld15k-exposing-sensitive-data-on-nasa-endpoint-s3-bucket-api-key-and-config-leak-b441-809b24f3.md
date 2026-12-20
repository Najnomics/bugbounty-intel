# Exposing Sensitive Data on NASA Endpoint. S3 Bucket, API Key, and Config Leak

- **Source URL:** https://medium.com/@d3n14ld15k/exposing-sensitive-data-on-nasa-endpoint-s3-bucket-api-key-and-config-leak-b441f7f95893?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250925222249/https://medium.com/@d3n14ld15k/exposing-sensitive-data-on-nasa-endpoint-s3-bucket-api-key-and-config-leak-b441f7f95893
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10965 (id 10965)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Exposing Sensitive Data on NASA Endpoint. S3 Bucket, API Key, and Config Leak

## Introduction

**Howdy digital cowboys!** As part of my ongoing research under the NASA Vulnerability Disclosure Program (VDP), I saddled up and went exploring the wide-open plains of `[redacted.com],`NASA’s collaborative citizen science platform. Let’s get this serious:

During this assessment, I discovered an exposed developer configuration that revealed:

- A **publicly accessible S3 bucket** with unrestricted access
- **Hardcoded API keys** inside JavaScript code
- **Application configuration details and internal endpoints**

While ultimately triaged as **Informational** by Bugcrowd, this finding highlights why proper secrets management and access control remain critical in 2024.

## Discovery Process

## Step 1: Recon and Network Analysis

I started by exploring `dataentrydev`, a developer-focused subdomain.

Opening Chrome DevTools, I monitored network requests and noticed an endpoint fetching resources without requiring authentication.

Screenshot: Network requests showing dev config being pulled


It was: `[`[redacted\].gov/mobile/observer/dev/ec.json](https://www.globe.gov/mobile/observer/dev/ec.json)

Opening it directly revealed references to server URLs, developer usernames (dev personal gmail address), and configuration data.

## Step 2: S3 Bucket Enumeration

Inside the JSON response, I found a reference to an S3 bucket:

`https://s3.amazonaws.com/[redacted]_observer_mobile`
Visiting this URL confirmed that directory listing was **enabled** and no authentication or signed URLs were required.

## Step 3: Download & Analysis of Application Code

I spotted a file named `app.zip` inside the bucket. After downloading and extracting it, I found a `js/` folder containing several application JavaScript files.

One particularly interesting file was:

`eclipse2017DataEntryService.js`

In the file eclipse2017DataEntryService.js, I discovered a **hardcoded Developer API Key** (80p66m74eeq\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*). This key was used within the application to set headers for HTTP requests.

## Impact

This issue represented a **combination of risks**:

**Source Code in public listing S3 Bucket**. Anyone could list and download files from the S3 bucket, even app.zip, containing source code files.

**API Key Leak:** The hardcoded key could potentially allow attackers to make unauthorized API calls.

**Configuration Disclosure:** Revealed internal endpoints and logic, which could help attackers craft targeted exploits.

Even if no direct exploit was executed, **defense-in-depth** principles recommend that these assets be properly secured.

## Responsible Disclosure

I responsibly reported this finding to NASA via Bugcrowd on **November 5, 2024**.

It was triaged as **Informational**, meaning the risk was acknowledged but not considered a direct security impact.

`We have determined that this data is intended to be publicly available.`
Still, this is a great example of how small oversights (public S3 bucket + hardcoded key) can create an unnecessary attack surface.

## Closing Thoughts

While this issue was marked as informational, it shows how security research can uncover weaknesses that, if left unchecked, could lead to real exploitation.

I encourage every organization to:

- Continuously audit storage permissions
- Rotate and monitor API keys
- Treat dev/staging environments as production-grade when exposed to the internet

This was a fun and educational finding, and a reminder that even on a site as important as **a NASA endpoint**, proper cloud security hygiene is critical.

That’s all for today, cowboys!
