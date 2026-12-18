# Fuzzing Deeper

- **Source URL:** https://medium.com/@Mthirup/fuzzing-deeper-uncovering-high-impact-information-disclosure-vulnerabilities-in-practice-5f032c30944c
- **Fetched from:** https://medium.com/feed/@Mthirup
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
TL;DR:

In this blog post, I will summarize some reconnaissance that I started doing for several bug bounty programs and Vulnerability Disclosure Programs to focus on information disclosure vulnerabilities. The general methodology also had some simple low-to medium severity findings, which I will skip to focus on the more serious or interesting ones. These findings could have been abused to compromise critical PII such as passport data in a major KYC portal, compromise of government agencies through exposure of encryption keys, source code disclosure leading to a compromise of credentials for the MySQL database, a public SQL dump on a web server belonging to a Fortune 500 company, bearer tokens for internal APIs, sensitive government documents and other files that could have been used to pivot through internal systems and APIs after gaining an initial foothold.

**Basic purpose and methodologies**

The original inspiration for this writeup came from previous pentest assignments, where I had discovered information disclosure vulnerabilities by fuzzing within the identified directories, which turned out to have some unexpected results. I decided it could be interesting to use this approach on a larger scale against bug bounty and vulnerability disclosure programs on various platforms to see what kind of observations I could report from this methodology. So instead of [https://www.site.com/info.php](https://www.site.com/info.php) containing a classic phpinfo() file that would be considered a low vulnerability, I decided to test for other directories like [https://www.site.com/test/info.php](https://www.site.com/test/info.php) and so on by combining results from fuzzing with ffuf with some bash commands for data analysis/filtering and some Nuclei templates to scan against the identified endpoints. Some of the targets have been redacted in accordance with their program policies, and obviously all the submissions were mitigated before publication.

As we all know, it happens that developers forget that they have put unintentional files on their systems that can be identified by attackers. The risk can be from a low-severity issues like debug information, to files that are leaking credentials, sensitive API keys or other data that can result in a compromise. However, aside from the root directory of the web server, where these bugs are most often found through scanning tools or fuzzing, I decided to have a look at cases where the information disclosure bugs occurred in other directories, since these are more likely to be missed by others. As an example, let’s say that a web server has the following folder structure:

/ - 200

/img/ - 200

/js/ - 200

/admin/ - 200

/test/ - 403

/api/ 200

It would make sense to have a look at folders like /admin/, /test/ and /api/ to see if any files were exposed by accident. I used the following list of folders that I checked against a list of subdomains I had enumerated from various bug bounty/Vulnerability Disclosure programs.

/wp-content/

/lib/

/libs/

/backend/

/auth/

/authentication/

/configuration/

/config/

/setup/

/installation/

/staging/

/private/

/doc/

/documents/

/public/

/system/

/core/

/includes/

/library/

/static/

/source/

/src/

/examples/

/samples/

/sample/

/scripts/

/admin\_area/

/restricted/

/secure/

/security/

/wordpress/

/wp-admin/

/wp-includes/

/joomla/

/drupal/

/magento/

/blog/

/news/

/new/

/media/

/content/

/data/

/backup/

/db/

/test/

/upload/

/old/

/tmp/

/api/

/debug/

/uploads/

/temp/

/backups/

/bin/

/dev/

/cgi-bin/

/cgi/

/cms/

/files/

/install/

/php/

/jsp/

/aspx/

/asp/

/cfm/

/assets/

/admin/

/sql/

/wp/

**Endpoint discovery and filtering false positives**

You can either run it the following way to filter out 404 responses to get all results that could be interesting, or you can use –mc to focus on the most important ones like 403 and 200.

ffuf -w subs.txt:url -w endpoints.txt:fuzz -u url/fuzz — fc 404 -of md -o ffuf\_results.md

It turned out that .md is a better output for ffuf with large data sets, since it turned out that CSV will have some trouble with larger output files, where data may be placed in inconsistent columns.

At first, I tried it out by focusing on only 403 responses, but there was an obvious problem that was to be expected. If a web server returns a 403 response by default no matter which directory you append to it, you will get a lot of junk data that will take a lot of time to go through with your scans. My first thought was to filter out domains that would give 403 on a canary like /aaaaaaaaaa etc, but this was ineffective, since some of the domains will return another status code at first, but after the WAF gets triggered, it will change to 403. So instead, I decided the most effective way was to filter out the domains that occurred too often and proceed with a new file. To filter out the junk from the responses and save a lot of unnecessary time, I vibe-coded a script to filter out all status codes to a .txt file and check for the number of entries. If a subdomain has more than 30 out of 116 possible directories, it will automatically be removed. The variable can obviously be adjusted if you are using a different list, and afterwards it was just a matter of time seeing which directories ended up returning valid results. Additionally, you can also use larger wordlists for specific directories that are more interesting, for example if you already found one issue in a directory with Nuclei, try fuzzing it with raft-large-directories-lowercase.txt to see if there might be other files with sensitive information.

**Targeted tests against one or few systems**

You can also limit the test cases to one or few systems, that you have been analyzing in Burp Suite. This approach can make sense in a pentest with a limited amount of URLs in scope or if you just want to scan against a limited amount of sites that you focus on. Simply right-click the host name in the site map and “Copy URLS in this branch” to a .txt file and remove all query parameters with the bash command below. This approach can also be used after recon using your output from gau, where you would have to use a status checker like httpx to sort out invalid folders.

cat urls.txt \

| sed -E 's|https?://||' \

| sed -E 's|\[?#\].\*||' \

| sed -E 's|/\[^/\]\*\.\[a-zA-Z0–9\]+$||' \

| awk -F/ '{

path = $1;

for (i = 2; i \<= NF && i \<= 11; i++) {

path = path "/" $i;

print path "/";

}

}' | sort -u > path.txt

Important note: If you are adding the same site multiple times with different directories, make sure to lower your rate limit in Nuclei with -rl 20, for example, to avoid potential DoS attacks.

**Results from fuzzing and Nuclei scans against identified endpoints**

One of the web servers belonging to NASA turned out to have a Drupal installation that was working as intended in the main folder, but the /api/ directory exposed the source code of its PHP files. This was initially discovered by identifying the index.php file while doing further fuzzing against the folder, which made me fingerprint that Drupal was being used and led me to the configuration file at settings.php, which had the credentials for MySQL stored in plaintext.

Another subdomain at the Department of Veterans Affairs exposed a private key in /php/key.pem, alongside an example.php file containing functionality for decrypting SAML responses. The exact impact would depend on how the exposed key was used, but disclosure of private cryptographic material alongside code handling SAML responses could potentially have resulted in multiple attack vectors, such as SAML replay attacks, user impersonation or privilege escalation from leaked attribute data.

One web server also turned out to have a .zip file with 445 MB of data in it, which contained addresses, personal phone numbers and other information on hundreds of users in documents that were revealed through fuzzing the identified /tmp/ directory.

I also found a WordPress site under the /wp/ directory of a Fortune 500 company’s domain. The directory contained a publicly accessible SQL dump with an administrative user’s password hash, which could result in a full compromise of the site.

Another subdomain belonging to the same organization also exposed its public key on the web server. While the public key itself had limited security impact, further analysis led me to the /private/ directory, which exposed other files from the /home/ directory, including the .viminfo and .bash\_history files. These files revealed several possibilities for lateral movement, including exposed bearer tokens for internal Quality Assurance (QA) API endpoints.

I also discovered multiple cases of elmah.axd files that were exposed in the production environment of various web servers belonging to private companies and government agencies. All of them could have had severe consequences, but the most critical example was a KYC (Know Your Customer) platform belonging to a major organization, which revealed the traffic of all the users, including their session cookies. The platform is being used by a large amount of users, who have a legal obligation to submit pictures of their passports in the system. As a result, anyone could have monitored this endpoint to perform session hijacking against other users and compromised their passport information.

**Checking the results for directory listing**

You can also use the Nuclei pattern-matching to check for directories that have directory listing enabled, which can lead to other sensitive info being disclosed. This was attempted by using the template at [https://github.com/projectdiscovery/nuclei-templates/blob/main/http/miscellaneous/directory-listing.yaml](https://github.com/projectdiscovery/nuclei-templates/blob/main/http/miscellaneous/directory-listing.yaml) against all endpoints that returned a 200 status.

As an example, this approach led me to a government web server that had a directory listing at a web server belonging to the National Oceanic and Atmospheric Administration (NOAA) with directory listing enabled in the /pub/ directory, which led me to a folder with an old .php file, which revealed the database credentials for their web server in the PHP source code.

Additionally, I found a Directory listing vulnerability on a web server belonging to the Department of Homeland Security, where the directory /static/ revealed the folder named docs, which contained manuals for their APFS for users with various roles. While this is not confidential or classified information, it is still marked as “For official use only”.

**Conclusion**

While the approach did take a long time considering the total amount of reported vulnerabilities, it was interesting to observe the severity of some of the discoveries caused by legacy content that had likely been forgotten over time. Some of these issues may have gone unnoticed for a long time, because identifying them required more targeted fuzzing beyond the application’s main directories.

From a defensive perspective, developers and system administrators should regularly review the publicly accessible content on their web servers, remove obsolete files and directories, and ensure that sensitive content is not unintentionally exposed. This is particularly important when transitioning from development or testing environments to production, where temporary files, debug information, and legacy content may inadvertently be left behind.
