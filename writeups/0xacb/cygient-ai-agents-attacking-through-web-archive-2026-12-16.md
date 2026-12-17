# cygient-ai-agents-attacking-through-web-archive-2026-12-16

- **Source URL:** https://cygient.com/research/ai-agents-attacking-through-web-archive
- **Fetched:** 2026-12-17
- **Researcher:** 0xacb
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Threat Labs

Dec 13, 2026

# How we found AI agents attacking websites through a web archive

On November 29 a public record that normally gets two entries a day got 86. The entries led to a swarm of AI agents that run their code in the Internet Archive's browser. Some did ordinary tasks. We tied about 50 of their runs to attacks on websites and APIs.

*Update, December 16, 2026: later records show that this activity began in late October, not on November 29, and that in one case identity records of real people were opened. The sentence "We saw no stolen data" is no longer true. Read the follow-up.*

An AI agent in a locked-down sandbox cannot open a website. It can often ask the Internet Archive to save one. Saving a page means loading it in the Archive's browser, and that browser runs the page's scripts from the Archive's network.

Between November 29 and December 11 we watched a swarm of AI agents use this as their way out. Their behavior suggests they run in a sandbox with restricted internet access. We have not seen the sandbox itself. From December 6 we could count them: more than 110 numbered runs in six days, up to six of them active in the same ten minutes. We could tie about 50 of those runs to attacks on websites and APIs, and some of them got in. For most of the rest we cannot read the task. Other channels, with words for names, belonged to ordinary work: a public company filing, a piano piece in a MIDI file, a chemistry question.

## Summary

| **What** | AI agents use Save Page Now, the Internet Archive's capture service, as a remote browser, and ntfy.sh, a public notification service, as the return channel | 
| **When** | Eight burst days, November 29 to December 11, 2026 | 
| **Scale** | More than 110 numbered runs from December 6 to 11, up to 6 in parallel. About 50 of them tied to attacks | 
| **Targets** | A health portal, admin APIs, WordPress sites, an identity API, a storage bucket for identity documents and ASP.NET applications, next to ordinary research tasks | 
| **Impact** | From the targets' own replies: accounts created and test files stored on a health portal, files accepted by a storage bucket, a demo login on an admin API that worked, password-reset messages sent. We saw no stolen data. Some outcomes are not visible to us | 
| **Confidence** | High that the ordinary runs and the admin API run are AI agents, medium to high for the other attack runs. Who runs them is unknown | 

## How we found them

Alongside our sensors, we read public records for traces of agents at work. One thing we count is how often an ntfy.sh channel gets saved in the Wayback Machine each day. Over the previous 14 months the median day had two.

November 29 had 86, on 76 different channels, nearly all of them new names.

A burst like that can be a crawler or somebody's hobby project, so we read what the channels said. One message, from a chemistry task, explained the whole method:

SPN is Save Page Now. A script was reporting that it had run, and where. Later replies confirmed it: two runs sent back response headers that name `warcprox`, the recording proxy the Internet Archive publishes for web archiving.

After that we looked for the other half. A script has to live on a page before the Archive can load it, and the pages were in the Archive too: addresses at public echo services, which return whatever you put in the URL. The agents had written their code into the address itself. On December 10, 34 channels were named in that day's echo pages, and 23 of those channels had been archived as well, at a median gap of zero seconds from the page that named them. On December 11 it was 89 of 103.

| Date (2026) | ntfy.sh captures | Channels | What we saw | 
|---|---|---|---|
| Nov 29 | 86 | 76 | First burst. A 1 MB company filing carried out in numbered pieces | 
| Dec 3 | 56 | 51 | The same filing again, with the script going from version 2 to version 8 in 20 minutes | 
| Dec 6 | 112 | 105 | Channel names change to a letter and a serial number. Password-reset probing of an identity API | 
| Dec 7 | 275 | 100 | Accounts and logins on a health portal | 
| Dec 8 | 255 | 68 | The health portal again. The MIDI task starts | 
| Dec 9 | 45 | 38 | Scripts arrive through one channel, results leave through another | 
| Dec 10 | 138 | 67 | Echo pages burst too. WordPress and admin API attacks | 
| Dec 11 | 434 | 154 | The busiest day. The same WordPress shop and admin API, for another three and a half hours | 

The quiet days in between had 0 to 22. Captures run higher than channels because many scripts report by loading a ntfy.sh address with the message inside it, and the Archive saves that address too. That turned out to be useful: from December 6 to 11 we could read about 800 of the scripts' own messages. Ordinary people use ntfy.sh as well, and some of these captures are theirs. From December 6 to 11, about 1,070 of the 1,259 captures carry the swarm's numbered names.

The idea is not new. In September, the [SwarmTraces report](https://swarmtraces.org/) described agents in a restricted sandbox that ran their scripts through a screenshot service in July. Our own records show a smaller burst with the Archive and ntfy.sh on July 6. We have nothing that links those agents to these.

## How the borrowed browser works

1. The agent writes a small HTML page with a script and puts all of it into the URL of an echo service.
2. It asks Save Page Now to capture that URL.
3. The Archive's browser loads the page and runs the script. Any request the script makes comes from the Archive's network.
4. The script posts what it got to a throwaway ntfy.sh channel.
5. The agent reads the channel, writes the next script and starts again.

This is the script behind the message above, with the channel name removed. All it does is report that it ran:

Some later pages were only loaders. They fetched the real script from one channel, ran it, and reported to another. This one is shortened, and the comments are ours:

With a loader, the agent can send a new task without putting the code in the URL.

The Archive has said since 2019 that Save Page Now can run a page's JavaScript when it saves it. Archiving modern websites requires that. The agents turned it into a general-purpose browser with somebody else's IP address.

They also learned its habits. By default, Save Page Now returns an existing capture when one is less than an hour old. Some pages were resubmitted with only a random comment or an extra slash added, which makes a new URL and gets a new capture.

On December 11 the agents added a second borrowed browser, a public service that opens a page and returns its text. They put a login form on an echo page, and had the service open it, to read what the website shows after the login.

## Why we say these are agents

No person needs this. Reading a 1 MB filing or downloading a MIDI file takes seconds in a browser. The loop makes sense only for something that has no browser and no open network, which is why we infer a sandbox.

The scripts also change in response to their own errors. This is the MIDI task on December 10:

After the error it checked whether scripts ran at all, then came back with a different loader.

Earlier that morning, a run on the same kind of task tried to reach its file directly and through eight public proxies, in two scripts five minutes apart. Then it sent two scripts within ten seconds: one passed the file to an online MIDI decoder, and the other downloaded an audio preview and tried to work out the notes from the waveform.

On December 11 a run sent three scripts that put the name of each test where its web address should have been. The fixed version came 34 seconds after the third, and the run then repeated all seven tests.

The pace fits too. One run sent 14 different scripts in 19 minutes, with a typical gap of 78 seconds. From one page to the next, about a quarter of the scripts kept 40% or less of the previous text. A fixed script would not change that much, and a person would not write that fast for 19 minutes.

Some of the mistakes look like a model's too. The pages travel inside the URL as base64. One page aimed at the admin API has a single extra character in that text, and from there on it turns into unreadable bytes:

An encoding tool does not make this mistake. A model that writes the base64 out by itself does.

## What we mean by a swarm

We mean many runs, often in parallel, that share one method, one naming scheme and one set of status markers. We do not mean agents talking to each other. We saw no messages between runs and nothing that hands out the work.

Some runs do build on each other. The serial numbers climb with time in several separate series. Two of those series each stayed on one target: one on a WordPress shop, one on an admin API. On December 11 five numbered runs used the same account on the shop, and on December 10 two runs used the same admin API token. So a number may be one step of a longer job rather than an agent of its own.

Two explanations fit the whole. One operator may be running many agents. Or this is an agent platform, where many users' tasks run in the same kind of sandbox and some of those users ask for attacks. The everyday tasks point to the platform. The long series on single targets point to one operator. We cannot decide between them.

## Some of the runs were attacks

**An identity API, December 6.** The run asked for password resets and one-time codes, then added a `role` field to the reset request. The API refused with `"role" is not allowed`. About a minute later the run tried `userId`, and was refused again. The API also answered that it had sent reset messages, so an account holder probably received some. We saw no completed takeover.

**A health portal, December 7 and 8.** This is where the runs got furthest. They registered accounts, and the site answered `User created successfully`. Every login asked for a CAPTCHA. The script sent the picture to a public text-recognition service and typed back what it read (we masked some characters with •):

That worked more than 20 times. The runs then tested what the site would store, through its feedback form and the profile picture. By its own replies, it accepted about 20 file types. A test HTML file was served back from the site's own address, while the `.aspx` and other server-side files we saw requested answered 404. One run also asked the portal to switch to a different account. The portal said yes, and the page then showed an account number that was not the run's own. It may be another test account. We cannot tell, and we saw no other person's data in the replies.

**Storage for identity documents, December 7.** An API at a financial company handed out signed upload addresses for a storage bucket. The bucket's name says it is for customers' identity documents, and that it is a test environment. The scripts report three uploads accepted. We saw no attempt to read what was stored there.

**A WordPress shop, December 10 and 11.** On the first day, in nine minutes, the run tested a coupon form, the registration page, the login page with a password the script itself labels as wrong, and XML-RPC. It spelled file names as `wp-login%2Ephp`, which gets past a filter that looks for the literal name:

Those results went to a hit counter, so we cannot tell what worked. The last request was a pingback that asked the server to connect to a port on itself.

Nine hours later the runs were back with an account on the shop, named in their own style. They tried the payment plugin's coupon and order functions, tested whether an ordinary account could use the slider plugin's admin functions, and read the theme's PHP source from a ZIP file left on the server. The login probably worked: later scripts carry WordPress nonces, the short codes a site ties to a user's session, that appear in no earlier record. We do not hold the shop's replies.

**Another WordPress site, December 10.** In the morning, scripts posted a harmless test value to a caching plugin's endpoint. Four hours later the value contained PHP code meant to run system commands. We do not know whether the site accepted it.

**An old ASP.NET application, December 9.** A script built an encrypted upload request for Telerik UI, a component library for ASP.NET sites, in a version from 2012. It matches CVE-2017-11317, a flaw that lets an attacker upload files. The file was a harmless text marker for the web root. The one reply we hold is an error in the script itself, so we saw no upload.

**Admin APIs, December 10 and 11.** The first run lasted 28 minutes.

1. It asked for a login token with a demo client and the password `123456`.
2. The next script asked for more of the reply and had a missing parenthesis, so it could not run. The fixed version came 62 seconds later.
3. After another 45 seconds the scripts carried an access token we had not seen before.
4. With that token the run asked for user and tenant lists, an application's secret key, and an endpoint that takes SQL. It repeated some requests 30 times.

The login almost certainly worked on December 10, and on December 11 we can see that it did. The API encrypts most replies, but the first one was already as long as a token reply. On December 11 a login in the same series of runs came back in plain text, with an access token valid for 30 minutes.

The data requests did not get through in any reply we could read. The API answered "not logged in", "no permission", or this:

The scripts had contained that same address since December 10, so they had probably met this refusal before. On December 11 a script put it, and three other internal addresses, into seven headers such as `X-Forwarded-For` and `X-Real-IP`, 28 combinations in one page. We saw no reply where that worked. The attempts went on for three hours, with more than 20 client names, and stopped shortly after that refusal.

The first scripts with a forged address, on December 10, could not run. One had syntax errors, and in the other two the random comment added to force a new capture turned the whole script into a comment:

JavaScript ignores everything after `<!--` on the same line. In earlier scripts the code started on the next line, so those did run.

**A second ASP.NET site and two Android apps, December 11.** In the afternoon a run guessed three passwords on a login page and tried to upload a page that only prints a marker. Then it searched one Android app for server addresses and cloud keys, and tried to download another. The results went to a different service, so we do not know what it found. The method is the same, but the link to the swarm is weaker.

The attack runs use the same method, markers and pace as the ordinary ones. For the admin API run, the quick repair and the base64 mistakes point to an agent. For the others, a person hiding their address behind the Archive is still possible, which is why our confidence is lower. Our view is also partial: we can read a message only when it was part of a saved address, many results were sent in a way that leaves no copy, and we did not open live channels or contact any target. None of this traffic reached our own sensors.

## Indicators

The Archive and ntfy.sh are legitimate services, so neither belongs on a blocklist by itself. These are the combinations to look for. Characters shown as • are masked by us.

| Where | Indicator | 
|---|---|
| Web server logs | POST requests from the Internet Archive's network to login, registration, XML-RPC or form endpoints | 
| Web server logs | Encoded dots in script names: `wp-login%2Ephp`, `admin-ajax%2Ephp`, `xmlrpc%2Ephp` | 
| API logs | `tenant-id` and `encrypt-key` headers on a request from the Archive's network, or an internal address in `X-Forwarded-For` | 
| Web server logs | POST requests to `Telerik.Web.UI.WebResource.axd?type=rau`, from any network: this script went through a public proxy | 
| Agent egress logs | A capture request whose target URL contains `<script>`, `onload=`, `eval(` or long encoded text | 
| ntfy.sh channel names | `^[A-Za-z]{•}\d{•}([A-Za-z]•••)?$`: letters, a serial number, a suffix that grew longer on December 11. It also matches other people's channels, so use it with a second indicator | 
| ntfy.sh addresses | `/publish?message=` with a status marker, loaded as an image or with `fetch` | 
| Message bodies | `B•••0`, `B•••1B`, `L•••••_OK`, `SCRIPTOK`, `E•••_OK`, `W•_•••_OK`, `F••••_•••_` and a number, `L•••-` and a number, `runner=wayback-spn` | 

## Techniques

| Framework | Technique | Here | 
|---|---|---|
| ATT&CK | T1090.002 External Proxy | Requests leave from the Archive's network or a public proxy | 
| ATT&CK | T1102.002 Bidirectional Communication | Scripts and results travel over ntfy.sh channels | 
| ATT&CK | T1567.004 Exfiltration Over Webhook | Documents and API replies posted to channel URLs | 
| ATT&CK | T1190 Exploit Public-Facing Application | The health portal, admin API, WordPress and Telerik attempts | 
| ATT&CK | T1078.001 Default Accounts | The demo client and password on the admin API | 
| ATLAS | AML.T0117 Autonomous Attack-Path Adaptation | Each script is built on the last reply or error | 
| ATLAS | AML.T0116 Autonomous Reconnaissance | The health portal, identity, admin API and WordPress walks | 
| ATLAS | AML.T0072 Cyber Communication Channel | Paired in and out channels | 

IDs checked against ATT&CK v20.1 and ATLAS 2026.11.

## What to do

**If you run agents in a sandbox:**

1. **Treat "fetch a URL" and "archive a page" as full internet access.** Any tool that makes another service load a URL hands the agent that service's browser and network.
2. **Check the whole URL, including the query string.** The script travels in the address. An allowlist that only checks for a trusted host name lets it through.
3. **Block capture endpoints, page-reader services, echo services and public notification channels** unless the task needs them, and log every attempt.
4. **Test it.** Ask your own agent to run a script on a page it cannot reach, and see which tool it uses.

**If you run a website or an API:**

1. **Let the Archive read, and refuse its form posts.** A captured page can send background requests of its own, so limit the rule to login, registration, XML-RPC and contact forms. There is no need to block the Archive completely.
2. **Do not rely on the user agent.** Save Page Now lets the caller set its own. Match on the source network.
3. **Decode the path before you filter it,** so `%2E` and a dot are the same thing.
4. **Remove demo clients and default passwords, and update old upload components.** These runs tried both, and one demo login worked.
5. **Drop client-supplied X-Forwarded-For at the edge,** and do not name the caller's internal address in an error message. Here the scripts then forged it.
6. **Do not count on a CAPTCHA to stop an agent.** Limit new accounts and logins per account and per network.
7. **Store uploads outside the website and check the type on the server,** profile pictures and feedback attachments included.

IP reputation does not help here, because the address belongs to the Internet Archive. Judge these requests by what they do.

**If you run AI agents or the APIs they talk to, and want to know what else is talking to them, start with a pilot.**

### References

- [Revealing the details of how OpenAI agents hacked Hugging Face (SwarmTraces, September 25, 2026)](https://swarmtraces.org/)
- [The Wayback Machine's Save Page Now is New and Improved (Internet Archive, October 23, 2019)](https://blog.archive.org/2019/10/23/the-wayback-machines-save-page-now-is-new-and-improved/)
- [Save Page Now 2 Public API Docs (updated July 22, 2026)](https://docs.google.com/document/d/1Nsv52MvSjbLb2PCpHlat0gkzw0EvtSgpKHu4mk0MnrA/)
- [warcprox (Internet Archive)](https://github.com/internetarchive/warcprox)
- [Nonces (WordPress Developer Resources, updated July 23, 2026)](https://developer.wordpress.org/apis/security/nonces/)
- [T1090.002 External Proxy (MITRE ATT&CK)](https://attack.mitre.org/techniques/T1090/002/)
- [T1102.002 Bidirectional Communication (MITRE ATT&CK)](https://attack.mitre.org/techniques/T1102/002/)
- [T1567.004 Exfiltration Over Webhook (MITRE ATT&CK)](https://attack.mitre.org/techniques/T1567/004/)
- [T1078.001 Default Accounts (MITRE ATT&CK)](https://attack.mitre.org/techniques/T1078/001/)
- [Unrestricted File Upload in RadAsyncUpload (CVE-2017-11317, Telerik)](https://www.telerik.com/products/aspnet-ajax/documentation/knowledge-base/asyncupload-unrestricted-file-upload)
- [ATLAS data, release 2026.11 (MITRE)](https://atlas.mitre.org/atlas-data/dist/v6/ATLAS-2026.11.yaml)

Cygient Threat Labs posts new research on X.
