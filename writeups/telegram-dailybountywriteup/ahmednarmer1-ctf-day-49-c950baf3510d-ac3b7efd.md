# CTF Day(49)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-49-c950baf3510d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821172303/https://medium.com/@ahmednarmer1/ctf-day-49-c950baf3510d
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10485 (id 10485)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(49)

# picoCTF Web Exploitation: JaWT Scratchpad

# Introduction

**JWT (JSON Web Token)** is a compact token format used to securely send information between a server and a client. It’s made up of three parts: `header.payload.signature`, and it's often used for login systems and API authentication.

1. **Header**
Contains metadata about the token, such as the type (`JWT`) and the signing algorithm (e.g., `HS256`).
2. **Payload**
Holds the actual data or “claims” — like the user ID, role, or email. This part is Base64-encoded but**not encrypted**, so it can be easily read.
3. **Signature**
A hashed value created using the header, payload, a secret key, and the specified algorithm. It ensures the token hasn’t been tampered with

In the **header**, there’s a key called `"alg"` — short for **algorithm**. This tells the server which algorithm was used to sign the token, like:

- `"HS256"` for HMAC with a secret key
- `"RS256"` for RSA using a public/private key pair
- `"none"` which means **no signature at all**

In JWTs using the **HS256** algorithm, if the secret key is weak or easy to crack, an attacker can forge a valid token. By modifying the payload — for example, changing the `role` from `user` to `admin`—and re-signing it with the cracked key, they can escalate their privileges.

# Challenge Walkthrough

Reading the challenge title **“JaWT”** immediately hinted that the target was related to **JWT** (JSON Web Tokens).

Upon accessing the lab, we found a single input field for logging in with any name. We entered **ahmed**, and after logging in, the application generated a **JWT (Base64 encoded)** for our session=> eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9. (Header)

```
{
    "typ": "JWT",
    "alg": "HS256"
}
```
eyJ1c2VyIjoiYWhtZWQifQ. (Payload)

```
{
    "user": "ahmed"
}
```
MpZ4RxJed7v72frLBCx79jQYo8WIDRGc8DJzzVtw6Tg (Signature)

This section validates the token and checks if the token has been tampered. So if we try to change the value of the token or the user field to admin, this section won’t allow that to happen and will give out errors.

The token here uses HS256 algorithm. So, if a weak secret key was used to sign a token then maybe we can try a brute-force attack to get that secret key.

we will use [https://github.com/openwall/john](https://github.com/openwall/john) John the Ripper tool and rockyou wordlist [https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt](https://github.com/brannondorsey/naive-hashcat/releases/download/data/rockyou.txt)

`john jwt.txt --format=HMAC-SHA256 --wordlist=/home/rockyou.txt`
With the secret key **ilovepico**`"user": "admin"` and re-sign it using the same key.

using [jwt.io](https://www.jwt.io/)

Finally, we replaced the original JWT in our browser with the newly signed token. This granted us admin privileges and completed the challenge.

# The Point of This Lab

Nothing complex here just an introduction to **JWT**, why it’s important to use a strong secret key, and a brief look at the **John the Ripper** tool for cracking weak keys.
