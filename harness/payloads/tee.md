# Payloads — tee

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. 🌉 Allbridge CCTP Router Drained for $191K via Forged Circle Message
- Source: `telegram writeups (verbatim excerpts)`

```
function receiveCctpMessage(bytes calldata message, bytes calldata attestation) external {
    require(message.length >= 408, "Message too short");
    uint32 sourceDomain = uint32(bytes4(message[4:8]));
    bytes32 destCaller  = bytes32(message[108:140]);
    uint256 amount      = uint256(bytes32(message[216:248]));   // attacker-authored
    uint256 feeExecuted = uint256(bytes32(message[312:344]));
    bytes32 sourceSender = bytes32(message[248:280]);           // attacker-authored
    bytes32 messageHash  = bytes32(message[376:408]);           // attacker-authored
    require(destCaller == bytes32(uint256(uint160(address(this)))), "Invalid destination caller");
    uint32 sourceChainId = domainToChainId[sourceDomain];
    require(sourceChainId != 0, "Unknown source domain");
    require(sourceSender == remoteTokenMessengers[sourceChainId], "Invalid remote sender");
    bool success = IMessageTransmitter(MESSAGE_TRANSMITTER).receiveMessage(message, attestation);
    require(success, "CCTP receiveMessage failed");
    receivedMessages[messageHash] = amount - feeExecuted;       // no balance check
    emit MessageReceived(messageHash);
}
```

## 2. The $6.3 Billion Binance Hack: A Product Security Breakdown of What Happened, What Should Have Happened, and What Changes Now …
- Source: `telegram writeups (verbatim excerpts)`

```
[High-Risk Workstation]
       |
       | (Mandatory Hardware Token MFA / Ephemeral Session)
       v
[Isolated Privileged Jump Box / PAW]
       |
       | (Scoped API Request with Workload Identity)
       v
[Application Orchestration Layer]
       |
       | (Submits Transaction Intent via Mutual TLS + SPIFFE SVID)
       v
[Independent Policy Firewall / Guardrails Engine]
  ├── Velocity & Cumulative Outflow Threshold Checks
  ├── Semantic Payload Parsing (Calldata & AST Inspection)
  ├── Strict Transaction Type Whitelisting (Block EIP-7702 / Delegatecall)
  └── Dynamic Anomaly & Machine-Learning Behavioral Verification
       |
       | (Only If ALL Invariant Rules Pass)
       v
[Distributed MPC Quorum / HSM Hardware Enclaves]
  ├── Requires M-of-N Shards Across Separate Cloud & Physical Providers
  ├── Independent Pre-Sign Policy Re-Evaluation at Each Shard
  └── Hardware-Backed Emergency Kill-Switch Interlock
       |
       | (Threshold Signature Assembled)
       v
[Time-Lock Delay & Out-of-Band Verification Queue]
  ├── 5-15 Minute Delay Window for Outlier Transaction Volumes
  └── Out-of-Band Hardware Token Attestation for Emergency Overrides
       |
       v
[Broadcast to Public Blockchain Networks]
```

## 3. October 2026 Patch Audit: PHP2Shell, GitLab, Node, LiteLLM - SecurityCipher
- Source: `telegram writeups (verbatim excerpts)`

```
# this host
sudo bash patch-week-check.sh
# a list of hosts, one per line in hosts.txt
while read -r host; do
  echo "== $host"
  ssh -o BatchMode=yes "$host" 'sudo bash -s' < patch-week-check.sh
done < hosts.txt | tee patch-week-report.txt
# every running container
for c in $(docker ps --format '{{.Names}}'); do
  echo "== $c"; docker exec -i "$c" bash -s < patch-week-check.sh
done
```

## 4. October 2026 Patch Audit: PHP2Shell, GitLab, Node, LiteLLM - SecurityCipher
- Source: `telegram writeups (verbatim excerpts)`

```
# GitHub Actions, after the image push step (needs permissions: id-token: write, packages: write)
- uses: anchore/sbom-action@v0
  with:
    image: ghcr.io/acme/shop-web@${{ steps.push.outputs.digest }}
    format: cyclonedx-json
    output-file: sbom.cdx.json
- run: cosign attest --yes --type cyclonedx --predicate sbom.cdx.json \
        ghcr.io/acme/shop-web@${{ steps.push.outputs.digest }}
# later, pull the SBOM for any deployed digest
cosign download attestation ghcr.io/acme/shop-web@sha256:... \
  | jq -r .payload | base64 -d | jq .predicate > shop-web.cdx.json
```

## 5. Cloud Misconfig Bounties: Buckets, Firebase, Secrets
- Source: `telegram writeups (verbatim excerpts)`

```
# 1) Build scoped names from recon
# 2) Probe public storage URL patterns
while read -r name; do
  code=$(curl -s -o /tmp/b.xml -w "%{{http_code}}" "https://${{name}}.s3.amazonaws.com/")
  if grep -q ListBucketResult /tmp/b.xml 2>/dev/null; then
    echo "[+] OPEN S3 $name ($code)"
  fi
done < buckets.txt
# 3) Confirm + sample one object
curl -s "https://acme-prod-backups.s3.amazonaws.com/" | tee listing.xml | head
# fetch a single key from the listing for PoC only
# 4) nuclei pass on live hosts
nuclei -l live-storage.txt -tags exposure,misconfig,firebase,s3 -severity critical,high,medium -silent
# 5) secret triage on PoC dump
gitleaks detect --source ./poc-dump --no-git -v
# or: trufflehog filesystem ./poc-dump --results=verified
```

## 6. Android Game Hacking
- Source: `telegram writeups (verbatim excerpts)`

```
#!/bin/bash
echo "Checking for Fraud Instrumentation Proof"
time=$(date "+%Y.%m.%d-%H.%M.%S")
#adb logcat -s Unity 2>&1 | tee ${time}.txt  adb logcat -s Unity > ${time}.txt 2>&1 &
#touch ${time}.txt
echo "Waiting for 10 mins for log generation"
sleep 600
grep " SFS2X fraud detected" ${time}.txt | head -n 1
grep " Memory Injection Detected" ${time}.txt | head -n 1
grep " Hack detected" ${time}.txt | head -n 1
```

## 7. How I made $64k from deleted files — a bug bounty story
- Source: `telegram writeups (verbatim excerpts)`

```
#!/bin/bash
# cd to cloned repo
mkdir -p "__ANALYSIS/del"
# Extract all commits and process each commit
git rev-list --all | while read -r commit; do
    echo "Processing commit: $commit"
    # Get the parent commit
    parent_commit=$(git log --pretty=format:"%P" -n 1 "$commit")
    if [ -z "$parent_commit" ]; then
        continue
    fi
    parent_commit=$(echo "$parent_commit" | awk '{print $1}')
    # Get the diff for the commit
    git diff --name-status "$parent_commit" "$commit" | while read -r file_status file; do
        # Replace / with _ for filenames in binary_files_dir
        safe_file_name=$(echo "$file" | sed 's/\//_/g')
        # Handle deleted files
        if [ "$file_status" = "D" ]; then
                # Handle binary files
                echo "Binary file deleted: $file" | tee -a "__ANALYSIS/del.log"
                echo "Saving to __ANALYSIS/del/${commit}___${safe_file_name}"
                git show "$parent_commit:$file" > "__ANALYSIS/del/${safe_file_name}"
        fi
    done
done
```

## 8. Beautiful open redirect on Google.com
- Source: `telegram writeups (verbatim excerpts)`

```
1. echo google.com | gau | tee googleurls.txt
This command uses the gau (GetAllUrls) tool to fetch all known URLs for google.com from public sources such as Wayback Machine, Common Crawl, and others. These URLs are typically historical and may include hidden or deprecated endpoints. The output is saved into a file named googleurls.txt using the tee command so it can be reused later.
2. cat googleurls.txt | gf redirect
This command reads the saved URLs from googleurls.txt and pipes them through gf, which uses a predefined pattern named redirect to extract URLs that potentially contain redirect parameters (like url=, redirect=, next=, etc.). This helps narrow down to only the URLs that may be vulnerable to open redirection.
3. | uro
uro stands for "Unique URLs Only" — it de-duplicates the list of URLs passed through the pipeline. This ensures that only unique redirect-vulnerable URLs are passed on, reducing redundancy and speeding up further processing.
4. | qsreplace "https://evil.com"
This tool replaces the query string parameter values in each URL with https://evil.com, simulating a malicious redirection. This step essentially tests if redirect parameters can be manipulated to point to an attacker-controlled domain.
5. | httpx-toolkit -silent -fr -mr "evil.com"
The final command sends requests to the modified URLs using httpx-toolkit. The -silent flag suppresses verbose output, -fr follows redirects, and -mr "evil.com" checks if the response actually leads to evil.com, confirming a successful open redirect.
```

## 9. How to set up a new Kali Linux virtual machine for Studying | Practicing | Bug Bounty ?
- Source: `telegram writeups (verbatim excerpts)`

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

## 10. How I Design My Prefect Bug Bounty Automation(2)
- Source: `telegram writeups (verbatim excerpts)`

```
#!/bin/bash
# Get subdomains and check for HTTP responses
cat rootdomains.txt | subfinder | tee subdomains.txt | httpx | tee httpx.txt
# Brute force all subdomains
cat httpx.txt | while read url; do
dirsearch.py -e php,aspx,asp,txt,bak -u $url | tee ./bruteforce/$url-dirsearch.txt;
done
# Check all domains for open git repositories
cat httpx.txt | while read url; do
if curl $url/.git/config | grep -q "\[core\]"
then echo "Open .git repository at $url" | ./notify.sh
fi
done
# Do another thing
cat httpx.txt | while read url; do
# do another thing
done
Etc…
```
