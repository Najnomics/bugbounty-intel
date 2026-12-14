# I Was Getting 401 Everywhere… Until One Login Field Gave Me Full Access

- **Source URL:** https://medium.com/@21bec131/i-was-getting-401-everywhere-until-one-login-field-gave-me-full-access-5c67fc7b7580?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260519163211/https://medium.com/@21bec131/i-was-getting-401-everywhere-until-one-login-field-gave-me-full-access-5c67fc7b7580
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13389 (id 13389)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I Was Getting 401 Everywhere… Until One Login Field Gave Me Full Access

Most bug bounty sessions end the same way.

You open a target.

Click around.

Try a few inputs.

Nothing works.

This one was heading in that exact direction.

Every endpoint I touched was locked down properly. APIs needed tokens, panels had rate limits, even error messages were clean. No obvious misconfigurations.

I was already thinking of switching targets.

Then I tried logging in.

## The Login That Felt Too Quiet

Standard login form:

- Password

Nothing unusual.

I entered random credentials.

Response:

*Invalid username or password*


Tried again with different values.

Same response.

What stood out wasn’t the message — 

it was how *consistent* everything felt.

No delay. No variation. No hints.

That usually means either:

- very well secured
or
- very poorly handled

There’s rarely an in-between.

## The First Small Nudge

Instead of going big, I tried something simple.

`'`
Just a single quote in the email field.

Response changed.

Not visually — but in behavior.

The request took slightly longer.

That’s enough to stop and look closer.

## Confirming the Suspicion

Next input:

`' OR '1'='1`
Response:

*Invalid username or password*


Still no login.

But again — response timing shifted.

At this point, it’s not about bypassing login instantly.

It’s about confirming whether the input is reaching the database unsanitized.

## Switching Approach (Because Basic Payloads Failed)

Most modern apps don’t fall for basic auth bypass anymore.

So instead of forcing login bypass, I shifted focus to **error-based behavior**.

Tried this:

`' ORDER BY 1--`
Then:

`' ORDER BY 5--`
One of them broke.

That’s the moment you know:

*your input is inside an SQL query*


## Now It Gets Interesting

Once confirmed, I moved to UNION-based testing.

`' UNION SELECT NULL,NULL--`
Error.

Adjusted column count.

`' UNION SELECT NULL,NULL,NULL--`
This time — no error.

That means:

- correct number of columns found
- query structure predictable

## Extracting Data (Slow but Clean)

Now the goal wasn’t login bypass anymore.

It was data extraction.

I tested reflection:

`' UNION SELECT NULL,version(),NULL--`
And there it was.

Database version showed up in the response.

That’s when the situation shifts from “possible issue” to **confirmed SQL injection**.

## Going Deeper

Next step:

`' UNION SELECT NULL,database(),NULL--`
Then:

`' UNION SELECT NULL,table_name,NULL FROM information_schema.tables--`
From there, it was just enumeration.

- tables
- columns
- user data

Eventually, I landed on a table that mattered.

Users.

## The Part That Actually Matters

Dumping random data is useless.

Impact is everything.

I demonstrated access to:

- user emails
- hashed passwords
- internal identifiers

That’s enough to classify it as high severity.

Possibly critical, depending on scope.

## Why This Still Happens

This wasn’t some legacy app from 2005.

It was modern. Clean UI. Proper API structure.

But underneath, one mistake:

- raw user input directly used in SQL query

Probably something like:

`SELECT * FROM users WHERE email = '$email' AND password = '$password';`
No parameterization.

No prepared statements.

That’s all it takes.

## What Made This One Different

It didn’t fall for basic payloads.

If I had stopped at:

`' OR 1=1--`
I would’ve missed it.

The bug wasn’t obvious.

It needed:

- patience
- small observations
- shifting approach

## The Report

Kept it simple:

- payloads that work
- step-by-step reproduction
- extracted data proof
- clear impact

No unnecessary theory.

That’s important.

Because companies don’t reward “effort”.

They reward **clarity and impact**.

## Final Thought

SQL injection isn’t dead.

It just doesn’t show up the way it used to.

No flashy errors.

No instant admin access.

Just small signals.

A delay.

A broken query.

A response that feels slightly off.

That’s usually where it starts.

And if you pay attention long enough,

that’s where it ends too.

𝒯𝒶𝓃𝓋𝒾 ♡
