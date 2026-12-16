# Bug Bounty Hunting — Complete Guide (Part-50)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-50-4a59a3c4f97b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240819061426/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-50-4a59a3c4f97b
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6806 (id 6806)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-50)

3 min readJul 26, 2024

Some important definitions (Starting with “T” alphabet)

- **Table grid box**: A concept in CSS layout design that refers to a container or grid structure used to organize and align content in a tabular format.
- **Table Wrapper Box**: In web design, this is a container element that surrounds a table to provide additional styling or layout control.
- **Tag**: In HTML, a tag is a markup element used to define and structure content on a webpage. Tags are enclosed in angle brackets, e.g., `<div>` or `<p>`.
- **TCP (Transmission Control Protocol)**: A core protocol in the Internet protocol suite that ensures reliable, ordered, and error-checked delivery of data between applications over a network.
- **TCP handshake**: The process of establishing a TCP connection between a client and server, consisting of three steps: SYN, SYN-ACK, and ACK.
- **TCP slow start**: A congestion control algorithm in TCP that increases the rate of data transmission gradually to avoid network congestion.
- **Telnet**: A network protocol used for remote communication with another computer over a network, allowing users to access and manage remote systems.
- **Texel**: A term used in graphics and imaging to describe a texture element, which is a pixel of a texture map applied to a 3D surface.
- **The Khronos Group**: An industry consortium that creates open standard APIs and specifications, including OpenGL, Vulkan, and WebGL, for graphics and compute.
- **Thread**: In computing, a thread is the smallest unit of execution within a process, allowing multiple operations to run concurrently within the same application.
- **Three.js**: A JavaScript library used for creating and rendering 3D graphics in a web browser using WebGL.
- **Time to first byte (TTFB)**: A web performance metric that measures the time taken for the first byte of data to be received by the client after making a request.
- **Time to interactive (TTI)**: A performance metric indicating how long it takes for a webpage to become fully interactive and responsive to user input after the initial load.
- **TLD (Top-Level Domain)**: The highest level in the domain name system hierarchy, such as `.com`, `.org`, or `.net`, which follows the second-level domain.
- **TOFU (Trust On First Use)**: A security concept where a system assumes the authenticity of a new connection or device based on its first interaction, without verifying it further.
- **Top layer**: In the context of web development, this typically refers to the highest layer in a UI design or the layer that is most prominent in a visual hierarchy.
- **Transient activation**: In software, particularly in UI/UX design, this refers to temporary activation or display of an element or feature that is not persistently visible or active.
- **Transport Layer Security (TLS)**: A cryptographic protocol designed to provide secure communication over a network, ensuring data privacy and integrity. It is the successor to SSL.
- **Tree shaking**: A technique used in JavaScript bundlers to eliminate unused code from final bundles, improving performance and reducing file size.
- **Trident**: The rendering engine used by older versions of Microsoft Internet Explorer to process and display web pages.
- **Truthy**: In programming, a value that evaluates to `true` in a Boolean context, even if it is not strictly the Boolean value `true`. For example, non-zero numbers and non-empty strings are considered truthy.
- **TTL (Time to Live)**: A field in network packets that specifies the maximum time or number of hops a packet can travel through a network before being discarded.
- **TURN (Traversal Using Relays around NAT)**: A protocol used in conjunction with STUN to facilitate communication between peers behind NAT (Network Address Translation) by relaying traffic through a server.
- **Type**: In programming, “type” refers to the data classification that determines the possible values and operations for a given data item, such as integer, string, or boolean.
- **Type coercion**: The automatic or implicit conversion of values from one data type to another in programming languages, often performed by the language runtime.
- **Type conversion**: The explicit process of converting a value from one data type to another, often done through built-in functions or methods in a programming language.
- **TypeScript**: A statically typed superset of JavaScript that adds optional type annotations to improve code quality and tooling support, which compiles to standard JavaScript.
