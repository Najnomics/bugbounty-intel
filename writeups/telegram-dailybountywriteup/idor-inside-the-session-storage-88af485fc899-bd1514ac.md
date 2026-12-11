# IDOR - Inside the Session Storage

- **Source URL:** https://shahjerry33.medium.com/idor-inside-the-session-storage-88af485fc899?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250807062931/https://shahjerry33.medium.com/idor-inside-the-session-storage-88af485fc899
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1597 (id 1597)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# IDOR - Inside the Session Storage

**Summary**

IDOR stands for Insecure Direct Object Reference which is a vulnerability that falls under the broken access control category. In brief, this vulnerability arises when an application uses user-supplied input to access an object directly. Using insecure direct object reference vulnerability it is possible to gain horizontal privilege escalation and in some cases it can lead to vertical privilege escalation as well.

**Description**

I have found this vulnerability in one of the private program which went duplicate. The application was storing the ***user\_id*** in the session storage of the application and this user id was bound to the user’s account. It was a very simple and straight forward bug where no access control check was being performed on the ***user\_id*** of the user’s account. Simply changing the value led to horizontal privilege escalation. I was able to use another user’s account where I was able to manipulate the available funds.

**What is session storage ?**

Session storage is a web storage API that allows data to be stored in a web browser for a single session. Session storage is similar to local storage but the only difference is that, that the data is cleared when the browser is closed or the particular session is ended.

Session storage can be used to store user data, such as form data, during a user’s session, improving the user experience by reducing the need to send requests to a server.

**Anatomy of IDORs and Session Storage**

Unlike normal IDORs, the IDORs with session storage are different in nature as they do not make permanent changes at times however the severity is still the same.

*Normal IDORs*

In normal IDORs behaviour you can change the victim’s profile settings permanently unless the victim visits his/her profile and revert the change.

*IDORs in sessionStorage*

In this kind of IDORs the changes are not made on the permanent basis as the attack is being performed via sessionStorage. As soon as the browser is closed or the particular session ends the changes you made (for e.g. horizontal privilege escalation) will be reverted due to the nature of sessionStorage.

**How I found this vulnerability ?**

1. I went to target website, where you can see the balance (right side)

2\. I right clicked > Inspect > Storage > Session Storage > http://target.com

3\. Then I changed the user\_id to victim’s user\_id and reloaded the page

4\. I entered to the victim’s account

**Why this happened ?**

In my opinion,

This happened because the ***user\_id*** was bound to the user’s account and no access check was performed on it which led to this vulnerability.

**Impact**

Any user is able to access the account’s of another user’s which can lead to horizontal privilege escalation and in some case it might lead to vertical privilege escalation as well.

**Calculated CVSS**

*Vector String : CVSS:3.0/AV:N/AC:L/PR:N/UI:N/S:C/C:L/I:L/A:L*

*Score : 8.3 (High)*

**Mitigation**

Access check should be performed and verification of all the referenced objects should be done. An authentication and authorization check should also be performed. Apart from it the ids should be made alpha-numeric in order to prevent it from guessing.
