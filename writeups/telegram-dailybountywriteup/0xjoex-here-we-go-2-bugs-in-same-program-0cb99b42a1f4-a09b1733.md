# Here we go , 2 bugs in the same program

- **Source URL:** https://medium.com/@0xjoex/here-we-go-2-bugs-in-same-program-0cb99b42a1f4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905115317/https://medium.com/@0xjoex/here-we-go-2-bugs-in-same-program-0cb99b42a1f4
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9556 (id 9556)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Here we go 🚨, 2 bugs in the same program

“بِسْمِ اللَّهِ، وَالْحَمْدُ لِلَّهِ، وَالصَّلَاةُ وَالسَّلَامُ عَلَى رَسُولِ اللَّهِ، اللَّهُمَّ عَلِّمْنَا مَا يَنْفَعُنَا، وَانْفَعْنَا بِمَا عَلَّمْتَنَا، وَزِدْنَا عِلْمًا”

## **Intro**

Hi folks, This is Youssef Hany and this is my first writeup ever! Today, I will explain a simple Vertical BAC bug (to defeat perfectionism) in an external program.

## **First, BAC**

Access control enforces policy such that users cannot act outside of their intended permissions. Failures typically lead to unauthorized information disclosure, modification, or destruction of all data or performing a business function outside the user’s limits (due to OWASP).


**About Program**

As it is not allowed say program name we will call it “target.com”. This is a platform for sharing documents and editing it. It has a subdomain called “sign.target.com” for sharing signatures (which we will target).

**In Action**

While I am uploading a document, I have these 3 options and I will the choose first one.

Now, I can add any signature.

Once it’s approved, I can’t add any signer or sign myself which violates policy and could harm any business uses the platform. Buttt, I can add viewer.

But, it’s just a viewer.

With a looking at Burp Suite’s history, I found the GraphQL request of adding of viewer like the following and sent to Repeater:

`{"operationName":"updateAssignedUsersV1","variables":{"contract":"{\"id\":\"111joex111\",\"name\":\"Report.pdf\",\"dueTimeExpired\":0,\"type\":\"ME\",\"formBuilderType\":\"ASSIGN_EDITOR\"}","assigners":"{\"addUsers\":[{\"name\":\"ex\",\"email\":\"private_yasta@gmail.com\",\"requestType\":\"VIEWER\",\"group\":1}],\"updateUsers\":[],\"removeUsers\":[]}"},"query":"mutation updateAssignedUsersV1($contract: String!, $assigners: String!) {\n  updateAssignedUsersV1(contract: $contract, assigners: $assigners) {\n    ...BasicResponseData\n    __typename\n  }\n}\n\nfragment BasicResponseData on BasicResponse {\n  message\n  statusCode\n  __typename\n}\n"}`
As you may notice there is a parameter “requestType” with value “VIEWER” (the generic access control role). Without thinking, I changed it to “SIGNER” and resent the request.

Yubbb!! success.

Now, viewer became signer with Broken Access Control.

**Report Timeline**

\- 11 Feb: Submitted

- 18 Feb: Triaged

- 03 Mar: Bounty Rewarded

— — — — — —

## Second, SSTI

The second bug is Server Side Template Injection (SSTI) which occurs when a site uses templates and fails to validate user input against the template.

**In Action**

The new subdomain to test is “help.target.com”

As you can see, It’s a search input, and as you might expect. I tried XSS, SQLI, …etc. But, No results until I tested for SSTI with my payload list :

```
{{7*7}}
#{7*7}
{var $X="7*7"}{$X}                      
<?=7*7 ?>
{7*7}
${7*7}
<%=7*7 %>
[=3*3]
*{7*7}
[[7*7]]
#set($X="7*7") $X
{{=7*7}}
<%7*7%>
#=set($X="7*7")$X
@(1+2)
```
I found this.

Which means that the site detects “{{” and my challenge is to bypass it.

After some tries, I found that I could add one “{“ and encode the second one using URL encoding.

Yah, It works!!!

But, The sad end is that the subdomain is out-of-scope. 🤷♂️

**Conclusion**

Last but not least. Thanks for reading and I hope my first writeup provided useful insights. Feel free to share your feedback.
