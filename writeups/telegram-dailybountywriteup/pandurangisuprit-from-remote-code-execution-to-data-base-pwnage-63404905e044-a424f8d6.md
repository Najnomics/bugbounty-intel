# From Remote Code Execution to Data Base Pwnage

- **Source URL:** https://medium.com/@pandurangisuprit/from-remote-code-execution-to-data-base-pwnage-63404905e044?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@pandurangisuprit
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 9010)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Let’s Hack the University by RCE-ing… because education should be *interactive*, right?

Hello F.R.I.E.N.D.S, this is Suprit Pandurangi aka s3ctat0r, today let’s see how I was able to hack a university via file upload which gave me potential RCE leading to Database Takeover.

An RCE vulnerability with database access can result in complete system compromise, allowing attackers to exfiltrate sensitive data, manipulate records, or disrupt critical services. The consequences include financial losses, operational downtime, reputational damage, and legal ramifications due to non-compliance with data protection regulations. Organizations must implement robust security controls, continuous monitoring, and timely patch management to mitigate these risks and ensure the integrity and confidentiality of their data.

Let’s Exploit!!

Once logged in, navigate to the Profile Settings section and locate the option to upload profile picture. 

Refer to the screenshot below for a visual guide on accessing this feature.

I thought for trying to upload a malicious payload file instead of a valid image to test the application’s validation controls. If the upload succeeds without proper restrictions, it may indicate a serious security flaw, potentially leading to RCE, XSS, or unauthorized access.

This PHP file contains obfuscated shell payload.

Now, I wanted to check for the stored image endpoint. So opened the profile image link in new tab.

Below screenshots show that our Shell commands got executed successfully.

As website was running on Word Press, I failed directly to find Admin credentials for logging into the WP dashboard. So, I decided to escalate and hack their Database.

Now, using the above enumerated credentials let connect to mySQL server.

Boom, we are into the Database where we can Add, Delete or modify any of the users including Admin account.

I created another user account with admin privileges as shown below.

As shown below, account was created successfully.

Now let’s login into the Word Press Dashboard.

Boom, here we are into the Admin Dashboard.

**Key Takeaways**: 1. Always test file upload functionalities by encoded payloads.

2. Don’t limit yourself after finding RCE, always to try to escalate by chaining the vulnerabilities.

3. Happy Hacking :D
