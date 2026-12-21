# SubNotifier

- **Source URL:** https://medium.com/@eliyevnahid0404/subnotifier-b8a8f2671819?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905120343/https://medium.com/@eliyevnahid0404/subnotifier-b8a8f2671819
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9569 (id 9569)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# SubNotifier

Hi all,

I’m a security researcher and love doing bug bounties. I created this tool for making subdomain scanning neater and smoother. When working on wildcards, it’s essential to have access to all subdomains — **especially new ones** — as fast as you can. Thus having a proper setup is clearly important. After some improvements to my methodology, I thought adding a subdomain notification tool to my arsenal could be really useful.

SubNotifier is a tool that notifies you when a target creates a **new subdomain**. This gives you early access to freshly produced sites, which often have bugs (bounties). At first, I wanted to host one in the cloud, but I couldn’t find a proper tool that actually met all my needs — so I built my own.

## What It Does

SubNotifier continuously monitors wildcard subdomains for given root domains. It:

- Stores discovered subdomains in a database
- Sends email notifications when new ones appear
- Has an API so you can automate stuff easily
- Runs in Docker, making setup dead simple

Most tools I tried required too much effort — like going into the shell every time just to check subdomains. I didn’t want that. I wanted something that just runs and tells me what I need to know. Here, you can just `curl` your subdomains to a file and start testing. Or plug in your own tools to automate from there.

## Getting Started

1. **Clone the repo**

- `git clone https://github.com/annfrr/SubNotifier.git`
- `cd SubNotifier`

1. **Install Docker if you haven’t already**

`sudo apt install -y docker.io docker-compose`

1. **Configure your settings** in `docker-compose.yml`

Set things like:

```
HOSTNAME=yourdomain.com
SSL_CONTACT_EMAIL=yourmail@gmail.com
```
```
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USERNAME=yourmail@gmail.com
SMTP_PASSWORD=your_app_password
FROM_EMAIL=yourmail@gmail.com
TO_EMAIL=receivermail@gmail.com
```
🔒 I recommend creating a **new Gmail account** just for this. Don’t use your main account for security purposes. You’ll need an [App Password](https://support.google.com/mail/thread/205453566/how-to-generate-an-app-password?hl=en).

1. **Start the tool**

- `sudo docker-compose up`

It takes a bit to start up. After that, you’ll get an **admin password** in the logs for API access (save it).

Check yourdomain.com/docs for FastAPI docs.

To run it permanently in the background:

`sudo docker-compose up -d`
## (Optional) Add Subfinder API Keys

You can increase coverage by adding your API keys inside the container:

```
sudo docker exec -it subnotifier_web_1 /bin/bash
subfinder   # run once to create config
nano /root/.config/subfinder/provider-config.yam
```
Paste in your keys and save.

## How It Works

Once you add a domain with a POST request, it handles everything:

- First scan happens after 1 minute
- Then it repeats every `scan_interval` hours
- New subdomains trigger email alerts
- Already-known subdomains aren’t repeated

Sample request:

```
{
  "domain": "target.com",
  "scan_interval": 12
}
```
You can curl this to the API, and it’ll handle the rest.

## Database Structure

Here’s a simple view of how the DB works

```
+-------------------+     +------------------+
|     RootDomain    |     |    Subdomain     |
+-------------------+     +------------------+
| domain (PK)       |<--->| id (PK)          |
| last_scan         |     | name             |
| next_scan         |     | root_domain_domain (FK) |
| scan_interval     |     | is_new           |
| is_scanning       |     |                  |
+-------------------+     +------------------+
```
Each domain tracks its scan times and interval. Subdomains link to the root and have a flag to tell if it’s a new discovery or not.

## Cloud-Friendly Setup

SubNotifier runs great on cloud VMs (I use Google Cloud mostly).

It’s already containerized with Docker, so you can host it anywhere easily.
