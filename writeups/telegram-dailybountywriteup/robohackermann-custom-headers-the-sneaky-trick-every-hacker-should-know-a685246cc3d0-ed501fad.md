# Custom Headers

- **Source URL:** https://medium.com/@RoBoHackermann/custom-headers-the-sneaky-trick-every-hacker-should-know-a685246cc3d0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260712002409/https://medium.com/@RoBoHackermann/custom-headers-the-sneaky-trick-every-hacker-should-know-a685246cc3d0
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9336 (id 9336)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Custom Headers: The Sneaky Trick Every Hacker Should Know

**Hey everyone!** 👋

I’ve started this Medium blog to share knowledge and give back to the cybersecurity community. This time, I’m tackling something you’ve likely seen in bug bounty programs or client pentesting rules: **custom headers**.

Many organizations use custom headers to filter traffic, ensuring only authorized testers (like you!) can probe their systems — keeping real attackers out by blocking their access as per their firewall rules. Whether you’re hacking for bounties or pentesting, knowing how to add these headers is a must. Let’s break it down! 🔍💡

As you can see in the above image, I have picked rules of one of the organizations on bug bounty platform, objective being to differentiate traffic to make sure you don’t get blocked while testing the target. So the requirement is that the request should contain the following header in each and every request which you make to the target:

`Custom-Header-Name: Custom-Header-Value`
## Adding custom headers using Burp Suite

Whether you’re new to bug bounties or pentesting, adding custom headers is a must-have skill. And guess what? I’ll show you how simple it can be. Let’s jump straight into the most popular tool for hackers — **Burp Suite** — and get this done in minutes. 🚀

**Step 1** — Open burp suite and go to the proxy settings

**Step 2** — In the proxy settings, click on “Sessions” tab on the right hand side. In **Session handling rules** click on **Add.**

**Step 3** — A session handling rule editor pop up will open. In the **Details** tab, edit the rule description as per your requirement, I have mentioned “custom header” as a simple description. In the **Rules actions** section, click on the **Add** button.

**Step 4** — Once you click on Add, observe a drop down box will appear, select **Set a specific header value.**

**Step 5** — A **Session handling action editor- Custom Header** pop up will appear. Set the name of the header and value of the header. Select **Add if not present** checkbox. Once set, click on OK

**Step 6** — Now, once you click on OK, you will be back at **Session handling rule editor** popup and you will observe that our rule action is set up and enabled as well. Now, you need to define scope where this rule will apply. Click on the **Scope** tab.

**Step 7** — This is where things get interesting, Firstly, you have to select which tools of burp suite (repeater, proxy, target, scanner …) should this rule apply to. Secondly, you need to define **URL Scope.** I would suggest that to test it out, select all the **Tools Scope (**select all including proxy and extender**)** and for the URL scope, let’s define the options first:

**a. Include all URLs** — This means that all the traffic that is passing through burp suite, the custom header will be added. This includes the website you are testing, the trackers associated with it and any third party requests as well, all will be appending our custom header.

**b. Use suite scope \[defined in the target tab\]** — The target tab of burp suite comes in hand to define the scope while testing applications as well as to launch automated passive or active scans. This options mean that in case you have added certain domain to scope in the target tab of the burp suite, the rule will apply to only those domains.

**c. Use custom scope** — Now, this is the one which we are looking for. The other two options are easy to understand as well, but this is where you can define scope properly and also help you understand burp suite better. Here, you have option to include or exclude from scope. Click on **Add** on include scope, I am testing using a vulnerable website and then select **Include subdomains** and then click on OK.

**Step 8** — Now, scope tab would look something like this. Click on OK.

**Step 9** — Once you click on OK, you will see the session handling rule all set up. It’s time to test the configurations you have set and to know if all our efforts are worthwhile or gone in vain. Click on **Open Session Tracker**.

**Step 10** — Open the browser which is configured with burp suite. I have opened the chromium browser which comes with burp suite \[You can also use by clicking on **Open browser** in the proxy tab of burp suite\]. Reload the page and observe the session tracker.

First of all, it is **Applying rule: custom header**, as you can see in the request, the custom header is not yet added. Second of all, when you click on Set header **\[header-name: header-value\],** observe that the custom header is added to the request. Now, click on Issued request, this is where you will observe that the custom header is added, the request is sent and you will see a response.

Now, to showcase this in other tools of burp suite i.e. repeater. Capture the request of the page in burp suite and send it to the repeater. Once you click on the send button, the custom header automatically gets appended to the request.

## Adding custom headers using command line interface tools

You are going to use burp suite majority of the times. But with automation and tools, you also rely on command line tools. I am also going to demonstrate how to add custom header in case you are going to use a CLI tool.

In this case, I will showcase using one of the directory fuzzing tools known as gobuster.

If you take a look at the help option of gobuster. You will observe parameters you can add to use custom headers.

Now, let’s see how to add custom header to the command:

`gobuster dir -u http://testphp.vulnweb.com/ -w /usr/share/wordlists/dirb/big.txt -H 'X-User: RoBoHackermann'`
There are various other tools which have the option to add custom headers.

In case you are not able to find it in the help mode, you can look into the **Show advanced help message** option in the help menu.


Let’s see some tools which offer custom header options which you might have come across by now.

See how simple that was? 🔥 Whether you’re team Burp Suite or a CLI wizard, adding custom headers is just a few clicks (or keystrokes) away. No more excuses — go smash those testing requirements like a pro.

Now go break things (ethically, of course) 🕵️💸 #HappyHunting
