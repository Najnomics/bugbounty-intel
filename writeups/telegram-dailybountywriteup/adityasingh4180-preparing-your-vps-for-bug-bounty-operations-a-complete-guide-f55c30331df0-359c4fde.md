# Preparing Your VPS for Bug Bounty Operations

- **Source URL:** https://medium.com/@adityasingh4180/preparing-your-vps-for-bug-bounty-operations-a-complete-guide-f55c30331df0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817143803/https://medium.com/@adityasingh4180/preparing-your-vps-for-bug-bounty-operations-a-complete-guide-f55c30331df0
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6775 (id 6775)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Preparing Your VPS for Bug Bounty Operations: A Complete Guide

## We need VPS a lot for bug bounty automation because we cannot sit in front of the computer 24/7 and scanning or automation takes a lot of time. Here I will tell you step by step setup of VPS.

There are many options for backup such as DigitalOcean, Hostinger, Oracle and vultr.

But I will choose [**veeble.org**](https://www.veeble.com/?n=1037) vps because it is a little cheaper and it accepts payment through UPI so that I do not have to use the card and like other vps, it charges less for the first month and charges more from the second month onwards. It does the same as it will charge the first time, it will charge the next time also.

so Let’s start :-

step 1. First visit to the [veeble.com](https://www.veeble.com/?n=1037) site

step 2. You select according to your budget, I select the basic one (StarterFlex) .

step 3. Select this as per your convenience, I select monthly and go with the default or you can manage something as per your budget.

step 4. In the control panel, select cli (command line only) and in the operating system, select Debian or Ubuntu with which you are comfortable and then continue.

step 5. You can put my promo code in the promotional section.

`1037G22JDWA`
step 6. Now you are on the register page. Create an account by entering your name, number, email, password, and addresses. If you have not already created an account, then

step 7. After everything is done, pay the bill and then wait for 1–2 hours, after that the company itself will mail you for the root password and ssh ip address .

step 8. now open the linux or window terminal and type this command

`$ ssh root@123.11.11.1`
step 9. After connecting via ssh root and password ,now update the repository

```
$ apt update
$ apt upgrade -y 
```
step 10. Now clone [OK-VPS](https://github.com/mrco24/OK-VPS) in you’r ssh machine

`$ apt-get update -y && apt-get install git -y && git clone https://github.com/mrco24/OK-VPS.git && cd OK-VPS && chmod +x okvps.sh && ./okvps.sh`
This repository will install the Recon based tool in your vps machine .

## 2. Maintaining Active SSH Sessions: Running Commands in the Background Even After Disconnect/close to you’re machine.

**step 1.** install the **Tmux** tool so that your tools will run in the background 24/7.

Install tmux (if not already installed):

`$ sudo apt-get install tmux`
step 2. Start a new tmux session:

`$ tmux new -s mysession`
step 3. If you want to list a tmux session

`$ tmux ls`
step 4. Reattach to your tmux session later just type

`$ tmux attach -t mysession`
step 5. step 3. If you want to exit a trunks session completely

`$ exit`
Thank you for reading my write-up. I hope you found the information valuable and insightful. If you have any questions or feedback, feel free to reach out. Happy exploring and good luck with your vps .
