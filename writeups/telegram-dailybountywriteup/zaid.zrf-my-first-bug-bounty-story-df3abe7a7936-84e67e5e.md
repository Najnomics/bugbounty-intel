# My First Bug Bounty Story

- **Source URL:** https://medium.com/@zaid.zrf/my-first-bug-bounty-story-df3abe7a7936?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905091011/https://medium.com/@zaid.zrf/my-first-bug-bounty-story-df3abe7a7936
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10121 (id 10121)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My First Bug Bounty Story

Hello Friend,

So I was hunting on this BBP lets call it Target.com

I found that they had a Github Repo listed as an inscope asset.

The good thing was that although the BBP was a year old, the Source Code asset had only recently been added to the scope, meaning there was a high chance other researchers had missed or overlooked it.

### The RECON

I needed a tool to automate hunting on Github Source Code.

There were 2 tools I came across:

- Trufflehog

- Gitleaks

Now the advantage Trufflehog has over Gitleaks is that you don’t have to clone the repo and can directly test it with the Github URL.

`trufflehog git https://github.com/target/repo.git`
But trufflehog gives a lot of False Positives, which can get frustrating.

You can also add the only-verified option to get tested and verified results.

`trufflehog git https://github.com/target/repo.git --only-verified`
Unfortunately no valid results were found here.

Now I used Gitleaks tool. The additional step with this tool is that you have to clone the repository and run the Gitleaks command inside that repo.

```
git clone https://github.com/target/repo.git #Clone The Repo
cd repo # Navigate to the directory
gitleaks detect -v --source . --report-format json --report-path report.json
```
This command scans the current directory for secrets using Gitleaks, prints verbose output to the terminal, and saves the results in JSON format.

Now I ran these manually for several repositories that were in scope. 

( I know I could have automated this )

There were a lot of results and the output was of this format.

```
Finding:     "api_token": "[redacted]"
Secret:      [redacted]
RuleID:      generic-api-key
Entropy:     3.910677
File:        crowdin.yml
Line:        3
Commit:      7a[redacted]29
Author:      user-name
Email:       user-email
Date:        2023-08-24T18:10:46Z
Fingerprint: 7a[redacted]29:crowdin.yml:generic-api-key:3
```
As you can see Gitleaks has a better way of showing things.

Now I had to manually verify and remove false positives.

If you find file names that have words like: **test**, **example**, **spec** then the secret found by the tool is mostly likely a placeholder value.

### The Interesting Part

Now I came across two such finds that said Alchemy API Key. I decided to test them one by one.

I simply sent a curl request with POST method to verify whether the api-key works and could be used to query the blockchain without authorization.

```
curl -X POST https://opt-mainnet.g.alchemy.com/v2/[redacted-api-key1] \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_blockNumber","params":[]}'
```
And I got this response message :(

`App is inactive. Please create a new app or contact support at https://dashboard.alchemy.com/support`
This means the key had either expired or someone had reported this and they rotated the key. Hoping for the first scenario, I tested the second key that I had found.

And using the same curl command with the \[redacted-api-key2\]

I got this response!

`{"jsonrpc":"2.0","id":1,"result":"0x8a####6"}`
This shows that the key works and could be exploited to query the blockchain without authorization! Anyone could use the key to send RPC requests to the Optimism mainnet via Alchemy, no authentication required.

### The Report

Now I just had to report this issue to the BBP Team. 

I created a detailed report and also included the PoC.

Note that if you are reporting bugs that are of hardcoded credentials, you need to prove impact or demonstrate a valid PoC rather than simply mentioning the presence of values. 

Your report will be closed as informative if you don’t.

The report was resolved by the team within 7 days and I got a Bounty of $100 for this finding. The low payout was due to the fact that it only affected the testing blockchain.

Nevertheless this was both my first valid find and my first bounty :)

https://hackerone.com/chadzaid

I hope this could be of some value to you. Goodluck with your BB Journey!
