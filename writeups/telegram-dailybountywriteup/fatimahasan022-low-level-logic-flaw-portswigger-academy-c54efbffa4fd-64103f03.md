# Low-level logic flaw — PortSwigger Academy

- **Source URL:** https://medium.com/@fatimahasan022/low-level-logic-flaw-portswigger-academy-c54efbffa4fd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251127035114/https://medium.com/@fatimahasan022/low-level-logic-flaw-portswigger-academy-c54efbffa4fd
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11795 (id 11795)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Business Logic Vulnerabilities — Hands-On Lab Series (PortSwigger Academy)

## Lab 1 — Low-level logic flaw

Lab Explanation

*This lab doesn’t adequately validate user input. You can exploit a logic flaw in its purchasing workflow to buy items for an unintended price. To solve the lab, buy a “Lightweight l33t leather jacket”.*

**What is the vulnerability in this application ?**

The Vulnerability is called **Integer Overflow**

Integer overflow occurs when an application performs arithmetic using a fixed-size numeric data type — such as a 32-bit signed integer — that cannot represent values beyond a certain limit. When the application’s calculations exceed that limit, the stored value “wraps around” into the negative range, producing an incorrect and often drastically smaller result.

In many systems, prices, quantities, and subtotals are handled using 32-bit integers. A signed 32-bit integer can store values only between:

`-2,147,483,648 and 2,147,483,647`
If the subtotal grows beyond **2,147,483,647**, it cannot fit in memory. Instead of throwing an error, the value overflows and wraps around to the negative end of the range. For example:

`2,147,483,647 + 1  →  -2,147,483,647`
From this point forward, every additional increase continues moving the number upward through the negative range until it eventually crosses back into positive territory again. This wrapping behaviour is a direct consequence of how binary representations are stored in fixed-width registers.

When a pricing system does not validate these arithmetic results on the server side, the overflow can be manipulated to produce an incorrect subtotal. By repeatedly adding items — or otherwise forcing the system to continue performing calculations — the total can be pushed past the maximum representable value, causing it to wrap and settle on an artificially small positive amount.

## Detecting Integer Overflow with Burp Suite Intruder

In this setup, I configured Burp Suite Intruder to repeatedly send the same **Add to Cart** request in order to force the subtotal to grow until it reached the integer overflow boundary.

## Why the quantity is set to `99`

The application only accepts **two-digit quantities** per request.

If you try to send a large number (e.g., 500 or 1000), the server rejects it or resets it.

So the maximum value I can add in a single request is:

`quantity=99`
This means:

- Each request contributes **+99** to the subtotal
- To overflow the integer value stored server-side, I need to repeat this request many times
- Therefore, instead of increasing the quantity, I repeat the entire request

Start the attack and continue refreshing the webpage to see if the total amount negative number .

After starting the Intruder attack, the repeated Add-to-Cart requests pushed the subtotal past the maximum 32-bit integer value. As a result, the total wrapped around into the negative range, producing the large negative amount shown in the cart.

Solution of the Lab

Empty the cart and this time we will send 323 Add-to-Cart requests.

**Why we send 323 Add-to-Cart requests**

A 32-bit signed integer can store numbers only up to **2,147,483,647**.

Every time we add one jacket, the system adds **1337** to the total.

If we repeat this enough times, the subtotal becomes so large that it reaches the 32-bit limit.

After about **323 additions**, the calculation crosses that maximum value, and the number **overflows** into the negative range.

After the attack , the total price is negative but not too huge negative number.

Go to repeater tab and add 47 jackets and it will bring the total to -$1221.96.

Now I will add this product to make the total value less that $100 but still a positive value.

Now the total is $24.60 and we can place the order .
