# Breaking in Unpardoned.

- **Source URL:** https://medium.com/h7w/breaking-in-unpardoned-02f64d4f412e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906043400/https://medium.com/h7w/breaking-in-unpardoned-02f64d4f412e
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9531 (id 9531)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Breaking in Unpardoned. Mastering Metasploit & Exploit Database #1 {Subnet Chief} | Hacker High School #2

## Greetings, Hacker! Now I am preseting 4-year knowledge of using Metasploit Framework like a pro. So… Knowledge in Pill. Let’s hop to work ASAP!

**BUT WE ARE GOING TO REWORK THIS TOOL FROM 0 TO HERO SO FOCUS, HACKER, GRAB SOME TASTY COFFEE AND BE-PA-TIENT, REMEMBER!**

**Don’t You have motivation?** See My video about exactly performing this attack that I’ll present in speedrun mode: **VIDEO**

LET’S GET TO WORK!

## 1. Debriefing

M*etasploit, enshrouded in fame framework to breaking into, fulfilling Hacker image of breaking into something from the remote. Ohhh… I am exited as fuck. Let’s get this, hope You are feeling this!*

Metasploit is great tool for this. It’s a framework of auxillairy, exploits, post-exploitation tool and everything to break into victim’s machine, of course i understand firewalls and troubles with security, but I am sure it’s able to break into so many device

Once even My Father forgot the password to the NAS (Remote ethernet disk storage), I faster break into using MSF that My Father logged into. That was beautifull. You will to get these kind of memories, Hacker!

S-tier for exploiting which took me 4 years to understand is a connection. ICT guys know that to perform an exploit (whic rely in most cases on injecting code) must have Network connection that I’ll mention later.

That’s why You should study network, how to ping, packet analysys, routing, PORT FORWARDING which is must-have to perform remote exploit out of subnet

Final list of what should We do is:

- **Identify our Target**
- **Check if we are able to connect with the target**
- **Scan ports to identify gate that we wanna to get trough**
- **Get know version and details of ports that we can brake trough**
- **Exploit**
- **Settle in our victim-machine and make ourselve comfortable**

MSF list of debriefing is completed, now move to our msf


## 2 Preparation, Installing and “How To”

Okay,

Get your motor runnin’

Head out on the highway

Lookin’ for adventure

And whatever comes our way


Nah…

Get your machine runnin’

Head out on the root chain

Lookin’ for an exploit

And whatever floods the network.


Boooorn to live and haaaaack….

### №1 Requirements

Better, let’s turn 2 machines on

- **Kali Linux or other Hacking Distrib**
- **Metasploitable (So You won’t affect anyone and anything)**

AND BIG ATTENTION

Requirements for performing exploits are:

- Knowing IP of the victim’s machine
- Knowing Open port’s or the gate to enter
- **AND THE SAME SUBNET OR CONNECTION BETWEEN 2 MACHINES OR PORT FORWARDING**

REMEMBER THIS

**CO-NNEC-TION**

When You are not able to ping or scan the machine You won’t be able to exploit. Gold Advice.

**Both are in the subnet 192.168.74.0/24**

**We can get to work!**

### №2 Installation

Simple… As others

`apt install metasploit-framework -y`
**And update to be able to locate all exploits avaible**

`updatedb`
Done…

### №3 Intelligence before attack

**Okay, let’s run nmap to know exatcly which port is being attacked. We are about to attack metasploit so I’ll be presenting strict topic to just attack this Machine “Metasploitable”**

I descibed whole theory in

Okay, so now… basics of the basics

`nmap -sV -O {IP}`
### What We know:

- IP
- Open ports numbers
- Services running on ports
- Versions of ports with details to find an exploits

**Everything to perform an attack**

### What We know from hacking knowledge:

Profits of studying ICT and some hacking articles, just staying informed and real knowledge is that FTP (File Transmission Protocol) is most vulnerable port that is:

- The easiest to attack
- It’s giving the most possibilites (because ftp is giving possibility to transfer files) so from simple conclusion we know that we are able to have great control

### №4 Running Metasploit

Simple, but other than installation syntax, instead of metasploit-framework

`msfconsole`
## 3. Last Straight Before Attack…

### Okay, we must do some basics. Lets get to know how attack and various breaking into, as it does Movie-Hacker and Lets do some fun!

### №1 Operating in Metasploit

**Metasploit is not CLi program like nmap or other. It’s a Framework. Framework is closing You as a user in a cage, and moving outside normal terminal in other way like ex. inputing like nmap. I think You got Me.**

### №2 Visuals

Nah, without this banner, might be better

`banner`
Better… A litle sens of humor

### №3 Basic Syntax & Basics

Okay, Here are most usefull commands to operate on MSF, remember that this is a framework, the cage that You are locked in, remember.

- **help — Display a list of available commands and their usage.**
- **exit — Quit msfconsole.**
- **clear — Clear the console screen.**
- **search \<keyword> — Search for modules that match the given keyword.**
- **use \<module> — Select and load a specific module to use (e.g., an exploit).**

### **show:**

- **exploits — List all available exploit modules.**
- **payloads — List all available payloads.**
- **auxiliary — List all available auxiliary modules.**
- **encoders — List all available encoders.**
- **nops — List all available NOP generators.**
- **post — List all available post-exploitation modules.**
- **options — Display available options for the currently selected module.**

### What are things mentioned above?

**Good Question!**

**Exploit** — Module that is in most common way a code or other how to say it, stick that You are insering into hole (without any association), so it’s dealing with specific vulnerability (so it’s exploiting a specific version of some program)

**Payloads** — Module that is responsible for generating backdoor and performing connection between Your and Vitctim’s machine.

**Auxiliary** — Module that is actually a tool that is scanning, gathering informations or at the highest performing brute-forces, so anything excetpt breaking into machine

**Encoder** — Module that is like name says, encoding Payload to avoid detecting by antivirus programs, WinDefender, etc.

**NOPS (No-operation instruction)** — Modules that are max 7 in the msf. NOPs are used to pad shellcode or payloads so they align correctly in memory. A NOP sled helps an exploit reliably land the payload in the right spot. They’re kind of like “safe landing zones” for the payload.

**Got It? Study when You have to, try these commands, really, Hacker, We must have time for Hacking!**

### №3.2 Practise on Searching

**Okay, pratice now, We are on the step that We have in blood now how to operate with a Framework, right? We are familliar and tamed with a Framework and know basics, SO**

We are going now to attack this bad guy!


**You can know, Hacker or No, more from ICT knowledge, that FTP port is extraordinary dangerous and it’s giving possibility to destroy whole server by just inserting a few lines of code called “exploit”**

So we have exact Version of port, Yeah… hehe… Let’s do this!

So, using time!


MSF is smart af to set payload that mostly match, BUT

**Payload is on unix, right? So on a peasant logic, when We are working on windows code does not have to change, why? Only stuff that is responsible to create communication soooo……. moment of insecurity… PAYLOAD**

Yeah, I know that it can feel overwhelming, but here is NnFace to translate this into strict language, and there is Your patience and discipline to learn it


**We have our thing, after msf famework-mate We can see that there is “exploit” and red field with selected exploit, We are now in exploit field, now time for configuring it! We are near!**

*So head out to our configuration!*

### №4 Setting up our special delivery

WE MUST PROVIDE SOME OPTIONS

**Now 2'nd step: Setting Option**

- **set \<option> \<value>** — Globally set a value for an option (used across multiple modules).
- **back** — Exit the current module and return to the main prompt.
- **info** — Show detailed information about the currently selected module.

And let’s look at the previous point!

Some commands are exceptions are they are working same in red field (selected exploit) as in grey field (msf framework)

### №4.2 Practise on setting up our special delivery

See these options!


### show:

- **options — Display available options for the currently selected module.**

`show options`
Boom, required are:

- rport (which is by default 21 (ftp port))
- rhosts

So, we need to set rhost (remote host (IP of Our taget). We know exactly IP so let’s provide it

`set RHOSTS 192.168.120.128`
Set, and now let’s check this guy!

- **\*PRO TIP №1\*** Typos are not a mistake, when I’ll write RHOST instead of RHOSTS then nothing bad will happen
- **\* PRO TIP №2\*** You can just write:

`options`
**Simple, Our gun is loaded**

ITS TIME FOR AN EXPLOIT!

### №5 Attacking/Exploiting

We have 2 options

- **run — Starting selected AUXILLARY OR OTHER TOOL**
- **exploit — Starting only EXPLOIT**

Do not mess these commands, I’ve learnt that these 2 commands should not be messed

So….

### №5.2 Practise on Attacking/Exploiting

**Ahhhh, We are making boom, boom on the victim’s machine…**

1/3


2/3


3/3. Machine has been taken over!


Congrats, Hacker!

### №5.3 In case of undelivered exploit

### **№1**

- **Check if You have connection to the target (terminal -> ping 192.168.120.128)**
- **Check if exploit is related to the right version of the port (vsftpd 2.3.4)**
- **Check if payload is correct (Unix payload)**
- **Check if payload has good options (Rport 21/Rhost 192.168.120.128)**

### №2

**If №1 failed, see №1**

**Really in case of metasploitable there is no reason why it should not work, but do not be afraid, If You want, feel free to e-mail me (nnface@proton.me), or in the comment section, I will not leave You alone, Hacker.**

### №6 Operating on Exploits/Payloads & Other Modules

- **jobs** — List all running background jobs (e.g., listeners).
- **sessions** — Show all active sessions (e.g., Meterpreter or shell sessions).
- **sessions -i \<id>** — Interact with a specific session by its ID.
- **kill \<job\_id>** — Stop a running background job by its ID.

### №6.2 Practise on Operating on Exploits/Payloads & Other Modules

Congrats, You’ve hacked Your first machine…


**BUT DO NOT DARE TO ESCAPE YET! YOU WILL NOT REGRET THIS!**

These four command are for operating with infected machine, Metasploit is so great tool, that it does give You opportunity to operate on and manage infected machines! See this one!

**Infected machine can be operated through default language on the machine, so in case of linux bash (ex. ls to list directories), in windows batch (ex. dir to list directories)**

But there are a few magic commands that can be exectued anyways. One of them is

`help`
**Okay, so here are our commands, that we can execute to manage our zombie.**

Firstly let’s say You are tired, wanna go sleep etc. Let’s background our machine, and come back later, **but this works only when You won’t power off machine**

`background`
Okay, now let’s see which sessions are active

`sessions`
Great, now let’s get on our freezed session with -k \[index of session\]

`sessions -i 1`
We’re back

Now let’s one more time background id, we are done on this one

`background`
And let’s turn it off, we hacked, done some good things, let’s escape

`sessions -k 1`
And one more time list sessions, to see if We actually did exit our session

`sessions`
GREAT! No active session is avaible, We weren’t there!

### Shortly about privacy

We were doing most peasant-logic attack, In normal case to stay undetected Hacker must do some basic steps like clearing logs, using proxy servers, deleting footprints etc. But when You want, I will also make a story about this and masking Your steps. Feel free to let Me know!

## 4. The Two Great Commandments:

### First Commandment: Do not be afraid of down curse of hacking

**Dear Hacker, Failure especially in using as complicated stuff as msfconsole is something natural,** not exactly when using metasploitable or other vulnerable machine, with all firewalls off, but in real life, When You are attacking (legally) some machine like Windows 11… Good luck, have fun. Start from something lower to not demotivate or overmotivate Yourself, My begginning also felt like a unfunny joke, so really, all come with time, armor Yourself in patient, and You will thank Yourself, I promise. Amen.

### Second Commandment: No Article/Video is going to translate the knowledge from experience

Dear Hacker, You have basic knowledge and proof of work, You have know all stuff that is required to work, so My commandment: **Run Your msf as soon as possible, run the machine to attack and get Yourself experienced,** to look at this article as something Your memory and knowledge can learn, I am not sure if You got this, Learning is one, Expieriencing this is more important, so I wish You best luck!

**When You want You can write anywhere this quote:**

**“No theory will equal pratice, which is priceless when it comes to hard-gathered knowledge by Your work” -NnFace:\***


## Worth Reading Outro:

Hacker, You have already everything to attack Your local machine, get on knees this Metasploitable, and evolve… evolve to more, next article will be about pivoting, so from one computer to second, second to third etc… Be ready for this! And also I can make about masking when attacking, feel free to let Me know!

**HACKING FOR PASSION AND ETHICAL PURPOSES ONLY, DO NOT HARM OTHERS!**

**May God Bless You, Hacker❤️🙏**

**Take Care! I wish You Your best shot! 🤍**

**-NnFace:\***

‐ — — — — — — — — — — — — — —

**SPECIAL ANNOUNCEMENT AND ACKNOWLDGEMENTS:**

**If You Liked It and You wanna support and catch Me on YT:**

**I’ll be Your debtor ❤**

**And Shoutout To the Team That I Participate In: T3CH❤**
