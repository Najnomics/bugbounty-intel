# When a Dot Breaks Your App’s Trust Model (An Android Deep Link Story)

- **Source URL:** https://medium.com/@Blaze29/when-a-dot-breaks-your-apps-trust-model-an-android-deep-link-story-d16b1ad9e4c7?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@Blaze29
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15009 (id 15009)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
#### A story about deep links, WebViews, and a URL trick that’s older than you’d think

A while back I was poking around a mobile app’s deep link handling — the kind of thing that’s easy to skip, since “it’s just opening a screen, how dangerous can that be?” That assumption is exactly why this bug existed.

#### What a deep link actually is

Before getting into the bug, it’s worth explaining what a deep link even is, because the whole vulnerability lives inside this one convenience feature.

Normally, tapping an app icon opens its home screen. A deep link is a special kind of URL — something like redactedapp://open?route=/wallet — that lets a link, a push notification, an SMS, a QR code, or even another app tell this app “skip the home screen, open this exact screen instead.” Apps use them everywhere: a payment app opening straight to a specific invoice, a social app opening a specific post someone shared, a banking app resuming a half-finished transfer. It’s a genuinely useful feature.

The data carried by an incoming deep link should always be treated as potentially attacker-controlled input. Anyone who can invoke the app’s deep-link entry point may be able to craft a link and send it to a victim. The entire security of a deep link handler depends on how carefully the app treats that input once it arrives. This story is about an app that didn’t treat it carefully enough.

#### The setup

The rule this particular app followed was simple: take the route= part of the link, and glue it onto the end of the app’s own trusted base URL. Something like:

base URL:  https://trader.example-redacted.app

route: /wallet

result: https://trader.example-redacted.app/wallet

Looks harmless. The app then loads that final URL inside a WebView — a browser-without-a-browser-UI embedded inside the app itself.

#### Where it breaks

Here’s the part that made me stop and actually dig in: the app never checked what was being glued onto the base URL. It just concatenated two strings and trusted the result.

DNS names are hierarchical and read from right to left. In this example, the registrable domain is attacker.com, while everything to its left is simply a subdomain controlled by whoever owns that domain. So if I send this link:

redactedapp://open?route=.attacker.com/x

The app builds:

https://trader.example-redacted.app.attacker.com/x

Read that again slowly. It looks like trader.example-redacted.app. Your eye wants to stop reading at .app. But .app here isn’t the end of the domain — it’s just another label. The actual owner of this address is attacker.com. trader.example-redacted.app is nothing more than a subdomain label the attacker chose, purely to fool the eye.

This is the kind of bug that doesn’t need a buffer overflow or a clever bypass — it needs a developer who treated string-prefix checks as URL validation and assumed that was enough.

#### The attacker mindset

Deep link checks usually focus on intent injection — can I open an activity I shouldn’t? That’s an important check, but it’s easy to stop there. I kept going with one extra, boring-sounding question: “Does the app validate the destination URL, or does it just trust whatever’s appended to it?”

That single question is the whole bug. No fuzzing, no decompiler magic required to find it — just the discipline of tracing where user-controlled input ends up, instead of assuming “it’s just a route parameter.”

#### Confirming it

Decompiling the APK revealed the following logic, with the original scheme and obfuscated field names anonymized for publication:

```
public final void g() {
    if (getIntent().getData() != null) {
        String prefix = "redactedapp://open?route=";
        if (getIntent().getData().toString().startsWith(prefix)) {
            this.baseUrl += getIntent().getData().toString().substring(prefix.length());
        } else if (getIntent().getData().toString().startsWith(this.baseUrl)) {
            this.baseUrl += getIntent().getData().toString().substring(this.baseUrl.length());
        }
    }
}
```
with baseUrl initialized to “[https://trader.example-redacted.app](https://trader.example-redacted.app)".

The first branch handles the deep-link scheme itself. The second branch is also worth examining. It checks whether the incoming URL string starts with the existing base URL, then appends the remaining characters.

At first glance, this might look like a way to handle URLs already associated with the application. But it’s still just a string-prefix check, not an origin validation.

For example, [https://trader.example-redacted.app.attacker.com/x](https://trader.example-redacted.app.attacker.com/x) would also satisfy that condition. The code would then reconstruct the entire incoming URL, including the attacker-controlled hostname.

The important distinction is that neither branch validates the actual destination before passing it to the WebView.

No validation of the resulting URL’s parsed host or origin. No allow-list of valid paths. Just string-prefix checks and raw string concatenation, handed straight to:

webView.loadUrl(baseUrl + pathSuffix);

Here, pathSuffix is the legitimate query string the app itself appends once the route is resolved — unrelated to the attacker-controlled portion; the vulnerability lives entirely in how baseUrl gets built in the first place.

To prove it wasn’t theoretical, I set up a local HTTPS server and a hosts entry routing trader.example-redacted.app.attacker.com to it, then fired:

adb shell am start -a android.intent.action.VIEW -d "redactedapp://open?route=.attacker.com/x"

In this lab setup, the hosts entry was added on the test device/emulator itself. A real attacker needs no such trick — since they already control attacker.com outright, they can simply point whatever subdomain they like at their own infrastructure.

logcat confirmed the app itself logging the exact poisoned URL it was about to load. Burp’s proxy history showed the request actually leaving the app and landing on my controlled server. And the WebView — with no address bar, remember — happily rendered my page, with nothing in the interface to tell the user it wasn’t part of the real app.

#### It gets more interesting

This WebView also had a JavaScript bridge exposed via addJavascriptInterface() — a native-code object the webpage running inside it can call directly. I dropped this into the page my fake server served:

\<script>

document.body.innerHTML += window.RedactedBridge.getDeviceTheme();

\</script>

It worked. A page served from a domain I owned could call live methods on the app’s internal bridge object. The important detail here isn’t that the WebView “couldn’t tell” which domain it was looking at — it’s that addJavascriptInterface() exposes the injected object to every frame inside the WebView, with no built-in mechanism to verify the origin of the frame calling it.

#### What this doesn’t mean

Being precise matters more than sounding scary. I checked the bridge’s other exposed methods carefully: no session tokens, no stored credentials, no file-system access were reachable this way. This wasn’t remote code execution, and no session hijacking was demonstrated. The real, provable impact was:

A convincing in-app phishing surface. Because the WebView has no address bar, an attacker can build a page that visually mimics the app’s legitimate login or transaction-confirmation screens, rendered inside an interface the user already trusts.

Permission dialogs on attacker’s terms. One exposed bridge method could trigger the app’s native notification-permission request flow — letting attacker-controlled content time a genuine Android system dialog right after a fake “enable security alerts” message. The dialog itself is still Android’s, but its timing and framing are handed to the attacker.

Mass distribution via a single link. Since the whole trigger is just a clickable URI scheme, this is weaponizable at scale through SMS, ads, or QR codes — anyone with the app installed who taps the link lands on the attacker’s page, inside their own trusted app.

#### The fix

The recommendation was three layered defenses, because relying on just one is how this bug happened in the first place:

One, stop concatenating strings. Parse the incoming value as a proper Uri and validate its structure, or better: maintain an allow-list of valid in-app routes and reject anything that doesn’t match exactly.

Two, implement a strict navigation policy end to end: validate the initial URL before it ever reaches loadUrl(), then use WebViewClient.shouldOverrideUrlLoading() as an additional check for page-initiated navigations and redirects (it isn’t called for navigations the app itself starts via loadUrl(), nor for POST requests, so it can’t be the only line of defense). Always validate the exact scheme and host, never a startsWith() prefix match.

Three, reconsider whether addJavascriptInterface() bridges belong on a WebView that can ever load untrusted content at all.

This bug has since been fixed.

#### The takeaway

If you’re hunting or pentesting: deep link handlers are a goldmine not because they’re exotic, but because they’re boring enough that nobody re-checks them twice. The question that cracks most of these bugs isn’t clever — it’s just: “what happens to the thing the user controls, after my code touches it?” In this case, a single dot and some trust in startsWith() was the whole story.
