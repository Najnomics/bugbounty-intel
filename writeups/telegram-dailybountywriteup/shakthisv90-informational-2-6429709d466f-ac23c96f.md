# INFORMATIONAL #2

- **Source URL:** https://medium.com/@shakthisv90/informational-2-6429709d466f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905080806/https://medium.com/@shakthisv90/informational-2-6429709d466f
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10526 (id 10526)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# INFORMATIONAL #2

**cross\_site\_scripting\_xss.reflected.self**


**Affected URL:** `https://target.com/hc/en-us?feed=<img src=q onerror=prompt(8)>`

During my testing adventures, I stumbled upon a quirky little bug: a **Reflected XSS** that only triggers if you paste a payload into your own browser console. In other words, it’s a classic **self-XSS** — like pranking yourself rather than anyone else. No sneaky hacker can exploit this remotely; it only works if you willingly cooperate.

Still, I’m reporting it, and here’s why:

- **Awareness of Input Reflection:** Even though it’s just a harmless pop-up, it shows the site happily echoes whatever you type. It’s like a mirror that doesn’t check if you’re holding a stick of dynamite — something to keep an eye on for the future.
- **Demonstration for Best Practices:** Think of it as a gentle nudge: “Hey devs, always sanitize and escape user inputs!” Better safe than sorry when the next vulnerability isn’t quite so friendly.
- **Educational Value:** Self-XSS is basically the safe playground of web security. You get to see XSS in action without anyone getting hurt, like a science experiment in a sealed box.
- **Proactive Disclosure:** Even minor findings are worth a shout-out. It shows a culture of **responsible security and curiosity**, and maybe saves someone from a bigger headache down the line.

## 2. vulnerability Details

**Type:** Self XSS (Reflected XSS variant)

**Location:** `feed` parameter in the URL

1. Open the browser console (F12 → Console).
2. Paste the following payload:

`<img src=q onerror=prompt(8)>`
1. Press Enter.
2. A pop-up box displaying the number `8` appears.

**Observation:** The website reflects user input unsanitized, but the code **does not execute automatically** when visiting the URL; it only executes in the user’s console.

## 3. Impact

Because this is **self-XSS**:

- **No external attacker can exploit this.**
- There is **no risk of session hijacking, data exfiltration, or malicious redirects**.

**Impact Assessment:** Informational. Useful as a reminder to always sanitize input.

## 4. Recommendations

Even though this is non-exploitable, these practices improve overall security posture:

1. **Input Validation & Sanitization:** Escape or remove HTML/JavaScript content from user inputs.
2. **Content Security Policy (CSP):** Enforce strict CSP to reduce the risk of accidental XSS.
3. **User Education:** Advise users **never to paste untrusted code into the console**.

## 5. conclusion

This report demonstrates a **self-XSS scenario**, triggered only via console interaction. It is **safe for testing purposes** and highlights the importance of proper input sanitization. While the vulnerability does **not pose a risk to users**, it serves as a reminder of best practices in web security.
