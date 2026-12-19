# Mastering Burp Intruder

- **Source URL:** https://medium.com/@nidhinchandranr/mastering-burp-intruder-sniper-battering-ram-pitchfork-cluster-bomb-58c6db3950b0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251028003127/https://medium.com/@nidhinchandranr/mastering-burp-intruder-sniper-battering-ram-pitchfork-cluster-bomb-58c6db3950b0
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11384 (id 11384)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Mastering Burp Intruder: Sniper, Battering Ram, Pitchfork & Cluster Bomb

Practical guide to Burp Intruder’s four attack modes, with examples for login testing and web security beginners.

Burp Suite Intruder automates HTTP attacks, from brute forcing logins to fuzzing parameters. In this post, you’ll learn how to use each attack mode with practical examples, so you understand when and how to apply them effectively.

## **Introduction**

Burp Suite is a core tool for web application security testers. Its Intruder module automates customized HTTP attacks such as fuzzing, brute forcing, and parameter manipulation. This allows testers to probe for vulnerabilities in login, authentication, and input-handling logic efficiently.


**Important: Only run Intruder attacks against systems you own or have explicit permission to test. Unauthorized testing is illegal and unethical.**


In this post, we’ll explore each Intruder attack mode, understand when to use it, and see an example of each using a simple login form.

## Getting Started

1\. Capture the login request using Burp Proxy.

2. Right-click the request → Send to Intruder.

3. Go to the Positions tab and clear all automatically highlighted positions.

4. Highlight the password parameter and mark it as a payload position using the “Add §” button.

5. Move to the Payloads tab and load your password list.

## Attack Types Explained

## 1. Sniper Attack

Use case: Testing one parameter at a time with multiple payloads.


In Sniper mode, Intruder tests one payload position at a time. It substitutes each payload sequentially while keeping all other parameters constant.


Example:

If you marked only the password parameter, and you have 100 passwords in your list, Intruder will send 100 requests — each with one password substituted in.


When to use:

— Fuzzing a single parameter (e.g., password, input field, cookie value).

— Simple brute-force or injection testing.

## 2. Battering Ram Attack

Use case: Sending the same payload to multiple positions simultaneously.


In Battering Ram, the same payload is inserted into all marked positions in each request. If you have multiple parameters that share the same value, this mode saves time.


Example:

Suppose both “username” and “password” parameters must have identical values — the same payload will be tested in both fields together.


When to use:

— Parameters that must match (like API key and token).

— Testing reflected values in multiple parameters.

## 3. Pitchfork Attack

Use case: Using multiple payload lists in parallel.


Pitchfork mode advances each payload list in lockstep — payload 1 from list A with payload 1 from list B, and so on. Each position uses its own payload list.


Example:

Payload set 1 = usernames

Payload set 2 = passwords

Intruder will pair user1 with pass1, user2 with pass2, etc. If the lists are unequal in length, Burp stops when the shortest list ends.


When to use:

— Credential pairs where usernames and passwords correspond by order.

— Testing parameters that must be updated together.

## 4. Cluster Bomb Attack

Use case: Testing every combination of multiple payload lists.


Cluster Bomb generates the Cartesian product of all payload sets — every username × every password. It’s extremely powerful but can generate a huge number of requests.


Example:

10 usernames × 100 passwords = 1,000 requests


When to use:

— Credential brute forcing, where you want to test all possible combinations.

— Fuzzing multiple parameters with different payload lists.


**Caution**: Cluster Bomb can send thousands of requests quickly — always use responsibly and only within authorized scopes.

## Analyzing Results

Once the attack completes:


— Sort results by Status, Length, or Response Time.

— Look for anomalies — for example, a 302 redirect, a different Content Length, or a missing “Invalid password” message may indicate valid credentials.

**Next Steps**

Now that you understand Intruder’s attack modes, try these next steps:


1. Explore the Burp Web Security Academy labs to practice safely.

2. Experiment with different payload types (numbers, fuzz strings, encoders).

3. For high-volume testing, try Turbo Intruder.

4. Always respect target authorization and ethical boundaries.

## Conclusion

Burp Intruder is a versatile module that can automate and accelerate web application testing. By understanding its four attack modes — Sniper, Battering Ram, Pitchfork, and Cluster Bomb — you can craft more efficient and targeted test cases while keeping your testing ethical and effective.

## References

[Burp Intruder](https://portswigger.net/burp/documentation/desktop/tools/intruder)

[Burp Intruder attack types](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/attack-types)

[Burp Intruder payload positions](https://portswigger.net/burp/documentation/desktop/tools/intruder/configure-attack/positions)

[Burp Turbo Intruder](https://github.com/PortSwigger/turbo-intruder)
