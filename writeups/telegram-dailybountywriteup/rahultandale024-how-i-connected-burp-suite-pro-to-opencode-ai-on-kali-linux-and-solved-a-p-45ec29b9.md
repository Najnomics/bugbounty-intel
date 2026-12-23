# How I Connected Burp Suite Pro to OpenCode (AI) on Kali Linux — And Solved a PortSwigger Lab With…

- **Source URL:** https://medium.com/@rahultandale024/how-i-connected-burp-suite-pro-to-opencode-ai-on-kali-linux-and-solved-a-portswigger-lab-with-bd528d5a480a
- **Fetched from:** https://medium.com/feed/@rahultandale024
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15057 (id 15057)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How I Connected Burp Suite Pro to OpenCode (AI) on Kali Linux — And Solved a PortSwigger Lab With Zero Manual Requests

Hello Everyone

talks about AI in bug bounty, but most people stop at asking a chatbot

for a payload. Real leverage starts when you connect your AI coding

agent directly to your intercepting proxy so it can read live traffic,

parse HTTP history, and guide exploitation in real time.

In this guide, I’ll walk you through the exact setup I used on **Kali Linux** to connect **Burp Suite Professional** to **OpenCode (running DeepSeek V4.1 Flash)** using the official **Burp MCP Server**, and then show how the AI read my proxy history and helped resolve a **PortSwigger Web Security Academy lab: *Exploiting NoSQL injection to extract data***.

**Note previous artcle we studies all AI concept deeply read this article :**

[From Zero to AI-Assisted Bug Bounty: My 2026–2027 Research Journey](https://medium.com/@rahultandale024/from-zero-to-ai-assisted-bug-bounty-my-2026-2027-research-journey-9cbfb5255389)

it will avoide your confusion :)

### 1. Understanding the Architecture (Why a Proxy Jar is Needed)

Most people get stuck immediately because they try to open http://127.0.0.1:9876 in Firefox and see:

Started MCP server on 127.0.0.1:9876

Blocked browser request without Origin header

Here is why that happens and how the connection actually works:

- **Burp MCP Server** runs an SSE (Server-Sent Events) listener on 127.0.0.1:9876. It actively blocks standard browser requests without an Origin header as a security measure.
- **OpenCode** uses a stdio (standard input/output) transport for local MCP servers; it cannot directly speak Burp’s SSE protocol without a bridge.
- **mcp-proxy-all.jar** is that bridge. OpenCode launches Java in the background, which translates stdio JSON-RPC messages into SSE requests to Burp.

So the data flow is:

OpenCode (AI Agent) ↔ mcp-proxy-all.jar (stdio ↔ SSE) ↔ Burp Suite Pro (127.0.0.1:9876) ↔ Proxy HTTP History

### 2. Step-by-Step Installation on Kali Linux

### Step 2.1: Install OpenCode

In your Kali terminal, run the official install script:

bash

curl -fsSL \<https://opencode.ai/install> | bash

opencode --version

### Step 2.2: Enable Burp Suite’s Built-in MCP Server

In **Burp Suite Professional (v2026.3.3+)**, the MCP server is built-in:

1. Open Burp Suite Pro.
2. Go to the **MCP** tab.
3. Toggle **Enabled** ON.
4. Confirm the server log shows: Started MCP server on 127.0.0.1:9876.
5. Leave **Require approval for HTTP requests** checked if you want manual approval, or configure *Auto-Approved HTTP Targets* for your lab domain (\*.web-security-academy.net).
6. Click **Extract proxy jar** and save mcp-proxy-all.jar to a permanent path.

In my case, on Kali Linux, the jar was saved to:

/home/rahul/.BurpSuite/mcp-proxy/mcp-proxy-all.jar

Verify it exists:

ls -la /home/rahul/.BurpSuite/mcp-proxy/mcp-proxy-all.jar

which java

My output confirmed:

- Jar: /home/rahul/.BurpSuite/mcp-proxy/mcp-proxy-all.jar (14.9 MB)
- Java: /usr/bin/java

### 3. Configuring OpenCode (opencode.json)

Create or edit the global OpenCode configuration file:

bash

nano \~/.config/opencode/opencode.json

Paste the following configuration (adjusted for your Linux username and paths):

json

```
{
  "$schema": "<https://opencode.ai/config.json>",
  "mcp": {
    "burp": {
      "type": "local",
      "command": [
        "/usr/bin/java",
        "-jar",
        "/home/rahul/.BurpSuite/mcp-proxy/mcp-proxy-all.jar",
        "--sse-url",
        "<http://127.0.0.1:9876>"
      ],
      "enabled": true,
      "timeout": 10000
    }
  }
}
```
### Important Note on the opencode mcp list Bug

When I ran opencode mcp list from the CLI, it printed:

No MCP servers configured

**Do not panic.**

This is a known CLI display false-negative in OpenCode V2 when the

config lives in the global directory. When you launch the OpenCode TUI (opencode), the right-hand sidebar clearly displays:

MCP

• burp Connected

That Connected status in the TUI is the source of truth. You can also query the underlying API endpoint:

opencode api get /api/mcp

### 4. How the AI Interacts With Burp (In-Depth Explanation)

Once OpenCode is running, the AI agent does **not** automatically see your browser traffic. The workflow is strictly pull-based:

1. **Browser → Burp Proxy → Target**: You browse the target with Burp intercepting, so every request/response pair is logged in **Proxy → HTTP history**.
2. **OpenCode → MCP Tool Call**: When you prompt OpenCode, it calls the burp MCP tools (e.g., get\_proxy\_history, send\_http\_request, get\_scanner\_issues).
3. **Analysis**: The AI parses headers, paths, status codes, and bodies, then reasons over the attack surface.

### The Prompt I Used

In the OpenCode TUI, I asked:

you connected to burp mcp , give me http history in burp proxy tab

### What OpenCode Returned

OpenCode executed 12 commands, 14 thoughts, 1 read, and 4 tools, then returned:

Pulled from Burp's Proxy → HTTP history via Burp MCP — 17 entries total.

Target lab: 0a9300ee031fa150807ec6c9004800b3.web-security-academy.net

"Exploiting NoSQL injection to extract data"

It then rendered a clean table of the captured traffic:

\# Method Host Path Status Notes 1 GET lab /my-account 302 Redirect → /login 2 GET lab /login 200 Login page 3 GET googlesads... /pagead/id 302 Redirect → ?slf\_rd=1 4 GET lab /resources/css/labs.css 200 CSS 5 GET googlesads... /pagead/id?slf\_rd=1 200 JSON response 6 GET lab /academyLabHeader 101 WebSocket upgrade 7 GET googlesads... /pagead/id 302 Duplicate

This

table confirms the MCP bridge is working end-to-end: OpenCode read

Burp’s live proxy history directly, filtered out the noise, and

identified the target lab context.

### 5. Solving the PortSwigger Lab With AI Assistance

The lab in the screenshot is **PortSwigger: Exploiting NoSQL injection to extract data** (practitioner level).

### The Lab Goal

The

application uses a NoSQL backend (MongoDB-style) for authentication and

account lookup. The goal is to exploit a NoSQL injection to extract a

hidden password/token and solve the lab.

### My Workflow With OpenCode

1. **Logged into the lab** (wiener:normal-user.net) through Burp so the session cookie and account endpoints were captured in HTTP history.
2. **Asked OpenCode to inspect the proxy history** for endpoints returning user data.
3. **Assigned the exact lab URL** and let the AI map the parameter flow (e.g., ?id=wiener in /my-account?id=wiener).
4. **AI-generated payloads**: Because Burp MCP exposes both history and request replay, the AI could suggest NoSQL operators ($ne, $regex, $where) against the JSON/query parameters and verify the response differences.
5. **Replayed via Burp**: Each modified request was sent through Burp so the responses stayed in the proxy history for the AI to read in the next turn.

### Result

As shown in the final screenshot:

Congratulations, you solved the lab!

Your username is: wiener (role: user)

Your email is: wiener@normal-user.net

The lab banner turned green: **Solved**.

### 6. Key Takeaways for Newcomers

Lesson Why It Matters **Never open 127.0.0.1:9876 in a browser** Burp blocks browser requests without an Origin header. Use the proxy jar instead. **MCP is pull-based** AI only sees traffic that passes through Burp’s proxy history first. **Trust the TUI over mcp list** opencode mcp list can falsely report "No MCP servers configured" even when Burp is connected. **Use mcp-proxy-all.jar as the bridge** It translates OpenCode’s stdio into Burp’s SSE protocol. **Let AI do the triage** Parsing 17+ proxy entries into a structured table saves manual context-switching. **Keep human in the loop** AI suggests payloads and analyzes responses, but you still decide the exploitation path and verify impact.

### Final Thought

Connecting

Burp Suite Pro to OpenCode via MCP turns your proxy history into a live

context window for an AI agent. You are no longer copying and pasting

requests into a chat; the AI reads the exact traffic your browser

generated, reasons over the target’s endpoints, and helps you move from

recon to solved lab faster.

If you are on Kali Linux, the whole setup takes about 10 minutes: enable Burp MCP, extract the proxy jar, drop the JSON into \~/.config/opencode/opencode.json, and start prompting.
