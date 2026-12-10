# I Found a Real Path Traversal Worth €600 — They Called It “Informative” Because “A Malicious App…

- **Source URL:** https://medium.com/@Vishw04/i-found-a-real-path-traversal-worth-600-they-called-it-informative-because-a-malicious-app-3d9aa4cb4ba0
- **Fetched from:** https://medium.com/feed/@Vishw04
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### I Found a Real Path Traversal Worth €600 — They Called It “Informative” Because “A Malicious App Has to Be Installed”

Let me tell you the story of how I found a clean, confirmed path traversal leading to arbitrary file write in a cloud storage app’s Android APK — a **Medium severity** finding worth **€600** as per the program’s own bounty table — and how the security team acknowledged the bug, confirmed the traversal was real, and then closed it as **Informative** because their exclusion policy says *“exploits that require a malicious third-party app installed on the device”* are out of scope.

A confirmed Medium-severity bug. A €600 payout on the table. And they left it there because they think sending an intent to a publicly exported Android component counts as “installing a malicious third-party app.”

### The Target — A Cloud Drive App Millions Trust With Their Files

The target was a **cloud storage and file sync app** — think Google Drive or Dropbox, but from a smaller provider. It’s the kind of app people install to back up photos, sync documents across devices, and share files with colleagues. Millions of users trust it with their personal and work data every day. It has a healthy bug bounty program on YesWeHack, and the APK is publicly available on the Play Store.

That’s what made this finding hit different — this isn’t some niche utility app nobody uses. It’s a **file storage app**. The thing that holds your documents, your photos, your backups. And it had an open door that nobody checked.

### The Hunt — Starting Where Nobody Looks

I wasn’t looking at anything glamorous. No deep-dive into authentication tokens. No chaining three OAuth misconfigs together. I was doing what every Android hacker should be doing first but rarely does — **reading the manifest**.

I pulled the APK, threw it into jadx, and started scanning exported components. If you're not familiar, an **exported component** in Android is basically a public endpoint. Any app on the device can talk to it. No permission needed. No signature check. The door is open — by design.

One activity caught my eye. Let’s call it what it is: the **Save External Files** screen — the one that handles the “Share to…” flow when you send files from another app into this cloud drive.

It was exported. It accepted ACTION\_SEND\_MULTIPLE. And it had **zero permission guards**.

I thought: *“What happens to the filename when someone shares a file into this thing?”*

That question changed everything.

Here’s what the code was doing:

1. Receive a content:// URI from the sharing app.
2. Query the sending app’s ContentProvider for the \_display\_name column (that's the filename).
3. Use that filename directly in new File(getSharedFolder(), fileName).
4. Write the file.

**No sanitization.** No stripping of ../. No path validation. No canonicalization check. Nothing.

The filename comes from an **external, untrusted source** — another app’s ContentProvider — and the target app just… trusts it. Blindly. Like handing a stranger your house keys because they said “I’m the delivery guy.”

Here’s the kicker: for **multi-file shares**, the per-file rename option in the UI is **disabled**. So the user never even sees the malicious filename before the file gets saved. It’s completely invisible.

### The Attack

Attacker's ContentProvider returns:

\_display\_name = "../../files/poc\_traversal.txt"

Target app resolves:

new File(getSharedFolder(), "../../files/poc\_traversal.txt")

File lands at:

/data/data/\<target.app>/files/poc\_traversal.txt

(instead of /data/data/\<target.app>/shared\_files/)

That’s it. A **zero-permission app** on the same device can make the cloud drive write attacker-controlled content to an attacker-chosen path within its private storage. No special permissions required. No user interaction beyond tapping “Save” on a screen that shows them nothing suspicious.

The fix? One line:

fileName = new File(fileName).getName();

### The Response — “The Traversal Is Real, But…”

I reported it. Clean write-up. Clear steps. Static analysis tracing the code path from the exported component all the way to the unsanitized File constructor.

Three days later, the security team responds:

“The traversal is real and cleanly demonstrated.”

Great. They see it. They confirm it.

Then comes the next sentence:

“However, the exploit requires a malicious third-party application installed on the victim’s device, which the program’s mobile provisions exclude.”

**Status: Informative.**

They did add a nice touch — *“We are closing this report as Informative instead of RTFS, so that you don’t lose submission points.”*

Oh, how generous. Thank you for not penalizing me for finding a real, confirmed, Medium-severity vulnerability in your app — one that sits at **€600** on your own bounty table. Truly, the benevolence is overwhelming.

*The actual triage response — “The traversal is real and cleanly demonstrated” followed by closing it as Informative.*Here’s the actual triage response. I’m not paraphrasing.

*“The traversal is real and cleanly demonstrated.”* — their words, not mine. Right before they stamp it **Informative**.

I pushed back. Professionally. I explained why invoking an exported component via a standard Android intent is not a “third-party dependency” — it’s how the component is *designed* to be reached. I drew the parallel to CSRF and clickjacking. I asked for test credentials to complete the on-device proof since their sign-up flow is region-locked.

Here’s exactly what I sent:

The response?

Nothing. Complete radio silence. No counter-argument. No test credentials. No acknowledgment. Just… silence. The kind of silence that tells you they know you have a point, but engaging with it means admitting the Informative stamp was wrong.

### The Problem With Their Thinking

Let me break down why this classification is, respectfully, **wrong** — and why this kind of thinking is dangerous for any security team.

### Exported Components Are Public Endpoints

When you export an Android component — especially an Activity that handles ACTION\_SEND intents — you are **deliberately making it accessible to every other app on the device**. That's not a side effect. That's the design. That's how the Android "Share to..." menu works.

Another app sending an intent to your exported Activity is not a *“third-party dependency.”* It is the **normal, expected, designed invocation path** for that component.

### The “Malicious App” Framing Is Misleading

The exclusion is designed for scenarios where the exploit *only works if* malware is already deeply embedded in the victim’s device — e.g., an app that needs SYSTEM permissions, or root access, or some other elevated privilege that a normal app would never have.

That’s **not** what’s happening here. The attacking app needs:

- ✅ Zero permissions
- ✅ No root
- ✅ No device admin
- ✅ No system-level privileges
- ✅ Just the ability to fire a standard Android intent — something literally every app on the device can do

A **calculator app** could exploit this. A **flashlight app** could exploit this. Any app the user downloads from the Play Store — apps that pass Google’s review process every single day — could silently chain this in the background.

### A Note on What I Couldn’t Do — And Why It Shouldn’t Matter

I’ll be transparent about something: I couldn’t record a full on-device proof-of-concept video because the app’s signup flow requires a phone number from a specific list of countries, and mine isn’t on it. I have the app installed on an emulator, the vulnerable code path traced down to the exact sink, and a working malicious ContentProvider ready to go. I was blocked at account creation, not at reproduction.

I asked the security team for temporary test credentials or an alternative way to complete the proof. No response to that part.

But here’s the thing — **the traversal was already confirmed**. The only disagreement is whether invoking an exported, zero-permission Android component from another app constitutes a “third-party dependency.”

The code doesn’t lie. The path traversal is there. The sanitization is missing. Whether or not I can record a video of the final file write doesn’t change the fact that new File(getSharedFolder(), attacker\_controlled\_filename) is called without any validation.

### The Takeaway — For Hunters and For Programs

### For Bug Bounty Programs:

**Please understand the Android security model before writing exclusion rules.** An exported component is a public API. Invoking it via an intent is not an exploit prerequisite — it’s how the component is supposed to work. Your exclusion for “malicious third-party apps” is meant for scenarios that require rooted devices, system apps, or elevated privileges — not for the basic, zero-permission, everyone-can-do-it case of sending an intent to a component you chose to export.

### For Bug Bounty Hunters:

1. **Read the manifest.** Exported components are undervalued targets. Everyone’s chasing API endpoints and OAuth flows. The manifest is sitting right there, telling you exactly which components accept external input.
2. **Trace the data flow.** When a component accepts external input (intent extras, URI data, content provider queries), follow that data all the way to the sink. If it touches a file path, a SQL query, a WebView URL, or a shell command without sanitization — you have a finding.
3. **Don’t be discouraged by bad triage.** Sometimes you’ll find a real bug, get it confirmed, and still get closed on a technicality. It happens. Document everything. Push back professionally. And if they still don’t budge — write a blog about it. Education is its own reward.

### Final Thoughts

The bug is real. The traversal is confirmed. The fix is one line of code. And the report sits in a platform database somewhere, stamped **Informative**, with a €600 Medium-severity payout gathering digital dust next to it.

I’m not bitter. I’m disappointed — because this is how real vulnerabilities stay unfixed. When security teams optimize for exclusion clauses instead of threat models, when policy language becomes a shield against valid findings instead of a filter for noise, the bugs don’t go away. They just wait for someone with worse intentions and fewer ethics to find them.

To the security team: I respect the work you do. Triage is hard. Programs get flooded with garbage reports. I get it. But this wasn’t garbage. You said so yourself.

The traversal is real. The door is open. And one line of code would close it.

Maybe consider writing that line before someone else walks through.

*If you found this write-up valuable, give it a clap, share it with your hunter friends, and follow me for more Android security research. I write about the bugs I find, the ones that got away, and everything in between.*

*Happy hunting!!*
