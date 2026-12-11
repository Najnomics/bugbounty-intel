# Fuzzing to Kubernetes to IDOR to PII leak

- **Source URL:** https://nityanandjha18.medium.com/fuzzing-to-kubernetes-to-idor-to-pii-leak-dae0dda70090?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240603222140/https://nityanandjha18.medium.com/fuzzing-to-kubernetes-to-idor-to-pii-leak-dae0dda70090
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5547 (id 5547)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Fuzzing to Kubernetes to IDOR to PII leak

During a recent VAPT engagement on a website, I encountered an intriguing situation. While fuzzing, I received a status code 200 response on the /kubelet endpoint. However, when accessing it, I was met with a 403 error page. Recognizing that kubelet is typically associated with Kubernetes, I attempted various sensitive Kubernetes paths, hoping to uncover something significant. Despite my efforts, none of them proved fruitful.

A few days earlier, I had come across a post mentioning receiving HTTP status 403 on /kubernetes but status 200 on /metrics. This prompted me to explore further. To my delight, accessing the /metrics endpoint revealed logs. Delving deeper into these logs, I stumbled upon an endpoint /api/v1/profile/{username}. This piqued my interest, as it hinted at potential user-related information.

Eager to investigate further, I devised a bash script to extract all usernames associated with this endpoint. Once I had compiled a list of usernames, I created another script to automate CURL requests for each username, capturing the resulting data in JSON format. With each request, I discovered that every username yielded data related to their respective accounts.

Thanks for reading 😊
