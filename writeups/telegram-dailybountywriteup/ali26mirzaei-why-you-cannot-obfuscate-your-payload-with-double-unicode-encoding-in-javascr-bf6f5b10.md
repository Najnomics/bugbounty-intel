# Why you cannot obfuscate your payload with double-unicode encoding in JavaScript

- **Source URL:** https://medium.com/@ali26mirzaei/why-you-cannot-obfuscate-your-payload-with-double-unicode-encoding-in-javascript-05ccb29d4b49?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251014143920/https://medium.com/@ali26mirzaei/why-you-cannot-obfuscate-your-payload-with-double-unicode-encoding-in-javascript-05ccb29d4b49
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11254 (id 11254)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Why you cannot o**bfuscate your payload with **double-**unicode encoding **in JavaScript**

Skipping the summary because it is clear from the title!

Let’s build a simple Express server to demonstrate what happens when we try to send “double-Unicode-encoded” data.

```
import { randomUUID } from "crypto";
import express, { json } from "express";
const app = express();
app.use(json());
const db = new Map();
app.post("/set-item", (req, res) => {
  try {
 const value = req.body.value
    if (value) {
      const key = randomUUID();
      db.set(key, value);
      res.json({ key: key });
      return;
    }
    res.json(Object.fromEntries(db));
  } catch (error) {
    res.json({ error: "error" });
  }
});
app.post("/get-item", (req, res) => {
  try {
    const key = req.body.key;
    const value = db.get(key);
    res.json({ value: value });
  } catch (e) {
    console.log(e);
    res.json({ error: "error" });
  }
});
app.get("/db", (req, res) => {
  res.json(Object.fromEntries(db));
  // {uuid: value, uuid: value}
});
const PORT = 3000;
app.listen(PORT, () => {
  console.log(`Express app listening on port ${PORT}`);
});
```
If we send \`7\*7\` as double encoded

```
{
    "name": "\u005c\u0075\u0030\u0030\u0033\u0037\u005c\u0075\u0030\u0030\u0032\u0061\u005c\u0075\u0030\u0030\u0033\u0037"
}
```
Response would be this:

```
{
    "key":"\7\*\7"
}
```
Which is not helpful, even if we put it in \`eval(“\7\\\*\7”)\`, the only time that it could work is with proper decoding like this:

```
const value = "\u005c\u0075\u0030\u0030\u0033\u0037\u005c\u0075\u0030\u0030\u0032\u0061\u005c\u0075\u0030\u0030\u0033\u0037"
// \u0037\u002a\u0037
const newValue = JSON.parse('"' + value + '"');
// 49
```
## Conclusion

Unicode escaping is a feature of **JSON parsing**, not a trick to delay it.

Once your payload is parsed by `JSON.parse()` or Express’s JSON middleware, all escape sequences are normalised.

So no matter how many layers of `\\uXXXX` encoding you add, JavaScript will eventually interpret it as plain text — not hidden executable code.

*TL;DR:*

“Double-Unicode encoding” can make your JSON look confusing, but it doesn’t actually obfuscate anything.

JavaScript will happily decode it right back to its true value before you ever touch it.
