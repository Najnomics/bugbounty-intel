# How I Discovered Critical Secrets in Docker Images by Scanning Every Tag and Architecture

- **Source URL:** https://medium.com/@Ghaazy/how-i-discovered-critical-secrets-in-docker-images-by-scanning-every-tag-and-architecture-3edbc10db0c1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821182124/https://medium.com/@Ghaazy/how-i-discovered-critical-secrets-in-docker-images-by-scanning-every-tag-and-architecture-3edbc10db0c1
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9667 (id 9667)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Discovered Critical Secrets in Docker Images by Scanning Every Tag and Architecture

# TL;DR

By extending a basic script from [Truffle Security’s blog](https://trufflesecurity.com/blog/scan-every-tag-and-architecture-of-a-docker-image-for-secrets), I created an automation pipeline that scans **every tag and architecture** of Docker images for secrets using TruffleHog. This approach led me to uncover **AWS keys, database credentials, and a Sentry token** in Mozilla’s public DockerHub images — issues I responsibly disclosed via HackerOne.

# The Inspiration: Truffle Security’s Tag-by-Tag Docker Scanning

In early 2024, [Truffle Security](https://trufflesecurity.com/) released a fantastic blog post demonstrating how secrets can leak from any image **tag** or **architecture** — not just `latest`. They even shared a basic Python script to scan all tags of a Docker image using TruffleHog.

That blog motivated me to take things further. I realized that if a large organization had hundreds of images and variants, the chances of secret spillage increased dramatically.

So, I built my own toolchain based on their script, scaled it, and pointed it at a juicy target: **Mozilla**.

# The Base Script: Tag & Architecture Scanning

Here’s the original Truffle Security script that sparked the idea:

`import requests, os`
YELLOW = "\033\[93m"

RESET = "\033\[0m"

dockerhub\_tag\_endpoint = lambda name, page: f"https://hub.docker.com/v2/repositories/{name}/tags?page\_size=100&page={page}"def skip\_tag(tag):

deny\_list = \[".sig", ".enc"\]

return any(tag.endswith(t) for t in deny\_list)def get\_container\_tag\_page(name, page):

url = dockerhub\_tag\_endpoint(name, page)

response = requests.get(url)

return response.json()def get\_container\_tags(name):

page = 1

while True:

response = get\_container\_tag\_page(name, page)

results = response.get("results", \[\])

for result in results:

yield result

if not response.get("next"):

break

page += 1if \_\_name\_\_ == "\_\_main\_\_":

name = "trufflesecurity/secrets"

for tag in get\_container\_tags(name):

if skip\_tag(tag\["name"\]):

continue

for img in tag\["images"\]:

print("--------------------------------------------------")

print(f"Scanning tag {YELLOW}{tag\['name'\]}{RESET} with architecture {YELLOW}{img\['architecture'\]}{RESET} for secrets...\n")

os.system(f"trufflehog docker --image {name}@{img\['digest'\]} --only-verified --no-update")

This script scans every tag of a Docker image for secrets, iterating across multiple architectures. It’s simple but powerful.

# My Automation Pipeline

I extended the script above to:

- **Collect all Docker images** under a namespace (e.g., `mozilla/`)
- **Enumerate all tags and architecture variants** for each image
- **Pull and scan each image** using `trufflehog docker`
- **Log and filter results** to prioritize verified secrets only

This approach allowed me to scale up TruffleHog scanning across dozens of images and hundreds of tags.

# Target: Mozilla’s Public DockerHub

Using my automation, I pointed the scanner at Mozilla’s public DockerHub repositories. It didn’t take long for TruffleHog to flag several serious secrets.

# 🔐 What I Found

# 🧾 [HackerOne Report #2401648](https://hackerone.com/reports/2401648)

- **Findings:** AWS Access Key + Database Credentials
- **Impact:** Potential access to cloud services and databases
- **Status:** Resolved by Mozilla; secrets rotated

# 🧾 [HackerOne Report #2412983](https://hackerone.com/reports/2412983)

- **Findings:** Sentry Token
- **Impact:** Exposure of application error monitoring data
- **Status:** Resolved by Mozilla

These were not embedded in the Dockerfiles themselves — but hidden deep in older tags and alternative architectures. Without exhaustive scanning, they would have remained unnoticed.

# Why You Should Scan All Tags and Architectures

Organizations often focus only on the `latest` tag or a single platform (like `amd64`). But:

- Older tags may contain secrets from previous builds.
- Multi-architecture images (e.g., `arm64`, `ppc64le`) might have different content or forgotten credentials.
- Secrets can persist in image layers — even if later “deleted.”

This makes it essential to **scan every variant**.

# Conclusion

By extending the Truffle Security approach, I was able to uncover serious secrets in a high-profile open source organization. These secrets — while unintentionally exposed — could’ve led to real-world breaches if discovered by malicious actors.

If you’re a bug bounty hunter, open source contributor, or security engineer — don’t sleep on Docker images. They hide more than you think.

**References:**

- 🔗 Truffle Security Blog: [Scan Every Tag and Architecture of a Docker Image for Secrets](https://trufflesecurity.com/blog/scan-every-tag-and-architecture-of-a-docker-image-for-secrets)
- 🐞 HackerOne Reports:
- [#2401648 — AWS & DB Secrets](https://hackerone.com/reports/2401648)
- [#2412983 — Sentry Token](https://hackerone.com/reports/2412983)
