# HackTheBox Broken Authentication (Skills Assessment)

- **Source URL:** https://medium.com/@N0UR0X01/hackthebox-broken-authentication-skills-assessment-c43feaab1a52?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241002064523/https://medium.com/@N0UR0X01/hackthebox-broken-authentication-skills-assessment-c43feaab1a52
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7401 (id 7401)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# HackTheBox Broken Authentication (Skills Assessment)

## **Hello World Today I will solve the Broken Authentication Skills Assessment in HackTheBox Bug Bounty path.**

# Let’s get started…

First, I used the IP address that was provided to access the web application on the browser.

There is a login page so let’s go to it and test it out.

I entered some wrong credentials like nour:nour to see the response and he replied to me with this response

“Unknown username or password”

so let's go to ‘Register a new account ’ and create an account

I tried to create an account with these credentials nour:nour but the web application stopped me and showed me this policy

So I created an account with this certificate “nour:N0uR56789123” and I succeeded in creating the account

Then I went to the login page again and I tried to login with my new account and I got this response

Let’s go back to the login page and try putting in the wrong password and our username like “nour:LoL456789123” and I got a new error

So I noted this

When I try to login with a non-existent username, I get this error message: “Unknown username or password”.

ِAnd When I try to log in with an existing username but the wrong password I get this error: “Invalid credentials”.

Now I can brute force this form to get some usernames,

Let’s use ffuf with [xato-net-10-million-usernames.txt](https://github.com/danielmiessler/SecLists/blame/master/Usernames/xato-net-10-million-usernames.txt) from [SecLists](https://github.com/danielmiessler/SecLists) to brute force usernames but first, we need our “Content-Type”, and “PHPSESSIONID” headers to use it in ffuf because we brute forcing a PHP Form and we can get it by intercepting a login request in burp

```
Content-Type: application/x-www-form-urlencoded
PHPSESSID=omnsv4jmtrvj05ur7qkhhqio3e
```
now let’s brute force with ffuf

`ffuf -u http://83.136.249.29:45638/login.php -w /usr/share/wordlists/seclists/Usernames/xato-net-10-million-usernames.txt -H "Content-Type: application/x-www-form-urlencoded" -b "PHPSESSID=omnsv4jmtrvj05ur7qkhhqio3e" -d "username=FUZZ&password=N0uR56789123" -fr "Unknown username or password"`
- u: To set the target URL
- -w : To set the wordlist
- -H : To set the wordlist
- -b: To set the ‘PHPSESSIOINID’ header
- -d: To set the post parameters
- -fr: To hide the response contains this message “Unknown username or password”

And we got a username ‘gladys’

Now that we have a username but no password, we will use rockyou.txt, but we should remember the password policies we saw when we created our account.

```
    Contains at least one digit
    Contains at least one lower-case character
    Contains at least one upper-case character
    Contains NO special characters
    Is exactly 12 characters long
```
Now we need to narrow the search to extract passwords that meet these policies from rockyou.txt and create a new word list.

So I used this command to generate a new wordlist called ‘password.txt’

`grep -P '^(?=.*[0-9])(?=.*[a-z])(?=.*[A-Z])[a-zA-Z0-9]{12}$' rockyou.txt > password.txt`
Now we can brute force the password using the same ffuf command but changing the -b flag and editing the username and password to “username=gladys&password=FUZZ”, And changing the wordlist to ‘password.txt’ and Changing the -fr flag to “Invalid credentials” Because now we have a username and we are using brute force to get the password, this means that if the password is wrong, we will see this error message “Invalid credentials”

`ffuf -u http://83.136.249.29:45638/login.php -w /usr/share/wordlists/seclists/Usernames/xato-net-10-million-usernames.txt -H "Content-Type: application/x-www-form-urlencoded" -b "PHPSESSID=omnsv4jmtrvj05ur7qkhhqio3e" -d "username=gladys&password=FUZZ" -fr "Invalid credentials"`
and we get the password.

Let’s login to this account using these credentials

we have a 2fa page and I tried to generate a wordlist from 0000 to 9999 and isn’t working

NOTE: to generate a wordlist for brute forcing OTPs use this command

`seq -w 0 9999 > otp.txt`
So I tried a force-browsing technique

we know that the web application redirects us to the ‘/profile.php’ after login

So, simply changing the directory from ‘[http://83.136.254.47:57509/2fa.php](http://83.136.254.47:57509/2fa.php)’ to ‘[http://83.136.254.47:57509](http://83.136.254.47:57509/2fa.php)/profile.php’ and I get this error

So let's use burp Repeater to know what’s happened

First, we must intercept the Request when we try to access a ‘/profile.php’ and send this request to Repeater

and we get the flag in our Repeater but Let’s try to access this directory on our browser

to access it we must intercept the request and then intercept the response then click on forward

now we intercept the response and we get the same response in our Repeater

now let's change the status code from 302 to 200 then click Forward

and we got the flag :)

What happened?

Why can't we access the ‘/profile.php’ From the beginning?

The answer is that the developer forgot to add an ‘exit’ after the code that prevents us from accessing other directories without the OTP.

This code redirects the user to '`/2fa.php'` if the session is not active,

```
if(!$_SESSION['active']) {
	header("Location: 2fa.php");
}
```
To prevent the protected information from being returned in the body of the redirect response, the PHP script needs to exit after issuing the redirect

```
if(!$_SESSION['active']) {
	header("Location: 2fa.php");
	exit;
}
```
If you find it helpful, ***Kindly*** give me *respect* from here **N0UR0X01-HTB**
