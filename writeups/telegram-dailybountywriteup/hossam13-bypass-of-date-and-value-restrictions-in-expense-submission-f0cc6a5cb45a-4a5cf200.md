# Bypass of Date and Value Restrictions in Expense Submission

- **Source URL:** https://medium.com/@hossam13/bypass-of-date-and-value-restrictions-in-expense-submission-f0cc6a5cb45a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905092708/https://medium.com/@hossam13/bypass-of-date-and-value-restrictions-in-expense-submission-f0cc6a5cb45a?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9795 (id 9795)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bypass of Date and Value Restrictions in Expense Submission

— — — — — — — — — — — — — — — — — — — — — — — — — — — —

### بسم الله الرحمن الرحيم

### ”ذلك فضل الله يؤتيه من يشاء والله ذو الفضل العظيم”

\*سورة الجمعة — الآية 4\*

— — — — — — — — — — — — — — — — — — — — — — — — — — —

### About Me

Hello, my name is [Hossam Hussein](https://web.archive.org/web/20250905092708/https://x.com/h_hussein11). I am a [Bug Bounty Hunter](https://web.archive.org/web/20250905092708/https://app.intigriti.com/researcher/profile/hossan_11) who loves learning about web security and finding vulnerabilities. 

I enjoy exploring websites and helping make the internet safer. 

Sorry if my English is not perfect — it’s not my first language.

### Target Information

The target is a private program, so I will call it \*\*free-palestine.com\*\*. 

It’s a digital platform for employees. Over 1 million users check payslips, request holidays, and handle work tasks online. 

Only registered client companies can access the platform.

### Summary

This vulnerability allows bypassing frontend checks when submitting expenses. 

Normally, the app blocks:

- Future dates

- Negative values

But by intercepting and modifying the request, these values can be submitted successfully, leading to data manipulation or financial abuse.

### Steps to Reproduce

I logged in as a normal user and explored the platform to understand how it works.

I found a page called \*\*Expenses\*\*, where users can create a new expense by filling:

-Expense Type 

- Valuta 

- Value 

- Date 

- Repeat (yes or no)

While testing, I noticed two client-side validations:

- Cannot enter \*\*0\*\* or \*\*negative values\*\* (shows: \`”The maximum number of decimal digits is ‘2’”\`)

- Cannot select a \*\*future date\*\* (UI blocks it)

I filled the form with valid data and clicked \*\*Save\*\*, then intercepted the request using a proxy tool and changed:

\`\`\`json

“value”: -100,

“dateFrom”: “2026–06–30”

**\*\**Bo00om!*\*\*** The server responded with: "success": true

This means the backend does not validate the date or value correctly, and I was able to bypass the frontend restrictions easily.

## Impact

A malicious user could:

- Submit fake or incorrect expenses

- Manipulate financial records

- Abuse internal systems

This may cause data errors or financial loss.

Note: I reported this responsibly without misuse.

## Additional Discovery

I looked for similar bugs in other areas and found one in **Development Activities**.

The **Supplementary Fee** field blocks negative values in the UI.

- I changed `"Cost": 100` to `"Cost": -100"` in the request.

- The server accepted it.

Severity was **Low**, since it only affects the user.

Still, it shows backend validation is missing.
