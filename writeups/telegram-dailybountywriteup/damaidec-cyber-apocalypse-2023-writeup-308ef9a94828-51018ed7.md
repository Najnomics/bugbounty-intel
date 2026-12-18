# Cyber Apocalypse 2023 writeup

- **Source URL:** https://medium.com/@damaidec/cyber-apocalypse-2023-writeup-308ef9a94828?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126144542/https://medium.com/@damaidec/cyber-apocalypse-2023-writeup-308ef9a94828
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2106 (id 2106)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Cyber Apocalypse 2023 writeup

This year CA CTF was really good and I can definitely say it was beginner friendly specially the pwn challenges as it helps new player to understand and how to perform buffer overflow

Hackthebox and staff/people involved here on the CTF was really amazing and would like to thank you for this event and I learned a lot also my teammate anantha vijay despite being busy he still manage to solve some challenges on Blockhains, misc, rev, forensics and etc…

*PWN | Initialise Connection, Questionaire, Getting Started , Labyrinth*

*WEB | Trapped Source, Gunhead, Drobots, Passman, Orbital, Didactic Octo Paddles*

*FORENSICS | Plaintext tleasure, Alien Cradle ,Extraterrestrial Persistence, Roten, Packet Cyclone, Relic Maps*

*REV | Shattered tablet, needle in a haystack, hunting license,* She Shells C Shells

*HARDWARE | Timed Transmission, Critical flight, Debug*

*MACHINE LEARNING | Reconfiguration*

*CRYPTO | Ancient encoding, Small Steps*

*MISC | Persistence*


## Forensics

### Plaintext tleasure

the challenge give us a pcap file so right click follow tcp stream and go to stream 4 will give us the flag

### Alien Cradle

The challenge give a simple powershell code and we just need to fix the flag by removing the ‘ + ‘

### Extraterrestrial Persistence

unzipping the file it show some encoded string but we could see that it was in base 64 to decode we could use cyberchef or use echo and base64 -d to decode

### Roten

the challenge give us another pcap file and based on the description it says it was compromised and there are some uploaded file there are 2 things we can do here 1 is to check command parameters for RCE file upload such as cmd and the common command that is being executed such as whoami, id, ls and etc… the other part is to check all the post request

checking the cmd string search we got a good response but the flag is not here

checking the request method post it shows an obfuscated php file

checking what it was its kinda hard to manually deobfuscate this so what we could do here is we echo the $bhrTeZXazQ so we can get what the file does

next is to run this code on a malware sandbox or php sandbox or on any VM to run the code and I used onlinephp sandbox to run the code now we could see the flag.

### Packet Cyclone

The challenge is about evtx file and based on the description we could use chainsaw a tool for doing forensics on evtx rapidly

to run the tool we could use hunt and we need to provide the sigma rules and mapping given on the zipped file

running the command it show 2 response and both of them are executing powershell. We could see here that the attacker used rclone to perform data exfiltration and used mega as its own cloud provider

The challenge need us to connect to ip, port and answer some few question below is the solution script to get the flag and the highlighted text was the answer to the questions

### Relic Maps

This 1 is interesting since it was using onenote phishing attack

Reading the description it seems like we can download the file on /relicmaps.one.

what we could do here is to run the file or extract it using binwalk but the fastest way is to perform strings

after running strings we could see some html code and most probably it would be an .hta the html code act as a dropper and downloads window.bat

checking window.bat it was obfuscated so what we could do here is to do a dynamic analysis and upload it to malware sandbox

uploading it to hybrid analysis shows it executes a powershell command and spawns some kind of process

fixing it a little bit we could see that its using AES encryption and gzip stream compression, at this point i was stuck doing static analysis and my teammate anantha vijay goes for dynamic analysis and managed to get the flag. According to him the $uZ0cm creates an exe file and that where the flag stored at

upload the windows.bat to the windows host also the powershell with the echo $uZ0cm;

after uploading we run the file and we could see the file content was in decimal output

use cyberchef to decode decimal and we could see it has DOS mode which means its an exe file

scrolling down a bit we could see our flag

## WEB

### Trapped Source

checking webpage it shows some pin code and checking source shows what is the correct pin

entering the pin code we got our flag

### gunhead

checking the source code shows that its doing ping -c 3 and have a command line for sanitization

trying some remote code execution payload works and got our flag

### Drobots

checking the source again its an SQL and shows the there might be an SQL Injection

trying simple payload to bypass admin with SQLI works and we can get our flag in the admin dashboard

### passman

This 1 is a bit new to me since it was a graphql endpoint and it was kinda interesting

intercepting the register endpoint it shows the query it created for graphql

checking the functionality of the webpage just simply adds your own password

checking the source code i found it odd that the UpdatePassword was not included in the functionality of the website despite of being in the source code.

reading it closely it seems like the query is similar to Login query so what we could do here is to get a request of login and change the query LoginUser to UpdatePassword

and then we add our target username which is admin after sending the request it shows successful and login on to the application shows our flag

### Orbital

checking the source code shows again that it cant bypass login but still there might be some kind of SQL Injection attack here

so intercept response and put it to r.txt then do sqlmap -r r.txt — batch — dump it was successful and automatically decrypted the hash and give us the password for the admin

after login in we could export some files and theres comment line that it should escape characteres so we could try some Local file inclusion exploit here

doing that shows a sucesful response but finding the flag was a bit hard and somehow it was changed to signal\_sleuth\_firmware we can validate this by running the docker file or checking the source code

we can see here that its doing a COPY flag.txt and put it as /signal\_sleuth\_firmware

### Didactic Octo Paddles

first is we need to register and login intereacting with the functionality of the website doesnt show any interesting stuff

checking the admin endpoint shows that we are not admin

looking at the source code it seems like its using JWT none algorithm this give us an idea to for none algorithm jwt attack

we could use the burp extension for jwt to use for exploiting JWT None algorithm

after trying that it was success and we got the admin dashboard but theres no functionality here aside from checking active users

checking the /admin endpoint it shows jsrender.templates and might be some kind of Server Side Template Injections

looking for some resources we found this and after a couple of tries it works and breaks the application giving us a 500 internal server error and have to respawn the docker, so i just executed here the RCE payload \`[https://appcheck-ng.com/template-injection-jsrender-jsviews](https://appcheck-ng.com/template-injection-jsrender-jsviews)

after trying the payload it works and we can now get the flag

## PWN

### Initialise Connection

the first 3 pwn challenge was good introduction for new player doing Binex it was showing how to connect to the port, provided some script to use to perform BoF and some other stuff

the solution here just connect and type 1 to get flag

### Questionnaire

This challenge shows how to perform simple buffer overflow by answering some questions like what is the protection it has, type of file and decompiling where are some functions are located at

so the below screenshot was the answer to the questions

here we used gdb-peda to get the exact length of the payload to overflow the input

here is the solution script for the challenge

### Getting Started

next was just overflowing the input by giving it 56 length payload

### Labyrinth

running the application shows what door to use and if we provided wrong door it exits us theres no overflow also on the first input

looking at the ghidra we could see that local\_18 is being compared to 069 or 69

trying that works and ask for 2nd input next is to overflow the input and we got segmentation fault which is a good sign getting the length it was 56 bytes

next is to find the function we could jump into and we see that theres escape\_plan function wherein it reads the flag.txt

so far here is our script but running it doesnt give us the flag

so next thing i did was to find a ret value i used ROPgadget to find the ret or alternatively we could use the ret value we got from gdb-peda

running the script was succesful and give us the flag

## REV

### Shattered tablet

decompiling the binary file on ghidra shows some interesting string and it seems like it was the flag the thing is how are we going to fix it on their own value

if we could notice there is a pattern created in here such as local\_48\_1\_1 which give us the idea it was the correct pattern

so following that idea give us the full flag

### Needle in a Haystack

run strings \<target file name> then scroll a bit you will see the flag

### hunting license

this challenge needs to connect to a ip and port and answer some questions

below is the screenshot to answer the questions

checking the exam function shows the first password

looking at the reverse function shows an hex value and the password was in reverse format to decode it using the terminal we could use xxd -r -p

next was the xor clicking the t2 value shows the hex value for the next password

checking the xor function we could see here that param\_4 is the XOR key since it has the ^ param\_4 which mean xor

to decrypt this we could use cyberchef

alternatively we can use ltrace to get the 3 password

here is the solution script to get the flag

### She Shells C Shells

this 1 was simple but made me to overthink and thinking why the hell im getting incomplete value but it seems like i was just using the wrong value to get the correct flag

checking the func\_flag it shows some xor encryption with m1 and m2 value

double clicking the m2, m1 and t value will show the equivalent hex value and we could highlight it and do a special copy as array to get all the hex value

using t as the flag value and m2 as the key shows the flag

## Hardware

### timed transmission

unzipping the file shows a .sal and the challenge just simply ask us what tool to use to analyze the file

looking around what tool to use we have a similar tool used on cyberapocalypse 2021 and also it was introduced to THM cyberadevent

[https://support.saleae.com/logic-software/sw-download](https://support.saleae.com/logic-software/sw-download)

after downloading and running the tool we could see our flag now

### Critical flight

unzipping the file shows a .gbr file extension and i dont know what was this file is so i looked around what tool to use and also asked chatgpt what was it

the file was a PCB

we can use some online tool here for gerber viewer (.gbr) and upload our zip file there [https://www.pcbway.com/project/OnlineGerberViewer.html](https://www.pcbway.com/project/OnlineGerberViewer.html)

after uploading the file shows it was a PCB and we got 3 options here to check top bottom and the layers

checking the bottom part shows the first part of the flag

and the 2nd part of the flag was in the layer we need to strip some values here on the left to show clearly the flag

HTB{533\_7h3\_1nn32\_w02k1n95\_0f\_313c720n1c5#$@}

### Debug

next is a .sal file again and this time it doesnt show the flag like last time

looking around what we could do we found this writeup [https://tay1or.li/post/cyber-apocalypse-2021/#serial-logs](https://tay1or.li/post/cyber-apocalypse-2021/#serial-logs)

after trying what he did on the blog shows the flag unfortunately i will not be able to explain this 1 since im not really good and familiar with hardware stuff but you can check out his blog for more details

## Machine Learning

### reconfiguration

reading the description and the analysis.ows gives the hint to use scatter plot

googling about what is a scatter plot it was used for pinpointing or making a graph of the data and excel have a scatter plot

so here i uploaded the points.csv and create a scatter plot chart

after creating the scatter chart shows our flag

## Misc

### Persistence

the challenge was to make a request 1000 tries and theres a lot of method here to use such as burpsuite, creating a script and i think ffuf will works too

so I created a bash script that goes infinitely and after waiting for a while we got our flag at 1006 request

## Crypto

### Ancient Encodings

checking the source it shows that the flag is being encoded in hex and base64

we could use xxd -r -p and base64 -d to decode and get the flag

### Small steps

connecting to the port shows N, e and the flag which we can probably use RSActftool here to decrypt and get the flag

python3 RsaCtfTool.py -n 5569000263679431450658022809953470518271153045874831267475506646457262105912649980543528096447758951295914542174896866965807817183727745007469315450408509 -e 3 — uncipher 70407336670535933819674104208890254240063781538460394662998902860952366439176467447947737680952277637330523818962104685553250402512989897886053


after running the tool we got our flag

Thanks for reading the writeup unfortunately we didnt manage to solve more challenges since we are busy on other things but it was a good run and fun one

total solved challenges
