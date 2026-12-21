# Breaking the Rules

- **Source URL:** https://medium.com/@cyberpro151/breaking-the-rules-deleting-confirmed-organizations-through-a-backend-flaw-525dc867841c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821181034/https://medium.com/@cyberpro151/breaking-the-rules-deleting-confirmed-organizations-through-a-backend-flaw-525dc867841c
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9640 (id 9640)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Breaking the Rules: Deleting Confirmed Organizations Through a Backend Flaw

Hey everyone! Myself cyberpro151 and I’m back with another writeup about a unique flaw that I found in a recent pentest. The reason of sharing it via this blog is to share the methodology if you come across any similar functionality like the one discussed in this blog. So let’s get started.

This application that I was testing for our client had features like Super Admin, Admin, Customer Support and Lab Staff.

Now the main application had this capability to create different organizations. You can consider this application as the admin panel for creating organizations and managing them but it had one important feature. It was that once you create an organization, it remains in draft and the organization in draft can be deleted but if we confirm the organization in draft, it cannot be deleted. What caught my attention was that what if this restriction is on front-end only and not on backend? While testing it, my guess was correct and I had the ability to delete confirmed organization because of lack of server-side validation. Let’s dive into how I was able to do it.

First of all, I logged in to this application and visited [https://target.com/app/organization](https://target.com/app/organization) that had different organizations along with the one that I created for testing as shown in screenshot below:

Now upon clicking the 3 dots at the end of the first row, I was able to see that we have the option to delete organizations as shown in screenshot below:

Now contrary to the organizations in draft, upon seeing confirmed organizations I was able to see that I can’t delete them as the screenshot below shows that the icon to enlist all options is disabled:

Now in order to test it, I clicked on options icon in front of the draft organization, clicked on “Delete organization” button as highlighted in screenshot below and captured the request using BurpSuite:

The request looked like following:

Now I sent this request to repeater by pressing Ctrl+R and pressed on “Drop” button as shown in screenshot below to drop the request:

Next, I kept interception as off in BurpSuite and in my browser, I confirmed the organization by clicking on “Confirm Organization” button as shown in screenshot below:

Once the organization was confirmed, I was restricted on frontend to press on the icon to enlist all option as shown in screenshot below:

Now, I simply sent the DELETE request that I forwarded to Repeater and Bingo! It gave a 200 OK response as shown in screenshot below:

Upon revisiting [https://target.com/app/organization](https://target.com/app/organization) and searching “test org”, I got no data confirming that the confirmed organization was successfully deleted.

This way, I was able to bypass front-end restrictions and find this unique flaw in this application.

This was all for today! If you have any questions regarding this technique, feel free to reach me out via [Linkedin](https://www.linkedin.com/in/cyberpro151/) and [X](https://x.com/cyberpro151) .
