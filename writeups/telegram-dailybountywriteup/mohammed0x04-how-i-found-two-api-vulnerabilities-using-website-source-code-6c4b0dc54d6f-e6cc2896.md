# How I found two api vulnerabilities by analyzing JS source code

- **Source URL:** https://medium.com/@mohammed0x04/how-i-found-two-api-vulnerabilities-using-website-source-code-6c4b0dc54d6f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142655/https://medium.com/@mohammed0x04/how-i-found-two-api-vulnerabilities-using-website-source-code-6c4b0dc54d6f
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3436 (id 3436)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How I found two api vulnerabilities by analyzing JS source code**

Hello everybody, my name is Mohammed Waleed, I’m a beginner bug hunter and web developer and today I will share with you how I found two api bugs on a private bug bounty program by analyzing website source code and how you can also use source code and JS files to find vulnerabilities, let’s get started!

since the target is a private program on hackerone and I can’t disclose any information about it, I will call it target.com.

the scope of the target wasn’t very big and consisted of only one wildcard domain(\*.target.com), after doing some recon I decided to start hunting on the main application, I found that the website is using react framework.

I wanted to see if the source code was available so I opened the sources tab in chrome DevTools and I found a folder called web-app that contained the frontend source code of the website!

I immediately downloaded it to start reviewing the code and find some vulnerabilities.

I downloaded the code using a chrome extension called resources saver, you’ll find it here:

I started to manually review the code and because I love api hacking I started looking for api endpoints inside the JS files and I found a folder called api that contained files with a lot of api endpoints for both their web and mobile application.

as I always do with api’s, I saved all api endpoints I found in an excel sheet and started analyzing/testing them one by one, understanding their purpose and what they do in the application.

after a lot of testing I found two access control vulnerabilities using two endpoints.

### 1) Adding and deleting buttons on any video on target.com:

there was a feature in target.com to upload a video, and when I was testing the api endpoints from the source code I found this endpoint

/v1/videos/\<video\_id>/cta


in the source code the function looked like this:

```
export function updateCTA(videoId: string, ctaURL: string, ctaText: string) {
    return getResults(
        appendQuery(`${TARGET_API_URL}videos/${video_id}/cta`, {
            api_key: WEB_API_KEY,
            link: ctaURL,
            text: ctaText,
        }),
        {
            method: ctaText ? 'put' : 'delete',
        }
    )
}
```
it was weird to me that it didn’t require any authorization headers/parameters other than the web api key, because the web api key is the same for all users, I knew that after I made multiple accounts and found that the api key is the same in all accounts.

I didn’t know what this endpoint was doing exactly so I crafted a PUT request in burp repeater to test it.

inside ${video\_id} I added a video id that belongs to a video I uploaded.

I sent the request and it was accepted!

I still don’t know what this request is doing so I opened the video and I found a button under it that redirects you to a website if you click it.

I was also able to delete it by making a DELETE request.

this means I can add/delete a link to any video on the website without any user interaction!

and it was accepted and triaged:

the strange thing is that I didn’t find anything that allows you to add links when uploading a video, so this feautre is probably not available in the application anymore, or maybe available for specific account types or something.

### 2) view stickers associated with a private video:

there was a feature to upload a special kind of videos that allows you to add stickers to the video

I found this api endpoint:

v1/videos/\<id>/associations


I found that it allows you to view stickers associated with a video

I uploaded a private video with stickers, then I tried to view associated stickers using another account.

the request was accepted and I was able to see all stickers associated with the private video!

unfortunately, the report was closed as informative since the impact is very low.

reviewing source code and finding vulnerabilities in it will give you an advantage because only a few bug hunters do it, and it will get you a lot less duplicates.

here are three writeups that helped me a lot on how to get started in source code review and analyzing JS files:

Happy Hunting!
