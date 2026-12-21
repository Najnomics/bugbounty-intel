# ️ Sensitive Data Exposure via WP-JSON in WordPress

- **Source URL:** https://medium.com/@noorsaper64/%EF%B8%8F-sensitive-data-exposure-via-wp-json-in-wordpress-d1dee7318d3b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251012174739/https://medium.com/@noorsaper64/%EF%B8%8F-sensitive-data-exposure-via-wp-json-in-wordpress-d1dee7318d3b
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9768 (id 9768)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
🕵️ Sensitive Data Exposure via WP-JSON in WordPress

🔍 Overview of the Vulnerability

The WordPress REST API exposes certain user information through public endpoints. Specifically, the endpoint:

/wp-json/wp/v2/users/

returns a list of all registered authors or contributors along with metadata such as:

usernames (slugs)

user IDs

profile links

display names

This information can aid attackers in further exploitation, such as brute force or enumeration attacks.

---

🎯 Business Impact

Exposed user data may lead to:

✅ Username Enumeration — enabling attackers to identify valid login names

✅ Brute Force Attacks — using identified usernames to guess passwords

✅ Targeted Phishing — by crafting messages aimed at specific users

Example usernames found:

Author A

Author B

These names can be targeted using automated tools like Hydra, Burp Suite Intruder, or custom scripts.

---

🧪 Steps to Reproduce

1️⃣ Open a browser or use curl:

curl https://\<hidden-target>/wp-json/wp/v2/users/

Or simply visit:

https://\<hidden-target>/wp-json/wp/v2/users/

2️⃣ Observe the response:

You will receive a JSON array with user data:

\[

{

"id": 1,

"name": "Author A",

"slug": "author-a",

"link": "https://\<hidden-target>/author/author-a/"

},

...

\]

---

🛡️ Recommended Mitigation

To prevent this issue:

❌ Disable public REST API access for unauthenticated users.

✅ Use plugins like Disable REST API or apply custom code:

add\_filter('rest\_endpoints', function($endpoints) {

if (isset($endpoints\['/wp/v2/users'\])) {

unset($endpoints\['/wp/v2/users'\]);

}

return $endpoints;

});

🔐 Hide author archives and use numeric/internal IDs for internal systems.

---

📌 Final Thoughts

Even though this type of exposure may seem harmless at first, it significantly lowers the bar for attackers. Enumeration is often the first step in targeted attacks, and restricting access to user data is a simple but effective way to reduce risk.

---

📚 References

WordPress REST API Docs

OWASP – Sensitive Data Exposure
