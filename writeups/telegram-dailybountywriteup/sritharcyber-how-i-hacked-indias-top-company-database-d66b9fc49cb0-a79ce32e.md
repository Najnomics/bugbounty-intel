# How I hacked India’s top company database.

- **Source URL:** https://medium.com/@sritharcyber/how-i-hacked-indias-top-company-database-d66b9fc49cb0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240709144157/https://medium.com/@sritharcyber/how-i-hacked-indias-top-company-database-d66b9fc49cb0
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4867 (id 4867)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I hacked India’s top company database…

*Hello Pentesters*

This is my first write-up about a critical bug I recently encountered in the live Web application.

Connect with [https://in.linkedin.com/in/sritharparthasarathi](https://in.linkedin.com/in/sritharparthasarathi)

**How I found SQL Injection (Sqli) in one of the API calls,**

Let’s Go…

It’s an e-commerce website that runs on an API.

I noticed that an API request was made for ordering a specific product. The form looks below picture.

The API Endpoint looks image below.

So I just started my testing process.

We all know that when we place an order, our data is stored in the database for future reference.

I tested SQLi payloads on each parameter. Eventually, I noticed an interesting response on one parameter when I tried a simple SQLi payload.

See SQL error in the API response.

And also it’s a POST method, So we can able to dump the database?

Let’s try…

There are two we use for database dump SQLmap, Ghauri.

I used the Ghauri tool because it is faster than Sqlmap. I feel.

*https://github.com/r0oth3x49/ghauri*

I just copied the full Post Request and created a file named a.txt.

Below mentioned how I retrieved the data from the top company database.

`ghauri -r a.txt - dbs - batch`
now we have the database name, we need to find the table names.

`ghauri -r a.txt - dbs -D xxxxxlive - table - batch`
and see we got the table’s name nxt going to find columns and Details.

`ghauri -r a.txt - dbs -D xxxxxlive -T admin - columns``ghauri -r a.txt - dbs -D xxxxxlive -T admin - dump - batch`
finally, we dumped all the data from the database. and now the bug was fixed by that company😁

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —

Thanks For Reading… see on next blog

[https://in.linkedin.com/in/sritharparthasarathi](https://in.linkedin.com/in/sritharparthasarathi)

Happy New Year — 2024…❀
