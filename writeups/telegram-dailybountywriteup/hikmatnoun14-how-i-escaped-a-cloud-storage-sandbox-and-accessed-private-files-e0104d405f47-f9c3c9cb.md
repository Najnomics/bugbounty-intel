# How I Escaped a Cloud Storage Sandbox and Accessed Private Files

- **Source URL:** https://medium.com/@hikmatnoun14/how-i-escaped-a-cloud-storage-sandbox-and-accessed-private-files-e0104d405f47?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@hikmatnoun14
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15016 (id 15016)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*An authorization bypass that turned a restricted third-party application into a potential threat to an entire cloud storage account.*

### Introduction

While testing a cloud storage platform as part of its bug bounty program, I came across an interesting authorization vulnerability in its public API.

What started as a simple permission check eventually turned into a sandbox escape that allowed a restricted application to access private files, modify data outside its authorized directory, and even make private content publicly accessible.

The company’s identity and sensitive technical details have been redacted for confidentiality.

### Understanding the Permission Model

The platform allows developers to create third-party applications that interact with a user’s cloud storage through its API.

One of the available permission levels restricts an application to its own dedicated folder.

The idea is simple: when a user authorizes an application, the application should only be able to access files inside that specific folder, without having access to the rest of the account.

Even if the application has read and write permissions, those permissions should remain within its sandbox.

I wanted to see whether this restriction was consistently enforced across the API.

### Finding the Vulnerability

I started by creating a restricted application and authorizing it through the normal OAuth consent flow.

My first request listed the contents of the application’s dedicated folder.

The response was exactly what I expected:

```
{
    "entries": [],
    "has_more": false
}
```
The folder was empty, and the application appeared to be properly isolated.

While experimenting with the API, I noticed that attempting to change the storage namespace through an HTTP header resulted in an error.

HTTP/2 400 Bad Request

The server clearly recognized that the application was restricted and refused the operation.

But what if I expressed the same storage location through the request body instead of the header?

I kept the same endpoint, the same access token, and the same permissions. I only changed how the storage location was referenced.

And boom.

HTTP/2 200 OK

```
{
    "entries": [
        {"name": "[REDACTED_FOLDER]"},
        {"name": "[REDACTED_FILE]"}
    ]
}
```
*Simplified and redacted response.*

Instead of an empty folder, the server returned 27 entries from my private cloud storage.

Private file names, folder names, identifiers, sizes, content hashes, and other metadata were suddenly accessible to an application that was supposed to be restricted to an empty folder.

No additional permissions. No new access token. No additional user consent.

At this point, I knew I had something worth investigating further.

### Going Beyond Metadata

My next question was whether the vulnerability was limited to reading file metadata or whether it could affect other operations as well.

I started testing different file-management operations using the same restricted application.

The results were interesting.

The application was no longer effectively restricted to its dedicated folder.

What was supposed to be a limited third-party integration could now perform operations on private files that the user had never authorized it to access.

### Making Private Files Publicly Accessible

Reading and modifying private files was already a significant security issue, but I wanted to demonstrate the actual impact of the vulnerability.

After further testing, I discovered that private content could also be exposed through the platform’s public sharing functionality.

I opened the generated link using an unauthenticated client, without any access token, session cookies, or even an account.

HTTP/2 200 OK

The file was accessible.

To make sure I was retrieving the actual private file, I compared the SHA-256 hashes of three independently retrieved versions:

- The original file downloaded by its owner.
- The file retrieved through the restricted application.
- The file downloaded anonymously.

All three hashes were identical.

This confirmed that the exposed content was byte-for-byte identical to the original private file.

Further testing also demonstrated that the issue was not limited to individual files. Entire directories could be affected.

### Another Unexpected Discovery

While continuing my investigation, I discovered that the vulnerability also affected the platform’s temporary upload functionality.

Under normal circumstances, this feature allows an application to generate a temporary URL for uploading files without requiring the recipient to authenticate.

However, the application’s sandbox restriction was not consistently enforced here either.

I was able to demonstrate that temporary upload capabilities could affect files outside the application’s authorized directory.

This introduced another security concern: private files could potentially be created or overwritten through a temporary URL without authentication.

All modifications were performed on my own account, and the original content was restored afterward.

### Security Impact

What initially appeared to be a simple authorization bypass eventually affected 22 API operations.

The vulnerability affected all three fundamental principles of information security: confidentiality, integrity, and availability.

The affected application only needed the user’s initial authorization. The user never had to grant full access to their cloud storage.

Cross-account access was not demonstrated. The confirmed impact was limited to the account that authorized the application.

That distinction is what made the vulnerability significant. Users could authorize an application believing their private files were protected, while the application could potentially access content outside its intended sandbox.

### What I Learned

Sometimes, finding a vulnerability is not about discovering a hidden endpoint or using a complicated payload.

Sometimes, it is about questioning why the same operation is handled differently depending on how it is expressed.

In this case, a security restriction worked when the storage location was specified through a header but failed when an alternative representation was used in the request body.

A small change in a request revealed a much larger authorization problem.

It also reminded me of the importance of continuing to investigate a vulnerability beyond the initial proof of concept. What initially looked like unauthorized access to file metadata eventually became a much more significant finding.

### Final Report Status

After several days of waiting, the security team reviewed my submission.

Unfortunately, another researcher had already reported the same vulnerability, and my report was closed as a duplicate.
