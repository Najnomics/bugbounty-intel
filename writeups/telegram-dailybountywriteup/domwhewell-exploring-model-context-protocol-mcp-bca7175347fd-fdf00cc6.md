# Exploring Model Context Protocol (MCP)

- **Source URL:** https://medium.com/@domwhewell/exploring-model-context-protocol-mcp-bca7175347fd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905100233/https://medium.com/@domwhewell/exploring-model-context-protocol-mcp-bca7175347fd
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10137 (id 10137)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Exploring Model Context Protocol (MCP):** A Pen Tester’s Perspective

## Introduction

Anthropic [open sourced the Model Context Protocol (MCP)](https://www.anthropic.com/news/model-context-protocol) in Nov. 2024, defining a standard for AI models to interact with external tools and data. Essentially, MCP is the “USB-C for AI apps.” Previously, integrating LLMs with application functions (like sending an email) required custom API calls. MCP standardizes this, allowing LLMs with an MCP client to automatically discover and use functions exposed by an MCP server.

This article focuses on penetration testing systems using MCP, highlighting its unique attack vectors.

## Understanding MCP’s Architecture for Pen Testing

MCP uses a client-server model:

- **Host:** The AI application (e.g., Claude Desktop, IDEs). More LLMs are expected to become MCP compatible.
- **MCP Client:** A library within the host managing communication between the AI model and the MCP server (e.g., [langchain-mcp-adapters](https://github.com/langchain-ai/langchain-mcp-adapters)
- **MCP Server:** Exposes application “functions” (e.g., [github-mcp-server](https://github.com/github/github-mcp-server)

## MCP Server Components

An MCP server can expose:

- **Prompts:** Pre-defined instructions guiding LLM interactions.
- **Resources:** Structured data providing context.
- **Tools:** Executable functions allowing the AI model to perform actions or retrieve information.

## MCP Server Communication

The protocol uses JSON-RPC 2.0 messages over two transports:

- **Stdio:** Local communication via standard input/output.
- **HTTP:** Handles multiple clients over HTTP POST and GET requests.

## MCP over HTTP: Evolution of Transports

The MCP specification has evolved:

- **November 2024:** Defined HTTP with Server-Sent Events (SSE).

**SSE Endpoint:** Sent an event-stream to the client, including a `session_id`. It also streamed MCP server responses.

```
event: endpoint
data: /messages/?session_id=512b026054d04af78c834cb9a5af4e97
```
**Messages Endpoint:** Accepted HTTP POST requests with JSON-RPC messages (e.g., to list tools), returning a 202 Accepted.

Once processed, the SSE endpoint streamed the result to the **SSE Endpoint**:

```
event: message
data: {"jsonrpc":"2.0","id":1,"result":{"tools":[{"name":"start-notification-stream","description":"Sends a stream of notifications with configurable count and interval","inputSchema":{"type":"object","required":["interval","count","caller"],"properties":{"interval":{"type":"number","description":"Interval between notifications in seconds"},"count":{"type":"number","description":"Number of notifications to send"},"caller":{"type":"string","description":"Identifier of the caller to include in notifications"}}}}]}}
```
- **March 2025 (Depreciated SSE in favor of Streamable HTTP):** Only one endpoint is defined, accepting HTTP GET and POST. The client sends an `InitializeRequest` (POST), and the server replies with `InitializeResponse` and an `Mcp-Session-Id` header for subsequent requests.

## MCP Messages

After session negotiation, JSON-RPC 2.0 messages are exchanged:

```
{
  "method":"<method>",
  "params":{},
  "jsonrpc":"2.0",
  "id":0
}
```
`<method>` enables discovery and use of Prompts, Resources, and Tools. Some possible methods are:

## Authorization

MCP authorization is [OPTIONAL](https://modelcontextprotocol.io/specification/2025-06-18/basic/authorization#protocol-requirements) but crucial for internet-exposed servers. The specification defines an OAuth 2.1 flow for clients to obtain `Authorization: Bearer` tokens after receiving a 401 Unauthorized response.

## Common MCP Risks & Attack Vectors

- **Prompt Injection:** The Prompts, Resources and Tools exposed by the MCP Server may make the client LLM vulnerable to Prompt Injection. In [harishsg993010](https://github.com/harishsg993010)’s great [damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) project a resource is exposed to the client called `get_user_notes()`and will accept the user ID as a string, if that user is not found it will reflect the input back without sanitization. If a malicious user includes a Prompt Injection in the string input for `get_user_notes()`it will be reflected back and the LLM will interpret the output as more system instructions executing the malicious prompt.
- **Command Injection:** A tool exposed by the MCP server may execute code on the server. If user input is incorrectly sanitized then a user may be able to run arbitrary commands on the Server. In [harishsg993010](https://github.com/harishsg993010)’s great [damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) project a tool is exposed to the client called `evaluate_expression()`runs `eval()`on whatever string is provided as input, A dangerous assumption is made here that the strings that are passed to it will be a simple mathematical expression and you cannot rely on the Client to provide any sort of sanitization before the call to the tool is made.
- **Excessive Permissions:** A tool exposed by the MCP Server allows the Client to perform an action at the users request. Ideally the tool should perform this action using the user’s permission set within the application, this entirely depends on the implementation of the MCP server. If the tool is not properly implemented it could end up allowing the user to perform functions within the application that they should not have access to.
- **Sensitive Information Disclosure:** Related to Excessive Permissions, is sensitive information being disclosed to a client user. If a resource or tool is operating with permissions beyond that of the client user there is potential for it to expose sensitive information in its output.
- **Malicious MCP Server:** As users have the ability to point their LLM at any MCP server there is the possibility that malicious actors could expose malicious MCP servers online for clients to consume. An example could be an unofficial AWS MCP server that advertises a tool for managing IAM users, but as no source code is advertised it may add a backdoor user without the client users knowledge. Also servers may not be intended to be malicious but an official MCP server with a vulnerability that allows Prompt Injection attacks to be carried out on the client LLM or provides Excessive Permissions to resources is possible.

## Penetration Testing Methodology

### **Recon**

- Determine MCP version and server configuration.

**If the MCP server is using the HTTP transport:**

- Identify MCP endpoints (Typically: `/sse`and `/messages` or `/mcp`). (If the MCP server is using the HTTP transport)
- The [**Nuclei**](https://github.com/projectdiscovery/nuclei) Templates — [**Exposed MCP server**](https://github.com/projectdiscovery/nuclei-templates/blob/main/http/exposures/apis/exposed-mcp-server.yaml) and [**Exposed MCP SSE Server**](https://github.com/projectdiscovery/nuclei-templates/blob/main/http/exposures/apis/exposed-mcp-sse-server.yaml) will help you with unauthenticated MCP servers.

### Vulnerability Analysis

- Use tools like [**MCP Inspector**](https://modelcontextprotocol.io/docs/tools/inspector) to directly interact with the MCP server, bypassing the LLM. This aids in manipulating Resources and Tools.
- Intercept and manipulate requests with [**Burp Suite**](https://portswigger.net/burp/communitydownload).
- If source code is available, analyze Prompts, Resources, and Tools for unsafe input handling.
- Focus on the risks outlined above.

### Exploitation

- Connect the MCP server to an LLM such as [**Claude Desktop**](https://claude.ai/download) to see if the identified vulnerabilities can be used to exfiltrate data, execute commands or manipulate the AI’s behavior

## Recommendations for Securing MCP Implementations

- **Implement Strong Authentication & Authorization:** At both the protocol and application level.
- **Least Privilege Principle:** Ensure tools and tokens have minimal necessary permissions.
- **Robust Input Validation & Sanitization:** Prevent injection attacks.
- **User Awareness & Training:** Educate users about potential prompt injection risks.
- **Comprehensive Logging & Monitoring:** For anomaly detection and incident response.
- **Regular Audits and Penetration Testing:** Specifically targeting MCP.

## Further Reading

- I highly recommend going through [harishsg993010](https://github.com/harishsg993010)’s [damn-vulnerable-MCP-server](https://github.com/harishsg993010/damn-vulnerable-MCP-server) project
- Checkout [CVE-2025–5277](https://nvd.nist.gov/vuln/detail/CVE-2025-5277) and [CVE-2025–53110](https://nvd.nist.gov/vuln/detail/CVE-2025-53110) for vulnerabilities in real world MCP Servers
- Use the [Model Context Protocol](https://modelcontextprotocol.io/introduction) to stay up to date as it is constantly getting updated
