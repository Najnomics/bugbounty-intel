# YouTube IDOR

- **Source URL:** https://masimshahzad.medium.com/youtube-idor-private-videos-leaked-through-google-ads-02bba78d65cd
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15051 (id 15051)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### David Schütz found a Google Ads analytics feature that returned frames from any private YouTube video, worth $5,000

*AI-assisted: drafted with AI help from public sources, then reviewed and edited. This is an analytical case study of a public disclosure, not my own discovery.*

*Cover: AI-generated illustration.*

This YouTube IDOR did not live on YouTube. David Schütz found that Google Ads, which reads YouTube videos to build ad analytics, would return still frames from a private video to anyone who supplied its ID. Fetch enough frames and you have a silent copy of a video its owner never shared. Google paid $5,000.

***Disclaimer:*** *Educational and defensive use only. David Schütz reported this to the Google Vulnerability Reward Program on 11 December 2019 and published the write-up on 11 January 2021, after Google fixed it. Endpoint names and request formats are deliberately left out.*

### Vulnerability Overview

- **Type:** Insecure Direct Object Reference (missing authorization) in a cross-product video API
- **CWE (analytical mapping):** CWE-639 (Authorization Bypass Through User-Controlled Key), CWE-862 (Missing Authorization)
- **CVE / CVSS:** Not reported
- **Bounty:** $5,000, per the researcher

### How the YouTube IDOR Worked (high level)

Schütz started where most hunters start: swapping his test private video’s ID into every YouTube request he could find. YouTube itself held up. Each endpoint he tried checked privacy and refused.

So he changed products. Google Ads can play YouTube videos as ads, which means it needs internal access to YouTube media. He created an Ads account, ran a skippable ad with his own video, and explored the Ads console for anything video-related.

The analytics page for an ad video had a “Moments” tool that lets advertisers mark points in the timeline. Each mark asked a backend for a thumbnail of the video at that timestamp, identified by video ID and time.

That backend checked nothing about who owned the video. Swapping in the ID of a private video on his second test account returned a frame from it. Stepping the timestamp forward and stitching the frames together produced a low-resolution, silent version of the private video.

Real limits applied: an attacker needed the target video’s ID, there was no audio, and quality was low. Google still raised it from P4 to P1, switched Moments off on 8 January 2020 and paid on 17 January. Moments later returned with an access check.

### Business Impact

Private videos hold unreleased launches, internal training, personal footage and evidence. A leak path that bypasses YouTube’s privacy model breaks the core promise of the “Private” setting, and a resolution cap is no defence.

### Fixing the YouTube IDOR Pattern (my own analysis)

**1. Enforce visibility in the media service,** not in each product that calls it.

**2. Return the same “not found”** for missing and forbidden videos.

**3. Rate-limit bulk extraction** per caller and video, counting rejected attempts too.

// Pseudocode: the owning service authorizes every caller, every frame

function getFrame(principal, videoId, ms, store, limiter) {

const allowedNow = limiter.hit(principal.id + ":" + videoId); // counts even if denied below

const video = store.get(videoId);

if (!video || !canView(principal, video)) return { error: "NOT\_FOUND" };

if (!allowedNow) return { error: "RATE\_LIMITED" };

return { frame: renderFrame(video, ms) };

}

function canView(principal, video) {

if (video.visibility !== "private") return true;

return video.ownerId === principal.id || video.sharedWith.includes(principal.id);

}

### Key Takeaways

- Test the products that consume your target’s data, not just the target.
- Authorization belongs to the system that owns the resource.
- “Only a thumbnail” becomes the whole asset once it can be repeated.

### Credit & Sources

Research by **David Schütz**. Primary source: [Stealing Your Private YouTube Videos, One Frame at a Time](https://bugs.xdavidhu.me/google/2021/01/11/stealing-your-private-videos-one-frame-at-a-time/), 11 January 2021. Facts come from that source; analysis and code are original.

Next breakdown: the GitHub password reset that a dotless “ı” could hijack. Follow @masimshahzad for daily bug bounty breakdowns.
