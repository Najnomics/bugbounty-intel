# Bypassing OTP Verification in a Signup Page

- **Source URL:** https://medium.com/@rat010/bypassing-otp-verification-in-a-signup-page-13976f724017?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731090837/https://medium.com/@rat010/bypassing-otp-verification-in-a-signup-page-13976f724017
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6791 (id 6791)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bypassing OTP Verification in a Signup Page

# Introduction

In the world of web security, even the smallest vulnerability can lead to significant breaches. Today, I’m sharing an intriguing discovery I made during my bug bounty— a critical OTP bypass vulnerability on a website’s signup page. This bug allowed bypassing the email verification step, compromising the integrity of the signup process.

# **The Vulnerability**

The issue lay within the OTP (One-Time Password) verification mechanism used during user registration. Here’s a step-by-step walkthrough of how I found and exploited this vulnerability:


1. **Filling Out the Signup Form**

I began with filling out the signup form with necessary details such as my email, name, mobile number, and country. After submitting the form, the website sent a One-Time Password (OTP) to my email address for verification.

2\. **Intercepting the Request**

Using Burp Suite, I intercepted the signup request and examined the response. Here’s what the response looked like:

```
{
  "data": {
    "genericOTP": {
      "channel": "email",
      "email": "test123@gmail.com",
      "requestStatus": "Successful",
      "referenceId": "C3917417C8D82C2504ABA54EE055D4564A942F35",
      "errors": null,
      "__typename": "GenericOTPOutput"
    }
  }
}
```
The response contained a `referenceId`, which seemed crucial for the OTP validation process.

3\. **Testing OTP Validation**

Next, I tested the website response with an incorrect OTP by capturing the request. Here’s the response for an incorrect OTP:

```
{
  "data": {
    "validateGenericOTP": {
      "referenceId": null,
      "valid": null,
      "errors": [
        {
          "code": "1116",
          "name": "error",
          "errorInInputPath": null,
          "description": "Sorry, this PIN is incorrect. Please use ‘resend PIN’ to receive a new PIN.",
          "__typename": "GenericErrorOutput"
        }
      ],
      "__typename": "ValidateGenericOTPOutput"
    }
  }
}
```
The website correctly identified the incorrect OTP and returned an error message.

4\. **Valid OTP Response**

When I entered the correct OTP, the response was:

```
{
  "data": {
    "validateGenericOTP": {
      "referenceId": "C3917417C8D82C2504ABA54EE055D4564A942F35",
      "valid": "true",
      "errors": null,
      "__typename": "ValidateGenericOTPOutput"
    }
  }
}
```
Notably, the `referenceId` remained the same as in the initial OTP request.

5\. **Exploiting the Flaw**

I observe that the `referenceId` did not change between OTP requests. Here’s how I exploited this flaw:

- I filled the signup form again, intercepted the request, and saved the new `referenceId`.

- I then attempted to verify with an incorrect OTP, captured the request, and replaced the `referenceId` in the error response with the valid `referenceId` from the previous request.

- Forwarding this modified request allowed me to bypass the OTP verification. ***Thank You!***

*Twitter: @*[rat760](https://twitter.com/rat760)
