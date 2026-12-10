# 0 day in NOTHING’s OEM #vuln 1

- **Source URL:** https://medium.com/@lakshyajuneja925/0-day-in-nothings-oem-vuln-1-3f25d7cd22ac
- **Fetched from:** https://medium.com/feed/@lakshyajuneja925
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
I submitted multiple 0 day vulnerabilities to nothing’s bug bounty program. I will be going through one of them in detail in this one.

**Vulnerability:**

Unprotected exported BroadcastReceiver (AlarmReceiver) processes privileged todo/event actions (TODO\_Delete, TODO\_Mark\_Done, Convert\_to\_Todo, Convert\_to\_Event) from any app, with an attacker-supplied record \_id and no authorization check.

**Affected version:** 

Nothing essential space, com.nothing.ntessentialspace ≤ v2.2.0

**CVSS score :**

6.9 (Medium)

CVSS:4.0/AV:L/AC:L/AT:N/PR:N/UI:N/VC:N/VI:H/VA:N/SC:N/SI:N/SA:N

**Description:**

Any unprivileged app (or anything with ADB) can **silently delete, complete, or convert the user’s todos and calendar events**, with no interaction and no permission. Because ids are sequential, an attacker can iterate \_id = 1..N to destroy the user’s entire task/event list — an integrity and data-loss impact on the app’s core function.

**How did i find it:** 

The first thing that most people (me included) always check is the manifest file. (AndroidManifest.xml). After analysing the file I found the AlarmReceiver which was exported without any permission, additionally the intent filters seemed like sensitive actions like deleting something, marking something as done, etc. Mostly I focussed on the deletion part as that was the most interesting start for me.

After this its all taint analysis, once you know how to reach the receiver, you need to figure out how this is propogated and where does it finally gets executed. So the three things that are important for me in taint analysis is the source , propagation, and the sink.

I inspected the implementation of the receiver (the onReceive() function , thats where the logic for receiving the incoming broadcast lies ) and got to know that it just calls another function ( basically launches a coroutine ). So that became my next hop.

Now inside this function I wanted to know how the incoming intents are handled and what happens when the TO\_DO Delete is passed.

This I got inside the implementation of invokeSuspend() object inside the the C6327a class.

If we look closely, the if condition is when there is a refresh, otherwise the else block is called. So our delete action will go to the else block.

Now if we closely look, the intent is passed in the m11900D method, on double clicking in jadx, this will lead you to the pl3 class. Now from here it can become a bit complex to find out the exact link, so you can just search for strings that usually the methods implement to perform an action. One such pattern is the “setAction()” function. So inside the pl3 class i looked for setAction and got only 1 result.

So now what is happening here: the action will be performed when an extra string will be provided (as shown by intent.putExtra() function ). The last step is just to figure out which key should be used to pass this extra string, just double click on “COLUMN\_ID” and this will reveal the extra string that should be passed as the key ( \_id, as shown in the following image )

Now finally we need to validate this. 

So from all that we know now, use adb’s to create a broadcast as shown:

adb -d shell am broadcast -n com.nothing.ntessentialspace/.data.work.AlarmReceiver \

-a com.nothing.ntessentialspace.action.TODO\_Mark\_Done --el \_id 1

**How did i know that \_id that has to be passed will be 1 ?**

I didnt know this. It was just an assumption that my ai made when i gave it the chain and asked it to find what can be passed. I followed that assumption and bruteforced the \_id incrementally. The logic behind this was the convention that android basically uses. A rooted device can be used to confirm the schema that is defined (most prolly) in the /data/data/\<package>/databases folder inside the rooted android device.

Now when I put id as 7, i saw the task getting deleted from the essential space app, (the previous 6 tasks i must have defined before and deleted already , so since the \_id is AutoIncrement it worked for the value 8).

This confirmed the findings, additionally a test apk can be made to send the broadcast and the results can be observed as well, if we want a more realistic scenario, but adb is usually enough in case of broadcast receivers so I didnt do it.

**How much did I make :**

I made 0 $ , nothing silently patched the vulnerabilities that i submitted and didn’t even acknowledge me. They even stooped as low as updating multiple versions of the single app when I released the vulnerabilities. That is why just in 18 days, they released v2.2.4 from v2.2.0

I have more vulnerabilities that I have not submitted yet, they arent fixed. But they wont reply. 

If you like this and wanna call out nothing, you can post this on your X and tag nothing.

But anyways I hope this blog helps people understand android security and specifically the broadcast receivers, and how to test them.

Thanks ! This is my first blog , but I will write more, let me know if you guys liked it.
