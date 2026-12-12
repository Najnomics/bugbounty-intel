# MultiCode — picoCTF Writeup (Layered Encoding Explained)

- **Source URL:** https://medium.com/@may.hack/multicode-picoctf-writeup-layered-encoding-explained-4f200da8a38d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260502121650/https://medium.com/@may.hack/multicode-picoctf-writeup-layered-encoding-explained-4f200da8a38d
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13445 (id 13445)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# MultiCode — picoCTF Writeup (Layered Encoding Explained)

## Challenge Description

We are given an encoded message with multiple layers of obfuscation.

👉 Goal:

**Identify each encoding layer and decode step-by-step to recover the flag**

## Understanding the Core Concept

## 🔹 What is Multi-layer Encoding?

Sometimes data is encoded multiple times using different techniques:

- Base64
- Hex
- URL Encoding
- ROT13

👉 Each layer must be decoded **in correct order**

## Step-by-Step Exploitation (Follow Exactly)

## Step 1 — Given Input

`NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4NzE3MTMwMzM3MjczNzIyNTM3NDQ=`
## Step 2 — Base64 Decode

`echo "NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4NzE3MTMwMzM3MjczNzIyNTM3NDQ=" | base64 -d`
## Output:

`637670625047532537426172666772715f72617030717661745f3871713033727372253744`
## Why Base64?

- Ends with `=`
- Common encoding pattern

## Step 3 — Hex Decode

`echo "637670625047532537426172666772715f72617030717661745f3871713033727372253744" | xxd -r -p`
## Output:

`cvpbPGS%7Barfgrq_rap0qvat_8qq03rsr%7D`
## Why Hex?

- Only characters: `0-9 a-f`

## Step 4 — URL Decode

`echo "cvpbPGS%7Barfgrq_rap0qvat_8qq03rsr%7D" | python3 -c "import sys,urllib.parse;print(urllib.parse.unquote(sys.stdin.read().strip()))"`
## Output:

`cvpbPGS{arfgrq_rap0qvat_8qq03rsr}`
## Why URL Encoding?

- `%7B` → `{`
- `%7D` → `}`

## Step 5 — ROT13 Decode

`echo "cvpbPGS{arfgrq_rap0qvat_8qq03rsr}" | tr 'A-Za-z' 'N-ZA-Mn-za-m'`
## Output:

`picoCTF{nested_enc0ding_8dd03efe}`
🎉 **FLAG CAPTURED**

## Why This Works

Each layer was applied sequentially:

1. Original flag
2. ROT13
3. URL encoding
4. Hex encoding
5. Base64 encoding

👉 We reversed them step-by-step

## Attack Summary

1. Identify Base64
2. Decode to Hex
3. Decode Hex to text
4. URL decode
5. Apply ROT13

## Key Learnings

- Always look for encoding patterns:
- `=` → Base64
- `%` → URL encoding
- hex chars → Hex
- Solve from **outermost layer → innermost**
- Tools:
- `base64`
- `xxd`
- `python`
- `tr`

## Python Automation Script

```
import base64
import codecs
import urllib.parse
```
data = "NjM3NjcwNjI1MDQ3NTMyNTM3NDI2MTcyNjY2NzcyNzE1ZjcyNjE3MDMwNzE3NjYxNzQ1ZjM4NzE3MTMwMzM3MjczNzIyNTM3NDQ="step1 = base64.b64decode(data).decode()

step2 = bytes.fromhex(step1).decode()

step3 = urllib.parse.unquote(step2)

step4 = codecs.decode(step3, 'rot\_13')print(step4)

## Final Flag

`picoCTF{nested_enc0ding_8dd03efe}`
## Conclusion

This challenge demonstrates:

👉 **Encoding ≠ Encryption**

Even multiple layers can be reversed easily if:

- You recognize patterns
- Decode step-by-step

## 📬 Stay Connected

If you found this helpful and want to learn more about **web security, hands-on labs**, feel free to follow me for upcoming posts.

✍️ Follow me for more cybersecurity write-ups

🔗 **LinkedIn** — [codermayank](https://www.linkedin.com/in/codermayank/)

📸 **Instagram** — [@mayhack\_](http://instagram.com/mayhack_)

Tags: #BugBounty #EthicalHacking #ChatGPT #CyberSecurity #AIforSecurity #PenetrationTesting #HackerOne #Bugcrowd #WebSecurity #InfoSec
