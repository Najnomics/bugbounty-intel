# Upload Vulns

- **Source URL:** https://medium.com/@julius.grosserode.19/upload-vulns-3c139f507b28?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822081202/https://medium.com/@julius.grosserode.19/upload-vulns-3c139f507b28
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9631 (id 9631)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Upload Vulns 📂💥

[This is part of my NahamSec Bug Bounty course summary series.](/@julius.grosserode.19/hands-on-web-exploitation-course-by-nahamsec-8807aad7de58)

Quite often web apps have a file upload feature. This could be a profile picture or legal documents. If you can exploit it by, for example, uploading a webshell (we’ll come to that) you have a upload vulnerabilitie. Other file upload vuln’s include: xss, path traversal and XXE.

Here is what a jpeg upload looks like if you capture it with caido or burp:

`POST http://mybankingsite.com/account/image_upload.php HTTP/1.1````
Content-Type: multipart/form-data; boundary=----WebKit FormBoundaryePkpFF7tjBAqx29L
------WebKitFormBoundaryePkpFF7tjBAqx29L
Content-Disposition: form-data; name="MAX_FILE_SIZE"
```
`100000````
------WebKitFormBoundaryePkpFF7tjBAqx29L
Content-Disposition: form-data; name="upload"; filename="test.jpg"
Content-Type: image/jpeg
```
`[... some data...]``------WebKitFormBoundaryePkpFF7tjBAqx29L--`
So some basic stuff you can try is messing with the file extension and content type. [Here is a list of common Content Types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types/Common_types). You can try changing the filename to sth like `test.jpg.php` .

Another no brainer is changing the filename to a xss payload. Check if the filename is reflected and try escaping the context if you need to:

```
------geckoformboundarycb999a26aaabe95247fcd32fbcb9af06
Content-Disposition: form-data; name="file"; filename="<img src=x onerror=alert()>.png"
Content-Type: image/png
```
`------geckoformboundarycb999a26aaabe95247fcd32fbcb9af06--`
You can also try xss by setting the content type to `html/text` and puting the payload into the file content. This might work even tho the filename ends in the extension .png and therefore dosent get blocked by restrictions that only look at the extension.

Lastly you could try path traversal inside the filename and/or overwriting files. Here is an example were you replace the ssh key with your own:

```
------WebKitFormBoundaryePkpFF7tjBAqx29L
Content-Disposition: form-data; name="upload"; filename="../../.ssh/authorized_keys"
Content-Type: image/jpeg
[... my key...]
--WebKitFormBoundaryePkpFF7tjBAqx29L--
```
[I wrote about path traversal in more detail here.](/@julius.grosserode.19/local-file-disclosure-743f88291211)

## Solutions

**rce, multipart/form-data, traversal, inline (**this last question will be removed soon)

Nahamsec mentions one trick that he saw working a few types. You can always try to remove the mime-type (Content-Type: …) entirely.
