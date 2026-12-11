# Bypassing CSRF token validation

- **Source URL:** https://medium.com/@ammarabdelhalem19/bypassing-csrf-token-validation-1b35d28bca81?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231012170243/https://medium.com/@ammarabdelhalem19/bypassing-csrf-token-validation-1b35d28bca81
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3847 (id 3847)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# What’s CSRF?

CSRF(Cross-Site Request Forgery) is a web application vulnerability that target the Clint side (browser), with CSRF you can force the victim’s browser to do unwanted actions like reset password, change email, or even steel some valuable information, etc..

# Example of CSRF vulnerability

Let’s consider that we test web app called **example.com**

This application vulnerable to CSRF at this endpoint

/account/reset

And this is the request

```
POST /account/reset HTTP/1.1
Host: examble.com
.....
npassword=qwerty&repassword=qwerty&csrf_token=7Giy8d8f46clpIR53ig8vayJko9
```
Explain the parameters:

- **npassword**: the new password
- **repassword**: rewrite the new password
- **csrf\_token**: this is the token of CSRF and this is our target to bypass

Let’s move to the techniques that we will use it to bypass the CSRF token protection

## 1# Just remove it 🙂

This’s right,

Some applications verify if it found, but if it not found will not make any thing

```
POST /account/reset HTTP/1.1
Host: examble.com
.....
npassword=qwerty&repassword=qwerty
```
## 2# Change the request method

Some times you will find that the validation of the CSRF vulnerability depends on the method that uses at the request,

The validation process can done if the request method **POST but if the request method GET** can be skip.

So the second is “Change the request method”

```
GET /account?email=info@examble.com HTTP/1.1
Host: examble.com
```
As you can see we change the request method at it was bypassed

## 3# CSRF token is tied to a non-session cookie

Sometimes the application made a lot of CSRF tokens and then store it on the server, when user make action that require to verify with CSRF token the server or the application compare the given CSRF token on the user’s request with any token stored on the server.

In this case the server or the web application will verify if the given CSRF token is belong to the user’s session cookie.

## 4# Duplicate it !

Simply, In sometimes if you duplicate the CSRF token at the request you will be able to bypass the protection.

```
POST /account/change-email HTTP/1.1
Host: example.com
Cookie: session=1DQGdzYbOJQzLP7460tfyiv3do7MjyPw; csrf=R8ov2YBfTYmzFyjit8o2hKBuoIjXXVpa
.....
email=info@attack.com&csrf=R8ov2YBfTYmzFyjit8o2hKBuoIjXXVpa
```
