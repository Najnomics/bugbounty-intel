# From Internal IP Discovery to Full Database Dump

- **Source URL:** https://medium.com/@drhatab/from-internal-ip-discovery-to-full-database-dump-6fbbac0ff822?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501152518/https://medium.com/@drhatab/from-internal-ip-discovery-to-full-database-dump-6fbbac0ff822
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9509 (id 9509)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From Internal IP Discovery to Full Database Dump

In this write-up, I’ll walk through my findings, the steps taken to exploit the vulnerability with my little bro [dotHatab](https://medium.com/u/5f24099a398e?source=post_page---user_mention--6fbbac0ff822---------------------------------------)

During a routine security assessment of a web application, I stumbled upon a critical misconfiguration that led to the exposure of sensitive data, including source code, API keys, and database credentials. This oversight allowed me to access a PostgreSQL database containing Personally Identifiable Information (PII) for nearly **12,000 users**.

While testing the target web application, I discovered an internal IP address that exposed the full directory listing of the web application’s source code. This included:

- `.git` directory – Providing access to version control history, which could allow full reconstruction of the codebase.
- .env file — Storing environment variables such as API keys and database credentials.
- Multiple configuration and source directories — Including files like composer.json, vite.config.js, and folders like app/, routes/, and config/ which reveal backend logic and application structure.

Access to these files is a severe security risk, as they often contain hardcoded secrets that attackers can exploit.

While Reconnaissance and investigate in these files and directories Using clues from the exposed source code, I identified a related GitHub repository belonging to the organization. This repository contained additional sensitive information, including API keys and DB credentials. The presence of these secrets in a public or semi-public repository is a common but dangerous oversight that can lead to further compromise.

# Database Access & Data Exfiltration

Using the leaked PostgreSQL credentials, I attempted a connection:

`psql "host=xxxxxxxxxxxxxxxxxxx port=5432 dbname=postgres user=xxxxxxx password=xxxxxxx sslmode=require"`
Among the leaked credentials were PostgreSQL database connection details. Using these, I successfully connected to the production database server.

And I found a file containing information on nearly 12,000 users belonging to the main company and its acquisitions. The file included extensive personally identifiable information (PII), such as names, email addresses, IDs, and potentially more confidential data depending on the schema.

Cross-checking emails with Have I Been Pwned confirmed some were already breached with passwords leaked. and with some Dark web searches you can find the password and take over this user account

This case demonstrates how **simple misconfigurations can lead to catastrophic data breaches**.
