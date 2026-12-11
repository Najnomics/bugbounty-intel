# Path Traversal — Server-side vulnerabilities

- **Source URL:** https://onyxwizard.medium.com/path-traversal-part-1-server-side-vulnerabilities-e1d552f2db73?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240223222045/https://onyxwizard.medium.com/path-traversal-part-1-server-side-vulnerabilities-e1d552f2db73
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5359 (id 5359)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
So Called ***Directory traversal*** allows an attacker to view or perhaps write on files that he is not allowed to. Lets have a look How its performed !!!

This lab contains a path traversal vulnerability in the display of product images. To solve the lab, retrieve the contents of the `/etc/passwd` file.

To perform path traversal you need to install Burp suit tool from **Portswigger**


Our goal is to find the contents of the `/etc/passwd` file. In-order to execute it we need to traverse to that specific folder, but how? from the above website we can aeea lot of shopping item displayed, try to click any one and see the change in the URL section.

\# Before

https://www.web-security-academy.net/

\# After

https://www.web-security-academy.net/product?productId=1


Now we can see a product id parameter. This is where HTML side of things comes in let get a bit insight about it. The “productid=1” here specifies the item number to be mapped with the details of that specific product. If the parameter input is not validated then we can traverse through the file directory.

https://www.web-security-academy.net/product?productId=/etc/passwd


**Oops!!! Coming Back to the Concept of HTML**

The structure of the web hosting and its meta data/images are stored on disk in the location `/var/www/images/` so we need to traverse backwards to go to the root directory in this case its Linux so we use “../../../” we use 3 times to traverse back to the root folder if the folder is under images section.

Now try to open an image from that product description.

https://www.web-security-academy.net/image?filename=27.jpg


Here you can see “filename” as a parameter, which takes image as input. try the above mechanism.

[https://www.web-security-academy.net/image?filename=../../../etc/passwd](https://www.web-security-academy.net/image?filename=..%2F..%2F..%2Fetc%2Fpasswd)


Now you have successfully traversed to the contents of the `/etc/passwd` file.
