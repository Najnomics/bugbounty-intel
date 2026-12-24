# Write-Up — Telegram Anonymous Chat Hack Bot

- **Source URL:** https://medium.com/@EroHack/write-up-telegram-anonymous-chat-hack-bot-ad3497f813ed?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241008075804/https://medium.com/@EroHack/write-up-telegram-anonymous-chat-hack-bot-ad3497f813ed
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7467 (id 7467)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
## What is an anonymous chat bot?

An anonymous Telegram chat bot is a bot that allows users to chat anonymously with others on Telegram. These bots are typically designed to connect individuals without revealing their usernames or personal information.

How it works:

1. The user first enters the bot, usually starting the process with a command like /start.
2. The bot randomly connects the user to another person, allowing them to start an anonymous conversation.
3. During the conversation, neither user can see the other’s identity or personal information.
4. After the chat ends, users can leave the conversation and be connected to a new person again.

These types of bots are designed to enable anonymous and free communication and may be used for informal chats and meeting new people in some communities.

## What is an Elasticsearch index?

An Elasticsearch **index** is a collection of **related documents** stored as **JSON**. Each document consists of **keys** and their corresponding **values** (strings, numbers, booleans, dates, arrays, geolocations, etc.).

Elasticsearch uses an efficient data structure called an **inverted index** to facilitate fast full-text searches. This index lists every unique word in the documents and identifies the documents in which each word appears.

During the indexing process, Elasticsearch stores the documents and constructs the inverted index, allowing for near real-time searching. The **index API** is used to add or update JSON documents within a specific index.

**Default port**: 9200

**How I hacked the anonymous chat bot on Telegram!?**

I was testing an address to see if it was vulnerable or not. Then I came across the ‘Elasticsearch index’ and noticed that they hadn’t changed the default port, and user information, including numeric IDs, message content, usernames, phone numbers, etc., was stored there. I was able to extract the data from that address using the simple tool ‘curl’ and convert it into a ‘json’ file for storage. For more information, you can visit the link below to understand the process of finding this bug and be able to utilize it.


```
https://127.0.0.1:9200/
Title: For example, you have the desired address you want to test, 
and at the end, you add the port '9200' to it.
```
# \*Tips:

Anonymous chatbots are not secure at all because they store your data and the information exchanged between you. I advise you to avoid using these bots under any circumstances.

And for more information and additional explanations, you can check out our Telegram channel.


**In the end, I want to say that nothing is safe! So take care of your information. :)**
