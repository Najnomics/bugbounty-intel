# Simple JavaScript Bookmarklet That Converts GET to POST

- **Source URL:** https://medium.com/@cyber_comics/simple-javascript-bookmarklet-that-converts-get-to-post-92729f5935fa?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250828153221/https://medium.com/@cyber_comics/simple-javascript-bookmarklet-that-converts-get-to-post-92729f5935fa
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10873 (id 10873)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Simple JavaScript Bookmarklet That Converts GET to POST

## **Hey hackers,**

I’m Abxar, and I spend most of my time poking at web apps, writing scripts, and trying to outsmart filters. Found something cool while scrolling through infosec tweets, and I think it deserves a spot in your toolkit.

It’s a JavaScript bookmarklet that converts GET requests into POST, and it’s surprisingly useful if you’re testing endpoints or trying to bypass WAF filters.

Here’s the idea: Some WAFs are configured to block suspicious GET requests more aggressively than POST. So if your payload keeps getting filtered, switching the method might help you sneak past.

This bookmarklet grabs the query parameters from the current URL, builds a POST form, and submits it to the same endpoint. No tools required — just save it as a bookmark and click.

## The Code

Here’s the JavaScript snippet:

```
javascript:(function(){
  let l = location;
  let p = new URLSearchParams(l.search);
  let i = '';
  p.forEach((v, n) => {
    i += '<input name="' + n + '" value="' + v + '"><br><br>';
  });
  document.write(('data:text/html,<form action="' + l.origin + l.pathname + '" method="post">' + i + '<input type="submit"></form>').replace(/</g, '<'));
})();
```
## How to Turn This Into a Bookmarklet in Chrome

If you’ve never created a bookmarklet before, here’s how to do it:

### Step 1: Show Your Bookmarks Bar

- Press `Ctrl + Shift + B` (Windows) or `Cmd + Shift + B` (Mac)
- Or Right Click on Bookmark tab.
- This will toggle the bookmarks bar so you can see it

### Step 2: Create a New Bookmark

- Select **“Add page…”** or **“Add bookmark”**

### Step 3: Name It

- Give it a name like `GET2POST`
- This is just for your reference

### Step 4: Paste the Code

- In the **URL field**, paste the entire JavaScript code above
- Make sure it starts with `javascript:`—that’s what makes it executable.

### Step 5: Save

- Click **Save**
- You’ll now see the bookmarklet in your bookmarks bar

## How to Use It

1. Visit any page that has query parameters in the URL (e.g., [https://example.com?foo=bar&x=1](https://example.com/?foo=bar&x=1%29)
[)](https://example.com/?foo=bar&x=1%29)

1. Click newly bookmarklet GET2POST.
2. It will generate a POST form with the same parameters.

3\. Copy the contents, Click `Go to`

4\. Click ‘Submit button’ and check if the payload blocked via GET but allowed via POST.

## Why This Matters

This trick helped me understand how method-based filtering works and gave me a fast way to test endpoint behavior without leaving the browser. Sharing it here because it’s one of those small things that can make a big difference during testing.

If you’ve got similar tricks or tweaks to this one, I’d love to hear them.

## Stay Connected

Thanks for reading! If you found this post helpful or want to chat about security, tools, or weird browser tricks, feel free to connect with me:

**LinkedIn**: [ABSAR](https://in.linkedin.com/in/mashik-absar-dheen)

**GitHub**: [AB-X-AR](https://github.com/AB-X-AR)

I share research, tools, and occasional rants about web security, bug bounty hunting, and ethical hacking. Always happy to collaborate or learn from others in the community.

#bugbounty #javascript #websecurity #wafbypass #pentesting #bookmarklet
