# SQL Injection in a Windows Application Exposing Millions of Records

- **Source URL:** https://medium.com/@dreadpacket/sql-injection-in-a-windows-application-exposing-millions-of-records-3814dda58b27
- **Fetched from:** https://medium.com/feed/@dreadpacket
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Introduction

Hello everyone,

I’m **DREADPACKET**. I’m a cybersecurity specialist with a focus on web application penetration testing. My work involves identifying vulnerabilities, improving security, and staying ahead of emerging cyber threats.

This write-up describes how I discovered a critical SQL injection vulnerability in a Windows desktop application that exposed millions of sensitive records.

### The Journey Begins

During my analysis, I examined the internal structure of the Windows application using dnSpy.

After loading the executable into dnSpy, I noticed that the code was not obfuscated or encrypted, which allowed me to read and analyze the application logic.

During this process, I discovered a hardcoded resource link inside the application:

https://temp.XXXXXXXXX.com/Editor/ReselerStart\_protected.exe

This discovery helped me understand how the application interacts with external components.

### Analyzing the Activation Process

I downloaded the file ReselerStart\_protected.exe and executed it. When opened, the application required an activation code to continue.

This indicated that the application communicates with a remote server for activation verification.

To analyze the activation process, I used HTTP Debugger to monitor network traffic.

By intercepting the traffic, I identified the following HTTP request:

POST /insta.php HTTP/1.1

Content-Type: application/x-www-form-urlencoded

Host: XXXXXXXXXX.com

Connection: Keep-Alive

Content-Length: 56

getaviable=89EC3D510A18A476AC58413582177304&Code=hexaphp

This request showed that the application sends user-controlled input to the backend server. The two parameters were:

- getaviable – likely a device identifier
- Code – the activation code entered by the user

Since these parameters contained user-controlled input, they became targets for further testing.

### Testing Using Burp Suite

To further analyze the request, I transferred it to Burp Suite.

Using Burp Suite Repeater, I successfully resent the request and confirmed that I could modify and control the parameters.

This allowed me to begin testing for SQL injection vulnerabilities.

### Confirming SQL Injection Vulnerability

I tested the getaviable parameter using the following payload:

' order by 111-- -

The server responded with the following error:

Unknown column '111'

This error confirmed that the input was being processed directly in a SQL query without proper sanitization, indicating a SQL injection vulnerability.

### Extracting Sensitive Data

To confirm exploitation, I used the following payload:

' OR 1=1-- -

The server responded with sensitive data from the database, including:

- WhatsApp numbers
- Viber numbers
- Device information
- User records

This confirmed that the SQL injection vulnerability allowed unauthorized access to sensitive information. The injected condition forced the database to return all available records.

### Conclusion

This write-up demonstrated how reverse engineering, traffic analysis, and manual testing led to the discovery of a critical SQL injection vulnerability in a Windows application.

The vulnerability exposed millions of sensitive records and highlighted the importance of secure coding practices and proper input validation in application development.

### Contact

If you’d like to connect or learn more about my work, you can reach me at:
