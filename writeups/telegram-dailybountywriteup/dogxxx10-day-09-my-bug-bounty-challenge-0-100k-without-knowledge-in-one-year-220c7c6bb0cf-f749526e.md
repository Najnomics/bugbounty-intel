# Day 09

- **Source URL:** https://medium.com/@dogxxx10/day-09-my-bug-bounty-challenge-0-100k-without-knowledge-in-one-year-220c7c6bb0cf?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250113184237/https://medium.com/@dogxxx10/day-09-my-bug-bounty-challenge-0-100k-without-knowledge-in-one-year-220c7c6bb0cf
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8448 (id 8448)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Day 09: My Bug Bounty Challenge … 0–100k without knowledge in one year!**

Starting today the ninth day of my challenge with a small review of what has already been seen previously, but with a greater focus on web applications so that I can reinforce some things and improve my knowledge base and notes.

In today’s review the following topics were covered:

\- web applications interagem com browsers, porem rodam em servidores e databases

\- adopt a client-server architecture to run and handle interactions

\- have front and back end components

\* front end -> what the user sees \[website interface\] run on the clint side

\* back end -> the web application \[source code\] run on the server side {back end server/databases}

###OBS: because of this allows organizations to host powerful applications with near-complete real-time control over their design and functionality while being accessible worldwide.

\- examples of web applications:

\* GMAIL

\* Amazon

\* Google Docs

#Web Applications vs. Websites

\- websites are static and cannot be changed in real-time. \[(web 1.0)\]

\* they were created to represent a specific information

\- web applications \[web 2.0\] presenting dynamic content based on user interface.

\* are fully functional and can perform varios functionalities for the end-user.

##Web Applications vs. Native Operating System Applications

\- the web applications can run in a browser on any operating system. the functionality of a web application runs remotely on the remote server.

\- native OS applicationsare much faster to load and interact with. native applications are usually more capable than web applicatins, as they have a deeper integration to the operating system and are not limited to the browser’s capabilities only.

##Web Application Distribution

\- the most common web applications include:

\[OpenSource\]

WordPress

OpenCart

Joomla

\[ClosedSource\]

Wix

Shopify

DotNetNuke

\- That types of web applications i will see later”

###Security Risk of Web Applicaitons

\- because they are usually accessible from any country by with an internet connection and a web browser and usually offer a vast attack surface. there are many automated tools for scanning and attacking web applications that, in the wrong hands, can cause significant demange.

OBS: to properly pentest web applications, we need to understand how they work, how they are developed, and what kinf of risk lies at each layer and component of the application depending on the tecnology in use.

\- To study more about it :

OWASP Web Security Testing Guide -> [https://github.com/OWASP/wstg/tree/master/document/4-Web\_Application\_Security\_Testing](https://github.com/OWASP/wstg/tree/master/document/4-Web_Application_Security_Testing)

OBS: One of the most common procedures is to start by reviewing a web application’s front end components, such as HTML, CSS, JS \[also known as the front end trinity\], and attempt to find such as \[Sensitive Data Exposure\] and \[Cross-Site Scripiting (XSS)\].

URLS to study:

Sensitive Data Exposure -> [https://owasp.org/www-project-top-ten/2017/A3\_2017-Sensitive\_Data\_Exposure](https://owasp.org/www-project-top-ten/2017/A3_2017-Sensitive_Data_Exposure)

XSS -> [https://owasp.org/www-project-top-ten/2017/A7\_2017-Cross-Site\_Scripting\_(XSS)](<https://owasp.org/www-project-top-ten/2017/A7_2017-Cross-Site_Scripting_(XSS)>)

#Attacking Web Applications

\- A relatively simple code change may introduce a catastrophyc vulnerability or a series of vulns that can be chained together to gain access to sensitive data ir remote code execution on the web server or oter hosts in the environment, such as database servers.

\- It’s not uncommon to find flaws that can lead directly to code execution, such as a file upload form that allows for the upload of a malicios code or a file inclusion vulnerability that can leveraged to obtain RCE.

\- If we often find an sql injection vuln that use AD for authentication, we can often pull most of all AD user mail addresses, which are often the same as their usernames, this data can then be used to permorm a pass spraying against web portals that use AD for authentication.

URLs to study:

pass spraying:https://us-cert.cisa.gov/ncas/current-activity/2019/08/08/acsc-releases-advisory-password-spraying-attacks

\* Real-0world examples of web applications attacks and the impact are as follows:

1- SQL Injection: Obtaining AD usernames and performing a pass spraying attack against VPN or email portal.

2- File Inclusion: Reading source code tofind a hidden page or directory which exposes additional functionality that can be used to gain RCE.

3- Unrestricted File Upload: A web appĺication that allows a user to upload a profile picture that alows any file type to be uploaded (not just images), this can be leveraged to gain full control of the web applicaton server by uploading malicious code.

4- IDOR: When combined with a flaw such as BAC, this can often be used to access another user’s files or functionality.

5- BAC: if the account registration functionality is designed poorly, a user may perform priv esc when registering.

\### Web Application Layout

\- It is important to understand the varios ways web applicatons can run behind the scenes, the structure of a web applicationm its components,

and how they can be set up within a company’s infraestructure.

##Web Application Infrastructure

\- web applications can use some different infrastructure setups \[models\].

Client-Server

One Server

Many Servers — One DataBase

Many Servers — Many DataBases

Url to study:

Load balancer: [https://en.wikipedia.org/wiki/Load\_balancing\_(computing)](<https://en.wikipedia.org/wiki/Load_balancing_(computing)>)

Serverless: [https://aws.amazon.com/lambda/serverless-architectures-learn-more](https://aws.amazon.com/lambda/serverless-architectures-learn-more)

Microservices: [https://aws.amazon.com/microservices](https://aws.amazon.com/microservices)

\### Web application Architecture

\- Presentation Layer: consistsof UI process components that enable communication with the application and the system.

\- Application Layer: this layer ensures that all clients request are correctly processed

\- Data Layer: works closely with the application layer to determine exactly where the required data is stored and can be accessed.

URLs to study:

Microsoft docs: [https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures](https://docs.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

ISS ISAPI: [https://learn.microsoft.com/en-us/previous-versions/iis/6.0-sdk/ms525172(v=vs.90)](<https://learn.microsoft.com/en-us/previous-versions/iis/6.0-sdk/ms525172(v=vs.90)>)

PHP-CGI: [https://www.php.net/manual/en/install.unix.commandline.php](https://www.php.net/manual/en/install.unix.commandline.php)

##Microservices

\- We can think of microservices as independent components of the web application, which in most cases are programmed for one task only.

\- The use of microservices is considered SOA, built as a collection of different automated functions focused on a single business goal.

\* \[nevertheless, these microservices depend on each other\]

\- Another essential and efficient microservice component is that they can be written in different languages and still interact.

\- The AWS whitepaper provides an excelent overview of microservice implementation.

URLs to study:

[https://en.wikipedia.org/wiki/Service-oriented\_architecture](https://en.wikipedia.org/wiki/Service-oriented_architecture)

[https://d1.awsstatic.com/whitepapers/microservices-on-aws.pdf](https://d1.awsstatic.com/whitepapers/microservices-on-aws.pdf)

#Serverless

\- this type of architecture gives a company the flexibility to build and deploy applications and services without have manege infrastructure, all server management is done by the cloud provider, which gets rid of the need to provision, scale, and maintain servers needed to run applications and databases.

URLs to study:

[https://aws.amazon.com/serverless](https://aws.amazon.com/serverless)

#Architecture Security

\* Understand the general architecture of web applications and each web application’s specific design is important when performing a penetration test on any web application, in many cases, an individual web api vulnerability may not necessarily be caused by a programming error but by a design error in its architecture.

URLs to study:

RBAC: [https://en.wikipedia.org/wiki/Role-based\_access\_control](https://en.wikipedia.org/wiki/Role-based_access_control)
