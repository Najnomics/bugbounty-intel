# The Login Page Was Locked. The Server Actions Weren’t.

- **Source URL:** https://medium.com/@ramshath1999/the-login-page-was-locked-the-server-actions-werent-fc9094e3eae5
- **Fetched from:** https://medium.com/feed/@ramshath1999
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15059 (id 15059)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How a public form on a Next.js app let anyone read thousands of user records without logging in, and why fixing it one function at a time didn’t work.*

You open an admin page without logging in, and the app sends you to the login screen. Good. You call the API without a session, and it returns 401. Also good.

At this point it’s easy to tick the “authentication” box and move on. On one of my past assessments, that would have meant missing the most serious bug in the application.

This is the story of how one public page exposed a large number of backend functions to anyone on the internet, how the first fix missed most of them, and how a broken piece of JSON helped me find the rest.

*To protect the customer, identifying details have been removed. Function names, paths, IDs, roles, data and responses are made up or simplified, and numbers are kept vague on purpose. The screenshots are recreations with dummy data, not captures from the real test. All testing was authorised and done on a non-production environment.*

### 🧭 A 60-Second Primer: What Is a Server Action?

Server Actions let a Next.js developer write a function that runs on the server and call it from the browser as if it were a normal function:

"use server";

```
export async function getAccountDetails(id) {
  return db.user.findUnique({ where: { id } });
}
```
There’s no route to define and no API endpoint to write. It *feels* like an internal function.

It isn’t. Behind the scenes, the browser sends a POST request to a page, with the ID of the function in a header:

POST /some-page HTTP/1.1

Host: app.example.com

Next-Action: 40a1b2c3...

Content-Type: text/plain;charset=UTF-8

\[1234\]

The body is simply the list of arguments. So every server action the app exposes is an API endpoint. It just doesn’t look like one in the code.

### 🚪 Act I: The Open Door

I started with a normal, low-privileged account. The JavaScript bundles contained references to a long list of server actions, and helpfully, their original function names too:

`createServerReference("40a1b2c3...", callServer, void 0, findSourceMapURL, "getCustomersForManager")`
One of them took a manager ID and returned that manager’s customers. I sent my own ID and got my own customers. I sent someone else’s ID and got *their* customers.

A classic IDOR, and already a serious one. But then I asked the question that changed the whole finding:

**What happens if I remove the cookie?**

I sent the same request to a public page, with no session at all. The data came back.

The app did have a login check, but it was in the middleware, and it protected *page paths*. Private pages redirected to login. The public pages, naturally, did not. And because the public pages could also run these actions, I could just send my request there instead.

#### It got worse with an empty array

Next, I sent the request with no arguments:

POST /public-form HTTP/1.1

Host: app.example.com

Next-Action: 40a1b2c3...

Content-Type: text/plain;charset=UTF-8

\[\]

I expected an error. I got the customer list for *every* manager.

The behaviour pointed to a well-known ORM trap. With no argument, the ID is undefined, and in some ORMs (Prisma is a common example) an undefined filter value means "no filter" by default:

// What the developer meant

where: { managerId: 42 }

// What the database layer received

where: { managerId: undefined } // same as no filter at all

No login, no ID, no guessing. One request with two characters in the body returned the whole list.

**The Fix (Round 1):** We reported it, and the team added login checks to the actions in our original report. Those actions now redirected anonymous callers to the login page.

But were those the only ones?

### 🔍 Act II: The Empty Response That Fooled Me

The app had hundreds of server actions. When I called them without a session, many replied like this:

HTTP/1.1 200 OK

Content-Type: application/json

`{}`
At first I read that as “blocked”. It was an easy assumption to make, and it was wrong.

{} didn't mean *you are not allowed*. It meant *this action isn't available on this page*. An action only runs on a page whose server bundle includes it. I was knocking on the wrong door and writing down "locked".

So I needed to know which page exposed which action. Calling hundreds of functions blindly was not an option, because some of them delete or update records. I needed a way to ask “are you there?” without running anything.

#### The trick: send broken JSON

The answer was a body that can never be parsed:

POST /public-form HTTP/1.1

Host: app.example.com

Next-Action: 40a1b2c3...

Content-Type: text/plain;charset=UTF-8

\[1

That’s an array that never closes. The server has to find the action *before* it reads the arguments, so parsing fails before the function runs. On this app, the response told me everything:

- **500 with an error digest:** the action is available on this page. The server found it, then failed on the arguments.
- **200 with {}:** the action exists, but not on this page.
- **409 with x-nextjs-action-not-found:** there is no such action in this build.

These are the responses I saw on this target. Other Next.js versions may behave differently, so calibrate with an action you already know before you trust the results.

Now I could map every action to its pages without executing a single one. The result was hard to believe: one public form, open to any visitor, exposed most of the application’s server actions. Including the admin ones.

### 💥 Act III: Walking Through Every Door

With the map ready, I called the actions that were reachable from public pages with no session, using dummy IDs that didn’t belong to anyone. Then I looked at who answered.

A large share of them ran without a login.

One of them was getAccountDetails:

POST /public-form HTTP/1.1

Host: app.example.com

Next-Action: 40d4e5f6...

Content-Type: text/plain;charset=UTF-8

\[1234\]

HTTP/1.1 200 OK

Content-Type: text/x-component

```
1:{"id":1234,"email":"test.user@example.com","role":"CUSTOMER",
"name":"Test User","profile":{"phone":"..."}, ...}
```
A full user record for any ID. And the IDs were sequential.

To measure the impact, I walked the ID range and stored **only the counts**, never the records. Every type of account was readable, from ordinary users to administrators. Other actions returned more sensitive personal data.

#### Not just reading

Several actions that *change* data were open too. Using only the test accounts we were given, I confirmed that an anonymous request could edit another user’s profile and change how records were assigned. I checked each change from a logged-in session, then put it back.

An anonymous visitor could read sensitive records *and* change data. The finding was rated Critical.

### 🧠 Why the First Fix Didn’t Hold

The first fix wasn’t careless. The actions in our original report were properly locked. The problem was the pattern: security was something each developer had to *remember* to add, function by function, across hundreds of functions.

Miss one, and there is no second layer to catch it.

The lasting fix is to make the safe path the default. Put the check in one shared wrapper and build every action with it:

```
export const getAccountDetails = protectedAction({
  input: z.object({ id: z.number().int().positive() }),
  roles: ["ADMIN"],
  handler: async ({ input, session }) => {
    // session is verified and input is validated before we get here
  },
});
```
*(protectedAction is an example of a helper you would write yourself, not something built into Next.js.)*

Then add a CI check that fails the build when an action is exported without the wrapper. Now forgetting is a build error, not a data breach.

### 🔐 Takeaways for Developers

1. **Treat every server action as a public API endpoint.** The Next.js documentation says the same: actions are reachable by direct POST request, so check authentication and authorisation inside each one.
2. **Don’t rely on middleware or page checks to protect actions.** A guard on /admin does nothing for an admin action that also runs on a public page.
3. **Validate every argument.** A missing ID should be an error, never “return everything”.
4. **Logged in is not the same as allowed.** Check that this user may access *this* record.
5. **Return only what the screen needs.** A full database record should never reach the browser by default.

### 🎯 Takeaways for Pentesters

1. **Look for createServerReference in the JavaScript bundles.** It gives you the action IDs, and sometimes the function names.
2. **Remove the cookie on every action**, and send the request to a public page.
3. **Try \[\].** Missing arguments can remove a database filter entirely.
4. **Don’t read a strange response as “secure”.** Find out what it means first. {} nearly cost me this finding.
5. **Map before you call.** Broken JSON lets you find actions without running them, which matters when one of them is called deleteUser.
6. **Count, don’t collect.** You can prove the impact without storing anyone’s personal data.

### Final Thoughts

Nothing here needed a clever payload. No memory corruption, no filter bypass, no long chain. Just a POST request, sent to the wrong page, without a cookie.

Modern frameworks are very good at making the network disappear. That’s great for developers, until everyone forgets that the network is still there, and that anyone can send a request to it.

So the next time you see "use server" at the top of a file, read it as "use public API", and check who's allowed to call it.

*Have you come across exposed server actions in your own testing? Let me know in the comments. Thanks for reading!*

[The Login Page Was Locked. The Server Actions Weren’t.](https://systemweakness.com/the-login-page-was-locked-the-server-actions-werent-fc9094e3eae5) was originally published in [System Weakness](https://systemweakness.com) on Medium, where people are continuing the conversation by highlighting and responding to this story.
