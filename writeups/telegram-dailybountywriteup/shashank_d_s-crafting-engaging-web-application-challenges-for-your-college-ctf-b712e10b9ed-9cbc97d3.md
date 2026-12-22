# Crafting Engaging Web Application Challenges for Your College CTF

- **Source URL:** https://medium.com/@shashank_d_s/crafting-engaging-web-application-challenges-for-your-college-ctf-b712e10b9ed6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250414212818/https://medium.com/@shashank_d_s/crafting-engaging-web-application-challenges-for-your-college-ctf-b712e10b9ed6
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9362 (id 9362)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*INTRODUCTION*

I’m Shashank D S, also known as D4rkHxnd, a 6th-semester Computer Science and Engineering student with a passion for cybersecurity and an aspiring penetration tester. In March 2025, I organized a Capture The Flag (CTF) event at my college for 70–80 participants, leveraging a local LAN setup and a Google Cloud backup to ensure a seamless experience.This article shares my journey of creating and hosting web application challenges for the CTF, from designing the challenges to setting them up, offering a guide for others looking to build similar challenges for their college events.

This article guides you through creating and setting up web application challenges for your CTF, detailing our journey in designing and hosting them on a local server with a cloud backup, featuring vulnerabilities like SQL injection, POST request manipulation, as well as Input Validation with MD5 hash collision. The articles linked below gives you a clear image of hosting your CTF.

[Hosting a Successful CTF event at Your College on a LAN or Using the Cloud.](/@shashank_d_s/hosting-a-successful-ctf-event-at-your-college-on-a-lan-or-using-the-cloud-767da16c92af)

[Creating your own Cryptography , steganography and OSINT challenges.](/@Espress0/from-competitor-to-creator-the-vision-behind-the-cyborg-ctf-1cfa76721eb1)


*Let’s Begin*

When I began planning how to host the web applications, I faced a choice between using the cloud or a local LAN. The primary challenge with the cloud was potential internet speed issues when all teams accessed it simultaneously. After careful consideration, I decided to host the web challenges on a locally created server, as we would select a fixed number of teams to advance from the second round to the third round.

The key focus was to dockerize the challenge files and run the server, enabling easy setup of load balancers between two servers, implementing rate limiting to restrict the number of requests per second per IP, and applying resource limiting to prevent the server from crashing.

Now it’s time to start developing the challenges. I had numerous attack types to consider for inclusion, but the biggest constraint I faced was time, with very little available to craft challenges that mimic real-world vulnerabilities. Consequently, I opted to design challenges that offer a taste of attacks requiring creativity and a basic understanding of web application pentesting, striking a balance where newbies won’t feel overwhelmed and experts won’t find them too easy.

*The Final Plan*

After considerable deliberation, I finalized my plan as follows. The CTF would feature a total of five challenges, all interconnected and running in different directories within a single Docker container, offering significant advantages in terms of management and deployment.

The first challenge would be a warm-up, designed to be very easy to boost the confidence of newbies. Next, an average-level challenge would introduce participants to web application pentesting. I then planned a time-consuming challenge involving input validation, which, upon completion, led to another input validation page. This unfolded as intended during the CTF, with participants, including experts, spending considerable time on it, prompting deeper thinking. The final challenge was a hard-level SQL injection task, which remained unsolved within the CTF timeframe. This structure defined the web application round for the final stage.

*Creating and Testing the Servers to Run the Challenges*

As mentioned in the previous article (“[Hosting a Successful CTF at Your College on a LAN or Using the Cloud](/@shashank_d_s/hosting-a-successful-ctf-event-at-your-college-on-a-lan-or-using-the-cloud-767da16c92af)”), I needed to limit the rate of requests from a single IP per second to ensure server stability. In this setup, I carefully addressed two additional aspects: assigning unique, long directory names to each directory hosting the challenges to avoid conflicts, and implementing a load balancer on one server to efficiently distribute requests between the two servers. I have published the challenge files, along with the configured Docker setups and Nginx load balancer on the web1 server, in my GitHub repository at [https://github.com/shashank-d-s/CYBORG\_ROUND\_3](https://github.com/shashank-d-s/CYBORG_ROUND_3).

Being familiar with HTML, CSS, JavaScript, and PHP, I decided to use these languages for developing the challenges. For the final SQL challenge, I opted for SQLite over MySQL, as it allowed me to create a simple database file without the need to run a separate SQL server, simplifying the setup. After consistent effort over a long period, I successfully created all the challenges. To keep the challenge solutions private, I will not disclose all the details of their creation.

With my challenges ready, I prepared to host them on my local servers, opting for Kali OS within Docker to leverage its built-in functionalities, which reduced the effort of reinstalling tools. I then built the Docker containers, configuring them to restart on system reboot or failure, and implemented rate limiting and load balancing (more details are available in the previous article, “[Hosting a Successful CTF at Your College on a LAN or Using the Cloud](/@shashank_d_s/hosting-a-successful-ctf-event-at-your-college-on-a-lan-or-using-the-cloud-767da16c92af)”).

After successfully hosting the challenges on both servers, I used Apache Benchmark (a tool to test web server performance by sending requests) to evaluate their capacity. The tests revealed that our servers, equipped with 16 GB RAM, Intel i7 10th Gen processors, and 100 GB SSDs, could handle approximately 5,000 requests per second.

*Final Testing and CTF Day Success*

After conducting the final tests, I opened the web challenges to the participants, who eagerly attacked them during the CTF day. I am proud to say that the setup encountered no issues, ensuring a smooth and enjoyable experience for all participants.

For more details or to address any queries, feel free to [CONTACT ME](https://www.linkedin.com/in/shashank-d-s-2922aa1b2/) at any time without hesitation.
