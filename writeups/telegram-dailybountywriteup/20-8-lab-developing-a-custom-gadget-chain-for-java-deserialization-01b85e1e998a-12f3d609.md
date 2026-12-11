# 20.8 Lab

- **Source URL:** https://cyberw1ng.medium.com/20-8-lab-developing-a-custom-gadget-chain-for-java-deserialization-01b85e1e998a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240820043256/https://cyberw1ng.medium.com/20-8-lab-developing-a-custom-gadget-chain-for-java-deserialization-01b85e1e998a
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6867 (id 6867)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 20.8 Lab: Developing a custom gadget chain for Java deserialization

## This lab uses a serialization-based session mechanism. If you can construct a suitable gadget chain, you can exploit this lab’s insecure deserialization to obtain the administrator’s password. To solve the lab, gain access to the source code and use it to construct a gadget chain to obtain the administrator’s password. Then, log in as the administrator and delete carlos | Karthikeyan Nagaraj

# Description

This lab uses a serialization-based session mechanism. If you can construct a suitable gadget chain, you can exploit this lab’s [insecure deserialization](https://portswigger.net/web-security/deserialization) to obtain the administrator’s password.

To solve the lab, gain access to the source code and use it to construct a gadget chain to obtain the administrator’s password. Then, log in as the `administrator` and delete `carlos`.

You can log in to your own account using the following credentials: `wiener:peter`

Note that solving this lab requires basic familiarity with another topic that we’ve covered on the [Web Security Academy](https://portswigger.net/web-security).

# Solution

## **Identify the vulnerability**

1. Log in to your own account and notice the session cookie contains a serialized Java object.
2. From the site map, notice that the website references the file `/backup/AccessTokenUser.java`. You can successfully request this file in Burp Repeater.
3. Navigate upward to the `/backup` directory and notice that it also contains a `ProductTemplate.java` file.
4. Notice that the `ProductTemplate.readObject()` method passes the template's `id` attribute into a SQL statement.
5. Based on the leaked source code, write a small Java program that instantiates a `ProductTemplate` with an arbitrary ID, serializes it, and then Base64-encodes it.

## Template

1. In case you get stuck, we’ve also provided a [ready-to-use program](https://github.com/PortSwigger/serialization-examples/tree/master/java/solution) that you can run instead. If you’re using our program, all you need to change is the `"your-payload-here"` string in the `Main.java` file. This instantiates and serializes a new `ProductTemplate` with its `id` set to whatever payload you enter here. The object is then Base64-encoded and output to the console ready for you to copy.
2. Use your Java program to create a `ProductTemplate` with the `id` set to a single apostrophe. Copy the Base64 string and submit it in a request as your session cookie. The error message confirms that the website is vulnerable to Postgres-based [SQL injection](https://portswigger.net/web-security/sql-injection) via this deserialized object.

## **Extract the password**

Having identified this vulnerability, you now need to find a way to exploit it to extract the administrator’s password. At this point, you have the following options for testing different payloads:

- Make changes in your Java file like you did in the previous step, recompile it, and run it again before pasting the new value into your session cookie. This can be time-consuming as you’ll have to repeat all of these steps for each payload you want to test.
- Alternatively, you can use the [Hackvertor](https://portswigger.net/bappstore/65033cbd2c344fbabe57ac060b5dd100) extension. You can then paste the raw serialized object into Burp Repeater and add tags that will update the offsets and Base64-encode the object automatically. This makes it much quicker to test a large number of payloads, and is even compatible with Burp Intruder.

## Template

In case you’ve not used Hackvertor before, we’ve provided the following template. Note that this is Base64-encoded here to avoid copy/paste issues:

`PEBiYXNlNjRfND6s7QAFc3IAI2RhdGEucHJvZHVjdGNhdGFsb2cuUHJvZHVjdFRlbXBsYXRlAAAAAAAAAAECAAFMAAJpZHQAEkxqYXZhL2xhbmcvU3RyaW5nO3hwdAA8QGZyb21fY2hhcmNvZGVfMz48QGdldF9sZW4gLz48QC9mcm9tX2NoYXJjb2RlXzM+WU9VUi1QQVlMT0FELUhFUkU8QHNldF9sZW4+PEBsZW5ndGhfMD5ZT1VSLVBBWUxPQUQtSEVSRTxAL2xlbmd0aF8wPjxAL3NldF9sZW4+PEAvYmFzZTY0XzQ+`
**To use this template:**

1. Copy and paste it into your session cookie in Burp Repeater.
2. Base64-decode it to reveal something that looks like this:
3. `<@base64_4>¬ísr#data.productcatalog.ProductTemplateLidtLjava/lang/String;xpt<@from_charcode_3><@get_len /><@/from_charcode_3>YOUR-PAYLOAD-HERE<@set_len><@length_0>YOUR-PAYLOAD-HERE<@/length_0><@/set_len><@/base64_4>`
4. Replace **both** occurrences of `YOUR-PAYLOAD-HERE` with the payload that you want to test. Leave everything else as it is.
5. Send the request. If you want to check the output that Hackvertor generated, you can look at the request on the “Logger” tab.

There are several ways to extract the password, but for this solution, we’ll perform a simple, error-based [UNION](https://portswigger.net/web-security/sql-injection/union-attacks) [attack](https://portswigger.net/web-security/sql-injection/union-attacks).

1. [Enumerate the number of columns](https://portswigger.net/web-security/sql-injection/union-attacks#determining-the-number-of-columns-required-in-an-sql-injection-union-attack) in the table (8).
2. [Determine the data type of the columns](https://portswigger.net/web-security/sql-injection/union-attacks#finding-columns-with-a-useful-data-type-in-an-sql-injection-union-attack) and identify that columns 4, 5, and 6 do not expect values of the type string. Importantly, notice that the error message reflects the string input that you entered.
3. [List the contents of the database](https://portswigger.net/web-security/sql-injection/examining-the-database#listing-the-contents-of-the-database) and identify that there is a table called `users` with a column called `password`.
4. Use a suitable SQL injection payload to extract the password from the `users` table. For example, the following payload will trigger an exception that displays the password in the error message:
5. `' UNION SELECT NULL, NULL, NULL, CAST(password AS numeric), NULL, NULL, NULL, NULL FROM users--`
6. To solve the lab, log in as `administrator` using the extracted password, open the admin panel, and delete `carlos`.

A YouTube Channel for Cybersecurity Lab’s Poc and Write-ups

Github for Resources:

Telegram Channel for Free Ethical Hacking Dumps

Thank you for Reading!

Happy Ethical Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
