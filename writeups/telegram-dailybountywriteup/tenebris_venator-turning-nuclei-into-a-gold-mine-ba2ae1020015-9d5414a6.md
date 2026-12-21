# TURNING NUCLEI INTO A GOLD MINE!

- **Source URL:** https://medium.com/@Tenebris_Venator/turning-nuclei-into-a-gold-mine-ba2ae1020015?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905225408/https://medium.com/@Tenebris_Venator/turning-nuclei-into-a-gold-mine-ba2ae1020015
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9858 (id 9858)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# TURNING NUCLEI INTO A GOLD MINE!

How to use nuclei like a pro!

**Today, in my first article, I’d like to share how I strategically use Nuclei — and even better, I’ll show you how to create your own custom templates.**

## 1. Installing Nuclei

The first important thing to know is that Nuclei runs with Go, so you need to install Go before you can use the scanner.

💻 **Install via command line:**

`go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest`
After the installation, add the binary to your `PATH`:

`export PATH=$PATH:$(go env GOPATH)/bin`
**Test the installation:**

`nuclei -version`
If the version is displayed, Nuclei was installed successfully.

## 2. How to Update Nuclei and Templates

**To update the tool:**

`go install -v github.com/projectdiscovery/nuclei/v3/cmd/nuclei@latest`
**To update the templates:**

`nuclei -update-templates`
The updated templates will be downloaded to:

`~/.config/nuclei/templates`

## 3. How to Use Nuclei Like a Pro

**Basic usage:**

`nuclei -u https://example.com`
**Using a list of targets:**

`nuclei -l urls.txt`
**Using specific templates:**

`nuclei -u https://example.com -t cves/`
**Useful categories:**

You can use entire template folders (categories) such as:

```
cves/
exposed-panels/
technologies/
misconfiguration/
default-logins/
files/
fuzzing/
takeovers/
```
Example:

`nuclei -u https://target.com -t exposures/`
**Combining other tools with Nuclei:**

Nuclei allows piped input using `|`

`httpx -l subdomains.txt -silent | nuclei -t cves/ -o results.txt`
## 4. How to Create Your Own Template

Templates are written in YAML.

Here’s a basic example:

```
id: custom-admin-panel
info:
  name: Admin Panel Detected
  author: Your_Name
  severity: info
  tags: custom,admin,login
requests:
  - method: GET
    path:
      - "{{BaseURL}}/admin"
    matchers:
      - type: word
        words:
          - "Admin Panel"
        part: body
```
**Save it as:** `admin-login.yaml`

**Test your custom template with:**

`nuclei -u https://target.com -t ./admin-login.yaml`
## Advanced Tips

**Fuzzing:**

`nuclei -u https://target.com -t fuzzing/`
**Multi-threading:**

`nuclei -l hosts.txt -t cves/ -c 50`
**Using a proxy (e.g., Burp Suite):**

`nuclei -l hosts.txt -proxy http://127.0.0.1:8080`
## Where to Find Ready-to-Use Templates?

**Official repository:**

➡️ [https://github.com/projectdiscovery/nuclei-templates](https://github.com/projectdiscovery/nuclei-templates)

You can also look for third-party templates and integrate them into your workflow.
