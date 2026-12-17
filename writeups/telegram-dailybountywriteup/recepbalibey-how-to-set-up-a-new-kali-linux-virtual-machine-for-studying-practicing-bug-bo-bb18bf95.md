# How to set up a new Kali Linux virtual machine for Studying | Practicing | Bug Bounty ?

- **Source URL:** https://medium.com/@recepbalibey/how-to-set-up-a-new-kali-linux-virtual-machine-for-studying-practicing-bug-bounty-6ec16222c294?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240228034535/https://medium.com/@recepbalibey/how-to-set-up-a-new-kali-linux-virtual-machine-for-studying-practicing-bug-bounty-6ec16222c294
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5003 (id 5003)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How to set up a new Kali Linux virtual machine for Studying | Practicing | Bug Bounty ?

People who want to learn about cybersecurity, ethical hacking, or make some money with bug bounty programs need a special setup to isolate their environment, better toolset and have more freedom. Kali Linux is a great operating system for this. This guide will help you create a Kali Linux virtual machine on your local machine.

Some keywords — things we will cover: VirtualBox, Kali Linux, pimpykali, wordlists, sublime text, docker, postman, burp suite, show your ip address on the panel, snapshot.

# 1. Download and Install VirtualBox

VirtualBox is a free and open-source virtualization software that allows you to create and run virtual machines (VMs) on your computer. In simpler terms, it’s a tool that lets you run multiple operating systems on a single physical machine simultaneously. For example, you could have Windows on your computer but use VirtualBox to run Linux machines at the same time. It is very easy to download and install, pretty straightforward and it can be found in here: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)

After you install the VirtualBox, also download the extension pack and install it using the GUI of VirtualBox, you might need in future.

How you can install the extension pack: 

File > Tools > Extension Pack Manager > Install

or just simply from Tools, click those dots and you will see Extensions.

Here is my current setup for VirtualBox with multiple machines installed:

# 2. Download Kali Linux

Kali Linux is a powerful, specialized operating system designed for cybersecurity professionals, ethical hackers, and anyone involved in penetration testing and security research. It comes with a vast collection of pre-installed tools for tasks like network analysis, penetration testing, vulnerability assessment, and digital forensics.

You can download the Kali Linux in many forms but the easiest for the beginners to download Pre-Built version and just couple of clicks, you can have a Kali Linux in your VirtualBox environment!

Here is the link: [https://www.kali.org/get-kali/#kali-virtual-machines](https://www.kali.org/get-kali/#kali-virtual-machines)

After you download the Pre-Built Kali Linux VirtualBox version, you will see in your downloads a zip file. Simply unzip it and you are going to see:

Simply, double click and you are going to have your VM ready in your VirtualBox. This point, you might want to configure additional things if you prefer, such as the RAM capacity, number of processors, network adapter etc. If you have enough capacity, it is always good to give at least around 4GB of RAM for better performance.

If you are not sure which network adapter to use, it really depends on your cases. If you analyse a malware, you might want to isolate yourself totally. Better to read about it further. Resources:

- [https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/networkingmodes.html](https://docs.oracle.com/en/virtualization/virtualbox/6.0/user/networkingmodes.html)

- [https://www.virtualbox.org/manual/ch06.html](https://www.virtualbox.org/manual/ch06.html)

# 3. Setting Up

You are ready to hit that Start button and open a new world!

The login panel will welcome you. In other versions of download options, you need to configure steps to reach there but since this is already built one, it is fast and easy. You can login your account with default credentials:

```
username= kali
password= kali
```
Probably you are already familiar with terminal, let’s open the terminal and we will do pretty much everything there. First, let’s check our keyboard layout. I like to have a English layout but you can have whatever you want, for example to set a Turkish layout (just change the last letters with the country code):

`setxkbmap tr`
I personally want to create a new user for myself but you can just stick with kali user but just change the default password.

Creating a new user:

(username=recepsec)

```
// add -m new user
sudo useradd -m recepsec
// creating a password for the user we created
sudo passwd recepsec
// Add the user to the sudo group and 
// change the default shell of the newly added user to bash
sudo usermod -a -G sudo recepsec
sudo chsh -s /bin/bash recepsec
```
Now you can reboot the machine and login with your user. Open the terminal again and we keep doing our setup process.

One of the most important thing to do is updating the system, of course:

`sudo apt update -y && sudo apt upgrade -y`
After that, we can get our pimpykali script. It is a great tool to create your Kali Linux in a faster way. It installs some important things we might need in our researchs.

Always install this kind of additional tools — repositories in your /opt folder.

And before we run the tool, open the Power Manager application which you can find on your Kali menu and change the sleeping options, so your VM does not go to sleeping mode when you are away. Because we might need to wait for this script to run for a while and no need to have some problems.

```
cd /opt
sudo git clone https://github.com/Dewalt-arch/pimpmykali.git
cd pimpykali
sudo ./pimpykali.sh
N
```
Let it run and accept things on the way. (no need to enable as root the user, press N) Then, restart your VM.

We are good to go with our CTFs, Bug Bounty or research. I will install some tools that I find useful to keep whenever I have a freshly installed Kali. In this step, you can take a snapshot of the machine or you can do this after we install some more tools, up to you.

*What is a snapshot of the VM?*

Snapshots are primarily used to capture the current state of a virtual machine, especially when the VM is in a stable or desired condition. This can be helpful for various reasons, such as before making significant changes, installing new software, or conducting potentially risky operations. Take a snapshot before making significant changes to your VM, like installing new software or applying system updates. If something goes wrong, you can quickly revert to the snapshot.

Now, let’s install some additional tools:

```
sudo apt install docker.io -y && sudo apt install docker-compose -y
sudo apt install seclists -y
sudo apt install openvpn -y
sudo apt install kali-legacy-wallpapers -y && sudo apt install kali-wallpapers-all -y
```
You can change your wallpaper image with the new cool ones we just installed. OpenVPN is already installed but it is just to double check and you will need that when you do some CTFs. 

Seclists is pretty useful when you do enumeration of subdomains — directories.

Some other must-have tools are Burp Suite and Postman, of course.

***Postman*** is a popular collaboration platform for API development. It simplifies the process of developing, testing, and managing APIs by providing a user-friendly interface. Postman allows developers to design, test, and document APIs. It provides a graphical interface for creating and sending HTTP requests to test API endpoints.

Download: [https://www.postman.com/downloads/](https://www.postman.com/downloads/) and install:

```
┌──(recepsec㉿kali)-[~/Downloads]
└─$ tar xvzf postman-linux-x64.tar.gz
┌──(recepsec㉿kali)-[~/Downloads]
└─$ sudo mv Postman /opt
┌──(recepsec㉿kali)-[~/Downloads]
└─$ rm postman-linux-x64.tar.gz
┌──(recepsec㉿kali)-[~/Downloads]
└─$ sudo ln -s /opt/Postman/Postman /usr/bin/postman
┌──(recepsec㉿kali)-[~/Downloads]
└─$ postman
```
**Burp Suite** is an integrated platform for security testing web applications. One of its primary features is the intercepting proxy, which sits between the user’s browser and the target web application. This allows users to inspect and modify the traffic between the browser and the application, helping identify security issues. Burp Suite includes an automated scanner that can analyze web applications for common security flaws, such as SQL injection, cross-site scripting (XSS), and more.

Download: [https://portswigger.net/burp/communitydownload](https://portswigger.net/burp/releases/professional-community-2023-11-1-4?requestededition=community&requestedplatform=)

**Sublime Text** is a versatile and lightweight text editor. That is what I prefer to have it in my environment, it is up to you. It is known for its speed, simplicity, and extensive customization options. Sublime Text supports syntax highlighting for a wide range of programming and markup languages, making it suitable for various development and scripting tasks. You can use it for: Scripting and Coding, Log Analysis, Configuration File Editing, and Documentation.

```
┌──(recepsec㉿kali)-[~/Downloads]
└─$ wget -qO - https://download.sublimetext.com/sublimehq-pub.gpg | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/sublimehq-archive.gpg > /dev/null
┌──(recepsec㉿kali)-[~/Downloads]
└─$ echo "deb https://download.sublimetext.com/ apt/stable/" | sudo tee /etc/apt/sources.list.d/sublime-text.list
┌──(recepsec㉿kali)-[~/Downloads]
└─$sudo apt update -y
┌──(recepsec㉿kali)-[~/Downloads]
└─$sudo apt install sublime-text
```
Extra:

I like to show my IP address of the VM on the panel. Sometimes you need to know your local IP, you will see why when you study :)

```
cd Downloads
┌──(recepsec㉿kali)-[~/Downloads]
└─$ sudo wget https://raw.githubusercontent.com/psbelin/ip_widget/master/ip_widget.sh && sudo chmod 777 ip_widget.sh
┌──(recepsec㉿kali)-[~/Downloads]
└─$ ifconfig
// my adapter is eth0, it can be different for you
┌──(recepsec㉿kali)-[~/Downloads]
└─$ ./ip_widget.sh eth0
```
Then, go to panel to add:

`//home/recepsec/Downloads/ip_widget.sh eth0`
Add a Generic Monitor to the taskbar Right click on the task bar -> Panel -> New items -> select “Generic monitor”
