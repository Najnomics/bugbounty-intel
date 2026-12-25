# Practice Lab Setup for Application Security Testing

- **Source URL:** https://medium.com/@Kamal_S/practice-lab-setup-for-application-security-testing-9fa2c9b45917?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817150911/https://medium.com/@Kamal_S/practice-lab-setup-for-application-security-testing-9fa2c9b45917
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6937 (id 6937)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Practice Lab Setup for Application Security Testing

Hello Everyone!!

In this blog, I will cover the steps to setup most popular dummy apps for practicing application security techniques and approach to find out vulnerabilities.

First we need to download **XAMPP** to host intentionally vulnerable apps. Download the latest version from the given link — [https://www.apachefriends.org/download.html](https://www.apachefriends.org/download.html)

I will setup xampp in Kali Linux so downloading the supported file as shown below -

Open the terminal and make sure your current directory is set to path where downloaded xampp file is present and run below command to provide installer permission to execute -

Now run below command to run it -

It will open a window of XAMPP, click on the **Forward** button to proceed with the installation steps.

**Important Note**: XAMPP will be installed to **/opt/lampp** path so we must go this directory while running command related to xampp in future.

Once xampp installation has been done successfully, we will start setting up vulnerable apps.

**Mutillidae Setup:**


Mutillidae is a vulnerable web application designed for practicing and improving web application security skills. It is commonly used in penetration testing and security training environments to simulate real-world vulnerabilities. The project is open-source and is built on PHP and MySQL, making it easy to set up on various platforms, including local environments and virtual machines.

Open terminal and change directory path to **/opt/lamp/htdocs** directory then run below mentioned command -

Now start xampp server using command as: **sudo ./xampp start** which should show below result

Access mutillidae application using mentioned URL —

**http://127.0.0.1/mutillidae/src/**

Now click on the **Login/Register** button and start practicing exploits of available vulnerabilities.

**BWAPP Setup:**


bWAPP (short for “buggy Web Application”) is an open-source, deliberately insecure web application designed to help security enthusiasts, developers, and students learn about web application vulnerabilities. bWAPP is built using PHP and MySQL and is used as a practical tool for improving web security skills through hands-on experience of solving 100+ vulnerabilities.

Download the application setup file from the given link — [http://www.itsecgames.com/download.htm](http://www.itsecgames.com/download.htm)

Move the downloaded file in /**htdocs** folder using below mention command

Go to /htdocs folder and unzip the downloaded file and if needed provide full permission to DVWA folder after extracting -

Now start xampp server as mentioned previously and access given URL in browser — [http://127.0.0.1/bWAPP/install.php](http://127.0.0.1/bWAPP/install.php) and click on here button.

Once setup is completed, click on the **New User** button and create an account for testing purpose.

After login to the application, start practicing available challenges in right side dropdown and initially make sure that security level is set to Low.

**DVWA Setup:**


Damn Vulnerable Web Application (DVWA) is a PHP/MySQL web application that is damn vulnerable. Its main goal is to be an aid for security professionals to test their skills and tools in a legal environment, help web developers better understand the processes of securing web applications and to aid both students & teachers to learn about web application security in a controlled class room environment.

The aim of DVWA is to practice some of the most common web vulnerabilities, with various levels of difficulty, with a simple straightforward interface. Please note, there are both documented and undocumented vulnerabilities with this software. This is intentional. You are encouraged to try and discover as many issues as possible.

Download DVWA setup file in the htdocs folder using below mentioned command -

Make sure xampp is in running stage and then access [http://127.0.0.1/DVWA/](http://127.0.0.1/DVWA/) url in browser which will throw error as “DVWA System error — config file not found. Copy config/config.inc.php.dist to config/config.inc.php and configure to your environment.” User can check detailed steps available in — [http://127.0.0.1/DVWA/instructions.php](http://127.0.0.1/DVWA/instructions.php)

Follow the below mentioned steps to resolve the issue and if needed provide full permission to DVWA folder -

Open the .php in editable mode to set db\_user = root and password = ‘ ’

Now open given URL to setup DVWA application [http://127.0.0.1/DVWA/setup.php](http://127.0.0.1/DVWA/setup.php)

Scroll down to bottom and click on the **Create/Reset Database**. If its successful, application login page will open and user can use **admin**:**password** value as credentials to login and practice the available challenges. Make sure DVWA Security level is set to Low for beginners.

**WebGoat Setup:**


WebGoat is an open-source, deliberately insecure web application maintained by OWASP (Open Web Application Security Project) that serves as an educational platform for teaching web application security. It is designed to simulate real-world vulnerabilities and allows users to explore various attack vectors in a safe and controlled environment.

WebGoat setup is straight forward. Open the given link in the browser — [https://github.com/WebGoat/WebGoat/releases](https://github.com/WebGoat/WebGoat/releases)

Download the latest webgoat file -

Go to the directory where jar file is downloaded and open terminal to run below command -

Make sure the given port number in the command is not in use by any other service.

Wait for a few seconds and then [http://127.0.0.1:8080/WebGoat](http://127.0.0.1:8080/WebGoat) URL in browser to access the WebGoat application.

Create a test account and start practicing.

**Disclaimer**: All these applications are intentionally made as vulnerable and I do not take any responsibility for the way in which any one uses this application. If your system is compromised due to setup of all these vulnerable applications, it is not my responsibility, it is the responsibility of the person/s who downloaded and installed it. Thanks to all respective team/person for providing such applications for learning purpose.

Practicing these lab challenges will help beginners in application security domain. One can learn about several vulnerabilities and their exploit techniques. A person who is interested in Cyber Security domain specially in AppSec, should start with learning with these dummy applications instead of attempting testing in real world application.

Thank you..
