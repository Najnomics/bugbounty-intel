# burp-release-2026-12-2

- **Source URL:** https://portswigger.net/burp/releases/professional-community-2026-12-2
- **Fetched:** 2026-12-12
- **Researcher:** garethheyes
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

This release adds Locator for searching your project, response diffs in Repeater, a reworked Comparer, a redesigned Decoder, vertical tool tabs and Quick search. It also adds new ways to authenticate and sign requests in scans and session handling rules, and fixes several bugs.

2026.12.1 brings DOM Invader 3, a rewrite with new scans for client-side gadgets and URL parameters. It also shows where a request's parameters are reflected in Repeater's response, adds paste from clipboard history, and upgrades Burp's browser to Chromium 159.

2026.12.2 fixes a bug that stopped Burp Suite Community Edition 2026.12.1 from starting.

## Search your project with Locator

In Burp Suite Professional, the new **Locator** tab brings Burp's project searches together: text, comments, scripts, references and parameters. Regular searches have the option to **Open in Locator**. Click **Watch** to keep a search running, and Burp flashes the **Locator** tab when new items match.

## Diff responses in Repeater

In Repeater, click the diff button in the response toolbar to compare the response with the first or previous response in the tab. In Burp Suite Professional, you can also compare it with all other responses in the tab, with content that varies between them, such as dates and tokens, greyed out.

## A reworked Comparer

- Items can now be compared in both inline and side-by-side views, as words or byte-level differences (without having to choose one or the other).
- The Comparer items table is now filterable and searchable.
- When both items are requests or both are responses, a new **Semantic** tab lists the fields whose values differ, such as the method, path, status, headers, cookies and parameters.
- In Burp Suite Professional, when both items are requests, **Compare masked responses** sends them several times and compares their responses, greying out content that varies.
- Comparing large messages is much faster.

## A redesigned Decoder

Decoder has been rebuilt as a recipe workbench. Each tab has Before and After editors, and a sidebar with **Recipe**, **Library**, **Keys** and **Analysis** panels. Chain steps into recipes to handle layered encodings and decode JWTs, and save recipes to the configuration library to reuse them. In Burp Suite Professional, recipes can also encrypt, decrypt and sign values, and sign and modify JWTs, with keys you generate or import.

**Smart decode** now recognises up to eight layers of encoding, explains each one and builds the recipe for you.

## Vertical tool tabs

Burp's tools can now sit in a collapsible sidebar. Go to **Settings > User interface > Display > Tool tabs** to choose **Text tabs**, **Text and icon tabs**, **Icon tabs** or **Vertical tabs**. New installations start with vertical tabs. If you already use Burp, you may see vertical tabs after updating, and you can change back at any time.

With **Icon tabs** or **Text and icon tabs**, the selected tool tab is now highlighted the same way as in the vertical sidebar. With **Icon tabs**, you can also select **Centre the tabs**.

## Quick search

Press Ctrl+K (Cmd+K on macOS), or click the search box in the title bar, to find items in Repeater, Intruder, Collaborator and Organizer by title, URL, notes or request headers. You can also paste Base64, hex or a JWT to decode it, or a Unix timestamp to see it as a date. The command palette moves to Ctrl+Shift+K.

## Authentication and request signing

You can now add an **Apply authentication** action to a session handling rule, to send Basic, bearer token, API key, OAuth2, JWT and other credentials in any tool the rule covers, without macros. Go to **Settings > Sessions**, open the rule editor and choose **Add > Apply authentication**.

A new **Sign request** action signs requests with AWS Signature Version 4, OAuth 1.0a, Hawk or Akamai EdgeGrid. Scans can use the same methods, including the OAuth2 password grant with automatic token refresh. You can also save most session handling actions to the configuration library and reuse them.

## DOM Invader 3

DOM Invader in Burp's browser has been rewritten. Version 3.5.0 does everything the previous version did, and adds:

- Scans for DOM clobbering gadgets, HTML attribute (script) gadgets and URL parameters. A new **Gadgets** section in the DOM tab lists each gadget with the sinks it reaches, and the markup or exploit to use it.
- **Possible flows**: URL parameters that reach a sink on a normal page load, without injecting the canary, which you can then test.
- Your own prototype pollution techniques, alongside the built-in ones.
- A **Data** tab that records the JSON and XML the page reads, and can scan their properties.
- A **Memory** tab that finds URLs held in the page's JavaScript memory, such as API endpoints and routes, and shows where the canary ended up.
- A **Defences** verdict on each sink, showing what the page's Content Security Policy and Trusted Types do to it, and a list of what the browser blocked.
- Web messages on BroadcastChannels, MessagePorts and workers, and newer sinks such as `setHTMLUnsafe`.
- Debugger features: confirm that an exploit runs, map a finding's stack trace to the original sources, and break where a sink is called.

Settings from the previous version, such as custom sinks, aren't carried over, so you'll need to set them up again.

For more on what's new, see [DOM Invader 3](https://portswigger.net/research/dom-invader-v3) on PortSwigger Research.

## Show reflections in Repeater

In Repeater, click the reflections button in the response toolbar to highlight everywhere the request's parameter values, and any text you select in the request, appear in the response. Reflections are matched even when encoded. Hover over the button to see how often each value is reflected, and which values aren't reflected.

## Paste from clipboard history

Press Ctrl+Shift+V (Cmd+Shift+V on macOS) in any editable text to choose from the things you've recently copied, most recently copied or pasted first. Type to filter the list, then press Enter to paste. Burp keeps the history in memory for the current project.

## Other improvements

- Pages the crawler finds now appear in the site map URL view, with a **Page** tab showing the page's network requests and navigation, and its rendered DOM and screenshot where available.
- **Extensions > Installed** now has a switchable panel view and details of installed BApps. Loading extensions into Burp now has a drag and drop interface, and supports manual installation of BApp files.

## Bug fixes

We've fixed the following bugs:

- Burp Suite Community Edition 2026.12.1 failed to start.
- False positives in the backup file scan checks, including redirects to the original page.
- False positives for SQL injection and missing Strict-Transport-Security headers.
- DOM Invader could not be turned on in Burp's browser.
- Actions that need a target host, such as send-to and scan actions, were offered for messages with no target.
- Pressing Return in the launch wizard did not activate Next or Start Burp.
- A note added to a Proxy history item was not sent to Organizer if you pressed Ctrl+O straight after typing it.
- The platform authentication prompt saved a different authentication type from the one you selected.
- Scanner's reflection checks could treat some numeric HTML entities as unencoded characters.

## Browser upgrade

Burp's browser is upgraded to Chromium 159.0.8154.58 on Linux and 159.0.8154.59 on Windows and macOS.
