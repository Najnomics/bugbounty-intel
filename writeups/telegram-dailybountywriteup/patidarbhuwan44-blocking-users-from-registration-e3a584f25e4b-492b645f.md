# Blocking  Users from Registration

- **Source URL:** https://medium.com/@patidarbhuwan44/blocking-users-from-registration-e3a584f25e4b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241110164803/https://medium.com/@patidarbhuwan44/blocking-users-from-registration-e3a584f25e4b
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7179 (id 7179)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Blocking Users from Registration

Let’s begin ,

I was hunting on a public program so just started with some basic recon and Info gathering stuff , at this point i mostly try to find the Origin-IP of target Because i don’t want to mess-up with Firewalls. for this

**-> en.fofa.info
-> web-check.xyz                            [ Bonus ]
-> Shodan**

Now lets get back to Bug………..

we will assume target as paisa.com, it has a login and registration form at endpoint ***‘ /***creat**e*’ .***

# Registration

At registration we have to fill 3 field to create an account . Email , OTP and Password. the process of account creation is

```
1. First we need to fill email on email field .
2. Click on send verification code and fill that field.
3. Select password and click on submit.
```
```
POST /create HTTP/2
Host: paisa.com
Cookie: 
{
  "email":"example.com",
  "OTP":"235686",
  "password":"@Hello123",
  "form":"create"
}
```
I have tried several Bug types on registration form but no luck , while playing with parameters like removing anyone or sending unexpected data type or special characters. i have noticed something unusual response when i try to remove Password field , so i continued playing with no password field and changing other 2 fields email and OTP respectively.

# The Bug

Playing long with this parameters i got 200 OK but don’t know what actually happened. the request look like

```
POST /create HTTP/2
Host: paisa.com
Cookie: 
{
  "email":"example.com",
  "OTP":"",
  "form":"create"
}
```
After investigating i found that account was created but we can’t login , because password is required for login and we have not created it while registration,

So, i have tried creating password by going to “forget password” option and unfortunately password got created, i was sad but tried to login using that credential in a hope that i will find something inside,

but wait i am still unable to login to account as it says “Your email is not verified yet” and there is no other option to verify email then using OTP while registration.

**It is OTP bypass and User Block**

Result :- User Account is Blocked by attacker and now he can’t create account. This vulnerability can be used to disrupt paisa.com user acquisition process by preventing new users from signing up. It could also be leveraged in more targeted attacks against specific users.

# **TAKEAWAY**

```
1. Always try as many possibilities as possible that can lead to a bug and
   change in time, size, or response.
2. Never Lose Hope.
```
