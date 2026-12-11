# CORS Misconfiguration -> PII Leak

- **Source URL:** https://medium.com/@boogsta/cors-misconfiguration-pii-leak-2765ff5b7115?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240105164734/https://medium.com/@boogsta/cors-misconfiguration-pii-leak-2765ff5b7115
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4680 (id 4680)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hello again!

Where have I been the last 3 months? Well firstly trying to not get a duplicate report on bug bounties for a start. But also I’ve been studying for my CySA+ certificate as well as partaking in the TryHackMe AoC 2023 side quests. More on that on the 28th December so stick around ;)

Alrighty onto the bug! So as the title states this was a CORS (Cross-Origin Resource Sharing) misconfiguration on a program that doesn’t want to be named so I’ll try and keep their identity as close to my chest as possible while also providing you with the information. If you want to read up more about CORS misconfigurations please see here

Now navigating to the website, I first did my basic recon on the main page and didn’t really find much but seen we had a login and sign up portal. Nice, can note this for later testing. But first up, lets make an account on the website. After doing the sign-up to the website. I intercepted the traffic nothing really stood out. So I tried to edit my user information and and found a nice request like below

As you can see, this is making a PATCH request and inside of the response we have the header `access-control-allow-origin` and it was showing a value of [https://devportal.redacted.com](https://dev.redacted.com).

We now face two questions:

1. It’s a PATCH request does it accept GET?
2. Are we able to put our own domain inside of the header?

We can do and test this by just editing the request we send over to the web server. Here I used Firefox developer tools but it can also work in Burpsuite too if you wanted to try this kind of bug out yourself. Lets have a look at the request and the response and break it down

In the top section you can see my test account details (don’t worry it is a temporary email address) and in the bottom half we have our developer tools. Underlined in red on our left we have added the header `Origin` and supplied it with the value of [https://test.com](https://test.com)[https://test.com](https://test.com)`access-control-allow-origin` header. Perfect! Now we need to make a valid and working PoC. This can be foud on Github however I’ll also supply the PoC I used below too.

```
<html>
     <body>
         <div id="demo">
            <h1>CORS PoC by Boogsta</h1>
            <h2>Please press below the button below to connect your accont to our service!</h2>
             <button type="button" onclick="cors()">Exploit</button>
         </div>
         <script>
             function cors() {
             var xhr = new XMLHttpRequest();
             xhr.onreadystatechange = function() {
                 if (this.readyState == 4 && this.status == 200) {
                 document.getElementById("demo").innerHTML = alert(this.responseText);
                 }
             };
              xhr.open("GET",
                       "https://devportal.redacted.com/", true);
             xhr.withCredentials = true;
             xhr.send();
             }
         </script>
     </body>
 </html>
```
Where it says [https://devportal.redacted.com](https://devportal.redacted.com)

Now once we press “Exploit” we get the following request

Now we have successfully exploited the CORS bug and from here I reported it, and got a duplicate :( However! It’s the experience that counts and knowing it’s a valid find always should spur you onto the next program or bug.

The impact of this would be that attacker is able to leak the PII (Personal Identifiable Information) from the website. This would not look exactly like my PoC it would be more realistic and believable and also no pop-up too. The attacker would most likely send this data to some sort of server for later use.

This is classed as a P3 find and should always be taken serious especially when it poses threats and risks like what we seen in this write up.

Thanks for reading! Like I said before, I have some more write ups coming for the TryHackMe Side Quests challenges so stay around for that!
