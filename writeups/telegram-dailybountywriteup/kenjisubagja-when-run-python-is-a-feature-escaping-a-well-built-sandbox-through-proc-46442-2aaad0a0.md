# When “Run Python” Is a Feature

- **Source URL:** https://medium.com/@kenjisubagja/when-run-python-is-a-feature-escaping-a-well-built-sandbox-through-proc-46442adb1963
- **Fetched from:** https://medium.com/feed/@kenjisubagja
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15051 (id 15051)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
A SaaS platform let users run Python on its servers by design, and its sandbox was good. It still leaked the production execution role’s cloud credentials, because a neighbouring process in the same PID namespace held them in its environment.

### Running user code is the product, not the bug

The target here was a data platform I’ll call example.com. Users register a script, then call an execute endpoint that runs one of its functions on the server. That is a documented feature, so my first report called it “remote code execution” and I almost dropped it. Code execution that the vendor intends is not a vulnerability.

What made it worth continuing was how carefully the vendor had built the sandbox. Before pushing further I checked what held:

- User code ran as a non-privileged user, apparently in a fresh microVM per invocation.
- The cloud metadata service was blocked, and internal network ranges were unreachable.
- A wrapper stripped privileged variables (service keys, database tokens, cloud access keys) from the child process, and refused to start if static cloud credentials were present. My own environment showed no cloud credentials, only a public anonymous key.
- Cross-tenant access through the normal application API was correctly denied.

That is the right design. If the story ended here, this would be a note about a good sandbox.

### Where the isolation broke

Because the isolation looked deliberate, I kept testing whether it actually held. It did not.

The sandboxed child shared a PID namespace with the process that launched it. From inside user code I could read another process’s /proc/\<pid>/environ, and that sibling still carried the cloud execution-role credentials the wrapper had removed from the child. The stripping worked on the child's own environment, but the secrets were still sitting in a process the child could read.

To prove the credentials were live, I made one read-only identity call (sts:GetCallerIdentity). It returned the production serverless function's execution role. I stopped there:

- I did not list or read any storage bucket.
- I did not touch any other tenant’s data.
- I did not keep the credentials. They were used in-process for that one call and discarded, and the session token was short-lived anyway.

I asked the vendor whether this role is shared across all tenants’ invocations or scoped per request. If it is shared, the finding crosses the tenant boundary into shared infrastructure.

### How low the bar was

Reaching this needed one account that could execute a function. A free trial was enough, with no card. A user invited as a write collaborator on someone else’s workspace could do it too. A read collaborator could not, and neither role could escalate further.

I also noticed that one endpoint accepted a local server path and checked whether the file existed (a missing path returned 404). That looked like a second way into the same environment. I did not pursue it to file contents, so I count it as the same root cause, not a new bug.

### Disclosure

I reported this privately to the vendor, sent a corrected and sharper follow-up once I found the credential exposure, and they awarded a bounty and scheduled the fixes. The vendor asked me to keep their identity out of any write-up, so names, hosts, identifiers and endpoint paths here are changed or generic. This write-up was published only after the fix was confirmed.

### Takeaways for builders

- Stripping secrets from a child’s environment is not isolation if the secrets live in a process the child can read. Give each invocation its own PID namespace, or hide other processes’ /proc entries.
- Keep execution-role credentials out of any process that user code can see. Fetch them outside the sandbox boundary and hand the sandbox nothing.
- Scope credentials per request with a session policy, so a leak exposes one request and not the whole fleet.
- Treat the sandbox as the security boundary and test it from the inside, as an attacker with a free account would.

### Takeaways for hunters

- “Intended behaviour” is where you start, not where you stop. Check whether the intended boundary holds.
- Prove impact with the smallest read-only action. An identity call was enough here.
- Stop there, keep nothing you recovered, and report what you did not touch as clearly as what you did.

#bugbounty #applicationsecurity #cloudsecurity #sandboxing #responsibledisclosure
