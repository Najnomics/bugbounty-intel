# Your Guide to a Free Google VPS

- **Source URL:** https://medium.com/@AbdelRhman_Sabry/your-guide-to-a-free-google-vps-13ea91788543?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251018175723/https://medium.com/@AbdelRhman_Sabry/your-guide-to-a-free-google-vps-13ea91788543
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11283 (id 11283)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Your Guide to a Free Google VPS**

## بِسْم اللَّه الرَّحْمن الرَّحِيم . . اللَّهمَّ صَلِّ وَسلَّم وبارك على نَبِينَا مُحمَّد

I was always on the lookout for a VPS, but I kept hitting the same frustrating wall: services like DigitalOcean, AWS, and even the main Google Cloud platform required a credit card just to sign up. This was a huge roadblock, especially with the recent restrictions on international payments from Egypt. So, what do you do when you need a free Virtual Private Server (VPS) to test your work without a credit card? If you want a place to run your code, learn Linux, or even use it for reconnaissance, Google has the solution! It’s a neat tool called **Google Cloud Shell**.

While it might not be a full-fledged VPS, it gives you a Linux machine running directly from Google’s servers, and the whole thing is completely free. In this guide, we’ll cover everything from the pros and cons to connecting it to your local terminal, step by step. Let’s get started!

### **So, What’s the Deal? The Good and The Bad**

Before we dive in, it’s important to understand what this service offers.

## 👍 The Pros (The Good Stuff)

- **Completely Free!** You get 50 hours per week without needing a credit card or anything (per Google account you have 😈).

- **The VPS Specs:** You get a machine with **8GB of RAM** and **100GB of storage**.
- **A Solid Linux System:** You’ll get a machine running a modern Ubuntu/Debian OS, and you even have administrator privileges (sudo). This means you can do whatever you need.
- **Blazing-Fast Internet!** Since you’re working directly from Google’s servers, anything you download will be incredibly fast.
- **Persistent Storage (5GB):** Your files, scripts, and settings will be saved in a 5GB persistent storage space. You also get 50GB of non-persistent storage, which means any data in it will be deleted when the session restarts. Anything inside the /home directory is permanent.
- **Developer-Ready:** You’ll find most of the tools you might need, like git, python, and docker, pre-installed and ready to go.
- **Easy Access:** You can open it directly from your browser using this link: [**https://shell.cloud.google.com/**](https://shell.cloud.google.com/). Or, even better, you can connect it directly to your local terminal (we’ll see how).

## 👎 The Cons (Things to Keep in Mind)

- **Not Always On:** The machine is ephemeral and shuts down on its own after about 20–30 minutes of inactivity. So, it’s not suitable for hosting a website or a bot that needs to be running 24/7.
- **Dynamic IP Address:** Every time you start a new session, you get a new IP address. This makes it unsuitable for anything that requires a static IP.
- **Limited Persistent Storage:** The 5GB of persistent storage can fill up quickly if you have large projects.
- **Fixed Resources:** You can’t upgrade the RAM or CPU. You have to work with what you’re given.

**The bottom line:** This service is excellent for learning, experimenting, or running simple, short-term tasks. However, it’s not a replacement for a paid server if you need something running continuously.

## Let’s Get Started! How to Set It Up on Your Windows Machine

## Step 1: Download the Google Cloud CLI

First things first, we need to download the official tool from Google that will allow your machine to communicate with their services.

1. Go to this link: [**Google Cloud CLI for Windows**](https://cloud.google.com/sdk/docs/install-sdk).
2. Download and install the program. The process is simple and straightforward, just like any other application.
3. When a screen with components appears, make sure you have the first two options checked:

- Google Cloud CLI Core Libraries and Tools
- Bundled Python

## Step 2: Setup and Login

After the installation is complete, open a new terminal (PowerShell is recommended).

1. Type this command:

`gcloud init`
1. A page will open in your browser. Log in with the Google account you want to use.
2. Accept any permissions it requests.
3. It will ask you to choose a project. Select any existing one or create a new one; it’s completely free.

## Step 3: Fix the PowerShell Issue (If You Encounter It)

If you get a long red error that says running scripts is disabled on this system, don’t worry. This is a security measure in PowerShell, and the fix is simple:

1. Open PowerShell again, but this time as an administrator (**Run as administrator**).
2. Type this command and press Enter:
Set-ExecutionPolicy RemoteSigned

`Set-ExecutionPolicy RemoteSigned`
1. It will ask for confirmation. Type Y and press Enter. The problem is now solved.

## Step 4: Connect to the Server!

Now everything is ready. This is the step you’ll perform every time you want to connect.

1. Open your regular terminal.
2. Type this command:
gcloud cloud-shell ssh

`gcloud cloud-shell ssh`
You’ll see it connect right away, and the command prompt will change to

`username@cloudshell:~$`
You’re now connected to the server!

## Important Note: What to Do If It Opens in a Separate PuTTY Window

If you notice that the command opens a separate window, it’s likely because an external tool called PuTTY was installed with the program. To connect from your current terminal, follow these manual steps:

**1. First, get the connection details:** Open the terminal and run the following command. This will display the full command that `gcloud` *would* run, without actually executing it.

`gcloud cloud-shell ssh --dry-run`
The output will be a long line of text. This line contains all the information you need to connect manually. Let’s break down an example output:

`'C:\Users\abdosabry\AppData\Local\Google\Cloud SDK\google-cloud-sdk\bin\sdk\putty.exe' -t -P 6000 -i 'C:\Users\abdosabry\.ssh\google_compute_engine.ppk' abdosabry@35.195.90.85 -m 'C:\Users\ABDOSA~1\AppData\Local\Temp\tmpfcv8dtw2'`
From this line, we can extract:

- **Port:** The number after `-P` is the port, which is `6000`.
- **SSH Key Path:** The path after `-i` is the location of your private key, `C:\Users\abdosabry\.ssh\google_compute_engine`.
- **Username:** The part before the `@` symbol is your username, `abdosabry`.
- **IP Address:** The address after the `@` is the server's IP for this session, `35.195.90.85`.

**2. Second, use the direct SSH command:** Now, assemble these pieces into a manual `ssh` command. The final command will look something like this: `ssh -i <path_to_your_key> <username>@<IP_address> -p <port>`

**Practical Example (you must change the details to match your own output):**

`ssh -i C:\Users\abdosabry\.ssh\google_compute_engine abdosabry@35.195.90.85 -p 6000`
**Warning:** The IP address changes every time you connect, so you’ll need to perform these two steps each time to get the new IP and connect to it.

Congratulations! You now have a free Linux server connected to your machine. Enjoy your experience!

## Connect with Me

Feel free to reach out to me through the following platforms:

💼 **LinkedIn:** [Abdelrahman Sabry](https://www.linkedin.com/in/abdelrahman-sabry-0a94511a5/)

ⓧ **Twitter (X):** [AbdelRhman\_Sabry 🇵🇸 (@AbdelRhman\_S21) / X](https://x.com/AbdelRhman_S21)
