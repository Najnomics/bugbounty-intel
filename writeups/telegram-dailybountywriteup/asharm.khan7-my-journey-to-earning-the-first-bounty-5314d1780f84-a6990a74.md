# “My Journey to Earning the First Bounty”

- **Source URL:** https://medium.com/@asharm.khan7/my-journey-to-earning-the-first-bounty-5314d1780f84?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250824041403/https://medium.com/@asharm.khan7/my-journey-to-earning-the-first-bounty-5314d1780f84
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6958 (id 6958)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# “My Journey to Earning the First Bounty”

Hello, my name is Ashar Mahmood, and I’m a passionate 22-year-old cybersecurity enthusiast. I’m thrilled to share the story of my first bounty experience with you. For anyone in this field, earning that first bounty is a dream come true — a truly special milestone. Through this write-up, I aim to document my experience and share it with fellow cybersecurity beginners. So, without further ado, let’s dive in!

In the bug bounty field, persistence is key. It’s essential to cultivate a never-give-up attitude because the moment you feel like quitting is often the moment you’re closest to achieving your goal. After facing 26 N/As, 21 duplicates, and 27 informative reports, I finally received my first bounty of 50 euros — though at that moment, it felt like 50 million! The sense of accomplishment that comes with your first earning is unparalleled, truly the best feeling in the world.

# **Description: Rate limit issue ( Post auth bypass)**

This issue was particularly important to me because it marked my first auth bypass report. I was extremely excited to see the results. The vulnerability I discovered allowed an email change without any second-factor authentication. Changing the email triggered an activation request to the new account, and I noticed that there was no rate limit on this process. Fortunately, rate limiting was within the scope of the program. Interestingly, all other features, such as account creation, activation, and password reset, had CAPTCHA implementations in place.

**Here’s a detailed explanation:**

I received an invite to a new program and eagerly started hunting for vulnerabilities. Initially, I noticed that rate limiting was implemented everywhere. For beginners, rate limit issues are usually a quick win, so I was a bit disappointed. As I explored further, I saw that a second factor was required for changing the email, and when I tried to bypass it without the password — no luck there either.

But then, something caught my attention. I intercepted a POST request meant for changing the first name and decided to experiment. I changed the parameter “name” to “email” and sent the request. To my surprise, my email was changed instantly — without needing a password!

I was super excited and immediately started preparing the report. I ended up submitting the issue as “#AUTHORIZATION BYPASS LEADS TO EMAIL CHANGE!” — I know, it’s a pretty basic title, but I was just a beginner back then.

**Smart Move: An Unexpected Idea**

Out of the blue, I decided to test the request by sending it to the intruder and checking for rate limits. To my surprise, there was no rate limiting implemented because of it being a change name request. Seeing this, I thought it was worth reporting alongside my main finding. I was confident about the authorization bypass bug and went ahead with the submission, though I didn’t give the rate limit issue much emphasis at the time.

**Results:**

It was a Friday when I reported the issue, and I couldn’t sleep for almost two days due to the weekend. I eagerly awaited Monday, and around 2PM IST, I received a notification: Report Status (Closed/Duplicate).

I was devastated and cried at that moment. I felt like giving up on bug bounty altogether, and in my frustration, I didn’t even open the platform. I simply turned off my laptop and phone.

After a period of disappointment and sadness, I reopened my phone with a heavy heart.

Then, as if by a miracle, something amazing happened. On the same day, my rate limit issue was accepted! It was my first accepted report. All I remember is the thrilling notification: “**You have been awarded a bounty**.”

In that moment, I felt like the luckiest person in the world, overwhelmed with happiness and excitement. It was a euphoric moment to a rollercoaster of emotions, and it reaffirmed my belief in the journey of bug bounty hunting.

Since that day, I’ve reached many milestones in the cybersecurity field. The “never give up” attitude has been crucial to my success and can be a powerful tool in your journey as well. Thank you so much for taking the time to read this write-up. I’d like to share a few key lessons I’ve learned along the way:

1. **Never Expect:** Always stay grounded until you receive confirmation of acceptance.
2. **Duplicates Are Achievements:** Even getting a duplicate report is a sign of progress and learning.
3. **Persistence Pays Off:** Keep pushing forward until you achieve your goal.
4. **Think Beyond the Norm:** Challenge yourself to think beyond what others might consider.
5. **Keep Moving Forward:** Don’t wait idly for a reply — continue hacking, exploring, and discovering new things.

Your journey in cybersecurity is unique, and embracing these principles can help you navigate the ups and downs with resilience and innovation.

Follow for more :

LinkedIn 🔗 [https://www.linkedin.com/in/asharmahmood](https://www.linkedin.com/in/asharmahmood?utm_source=share&utm_campaign=share_via&utm_content=profile&utm_medium=android_app)
Twitter✖️[https://twitter.com/Hx\_0p](https://twitter.com/Hx_0p)
