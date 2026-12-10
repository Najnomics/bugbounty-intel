# Bypassing Proton Mail’s Android App-Lock with a Single mailto

- **Source URL:** https://medium.com/@kenjisubagja/bypassing-proton-mails-android-app-lock-with-a-single-mailto-intent-250-bounty-20b8958c70e1
- **Fetched from:** https://medium.com/feed/@kenjisubagja
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15042 (id 15042)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Bypassing Proton Mail’s Android App-Lock with a Single mailto: Intent ($250 Bounty)

*How one unprivileged intent skipped Proton Mail’s PIN lock and exposed the entire inbox — no root, no password, no user interaction.*

### Background

Proton Mail for Android (ch.protonmail.android) provides an in-app **App-Lock** (PIN/biometric) with an **Immediate** auto-lock option to protect your mailbox if someone briefly has physical access to your unlocked phone.

While testing **v7.10.4** on a non-rooted Android 12 device (SELinux Enforcing, ro.debuggable=0), I found that the entire App-Lock could be bypassed with a single mailto: intent. Proton verified the bug, patched it, and rewarded it with a **$240 bounty**.

### Recon

Checking AndroidManifest.xml revealed **11 exported components**, all with android:permission="null", including 5 activity aliases (.MainActivity, .RoutingWeather, .RoutingNotes, .RoutingCalculator, and .RoutingActivity).

.RoutingActivity caught my attention because it is exported (android:exported="true") and handles android.intent.action.VIEW intents for the mailto: scheme.

The obvious question: *does the App-Lock gate run on mailto: deep links?*

### The Bypass

First, I enabled **PIN App-Lock** with **Immediate** auto-lock and verified the app was locked (adb exec-out screencap returned 0 bytes due to FLAG\_SECURE, and uiautomator dump confirmed the PIN prompt was showing).

Then, while the PIN screen was active, I ran one unprivileged command:

adb shell am start -a android.intent.action.VIEW \

-n ch.protonmail.android/.RoutingActivity \

-d 'victim@proton.me?subject=applock-bypass-poc&body=deterministic'

### What happened next:

1. **No PIN prompt — Composer opens immediately:** The mail composer popped straight up, leaking the signed-in account address in the From: field (victim@proton.me).
2. **Send email while locked (Integrity):** Tapping **Send** actually delivered the email from the locked account.
3. **Tap X → Full Inbox access (Confidentiality):** Closing the composer didn't return to the PIN screen — it dropped straight into the **full Inbox**, with every email readable and openable.

No PIN or biometric was ever entered.

### Why It Happened & Impact

App-Lock was enforced on the normal launcher/resume flow, but the mailto: VIEW route on .RoutingActivity jumped directly to the composer before the lock check ran — and closing the composer landed straight in the inbox.

Because .RoutingActivity has exported="true" and permission="null", this isn't limited to ADB: any co-installed app (with zero permissions) or an attacker with brief physical access can trigger the intent to read the entire mailbox and send emails as the victim.

### Takeaway

When testing Android App-Locks, never stop at MainActivity. Always test exported aliases, deep links, and mailto: / ACTION\_SEND handlers — and if one opens a secondary screen like a composer, **always check where the Back or Close (X) button takes you.**

#BugBounty #AndroidSecurity #MobileSecurity #Cybersecurity #InfoSec #ProtonMail #BugBountyWriteup #AndroidHacking #AppSec
