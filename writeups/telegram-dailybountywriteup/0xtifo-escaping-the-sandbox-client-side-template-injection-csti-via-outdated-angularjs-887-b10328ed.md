# Escaping the Sandbox

- **Source URL:** https://medium.com/@0xTifo/escaping-the-sandbox-client-side-template-injection-csti-via-outdated-angularjs-887cc278f54a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260429002610/https://medium.com/@0xTifo/escaping-the-sandbox-client-side-template-injection-csti-via-outdated-angularjs-887cc278f54a
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13417 (id 13417)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Escaping the Sandbox: Client-Side Template Injection (CSTI) via Outdated AngularJS

## Introduction

In this write-up, I will share my findings regarding a **Client-Side Template Injection (CSTI)** vulnerability I discovered while hunting on the **Ecwid API Playground**. The vulnerability stems from the use of an outdated version of the **AngularJS** library.

## The Discovery (Recon)

While inspecting the target `https://api-playground.ecwid.com/`, I always make it a habit to check the versions of the third-party libraries being loaded. Using the browser's developer tools, I noticed that the application was pulling a very specific version of AngularJS from a CDN: [https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.3.15/angular.js](https://cdnjs.cloudflare.com/ajax/libs/angular.js/1.3.15/angular.js)

## The Vulnerability: Why version 1.3.15?

AngularJS version 1.3.15 is notorious in the security community. It features a “Sandbox” that was intended to prevent the execution of arbitrary JavaScript. However, several researchers have found ways to bypass this sandbox (Sandbox Escape).

## The Exploit (Proof of Concept)

To confirm the vulnerability, I needed a payload that could break out of the expression sandbox. I used the following payload which targets the `constructor` and `prototype` to execute an `alert()`:

JavaScript

`{{'a'.constructor.prototype.charAt=[].join;$eval('x=1}alert(1)//');}}`
**How it works:** The payload manipulates the `charAt` function and uses `$eval` to break the expression string, allowing the execution of the `alert(1)` command within the browser context.

## The Impact

Although this was reported and acknowledged as **Informational (P5)** by the Bugcrowd team, the potential impact of CSTI includes:

- **Reflected XSS:** Stealing session tokens or OAuth keys.
- **UI Redressing:** Modifying how the page looks to the user.
- **Trust Erosion:** Developers using an API playground expect a secure environment for testing their keys.

## Conclusion & Remediation

The fix is simple but often overlooked: **Keep your dependencies updated.** Moving to a modern version of Angular (or a patched LTS version) and implementing a strict **Content Security Policy (CSP)** would mitigate this risk entirely.
