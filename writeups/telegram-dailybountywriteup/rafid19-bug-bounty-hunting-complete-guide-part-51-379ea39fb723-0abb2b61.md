# Bug Bounty Hunting — Complete Guide (Part-51)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-51-379ea39fb723?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817003534/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-51-379ea39fb723
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6807 (id 6807)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-51)

3 min readJul 26, 2024

Some important definitions (Starting with “U” and “V” alphabet)

- **UDP (User Datagram Protocol)**: A communication protocol used on the internet that allows applications to send messages (datagrams) without establishing a connection, providing low-latency communication at the cost of reliability and order guarantees.
- **UI (User Interface)**: The means by which users interact with a software application or system, including elements like buttons, menus, and input fields.
- **Undefined**: In programming, “undefined” refers to a variable or property that has been declared but not yet assigned a value, or a state where something is not defined or not applicable.
- **Unicode**: A universal character encoding standard that allows for the representation of text in various writing systems and symbols across different languages and platforms.
- **Unix time**: Also known as POSIX time or Epoch time, it is a system for tracking time by counting the number of seconds that have elapsed since January 1, 1970, 00:00:00 UTC.
- **URI (Uniform Resource Identifier)**: A string that identifies a resource, typically in a format that includes both URLs (Uniform Resource Locators) and URNs (Uniform Resource Names).
- **URL (Uniform Resource Locator)**: A specific type of URI that provides the address of a resource on the web, including the protocol (e.g., `https`), domain name, and path.
- **URN (Uniform Resource Name)**: A type of URI that provides a unique and persistent identifier for a resource without specifying its location, often used for naming resources in a specific namespace.
- **Usenet**: A distributed discussion system and network for exchanging messages and articles across newsgroups, functioning as an early form of online discussion forums and bulletin boards.
- **User agent**: Software that acts on behalf of a user to interact with web servers, typically referring to web browsers but also including other tools like search engine crawlers.
- **UTF-8 (8-bit Unicode Transformation Format)**: A variable-width character encoding that can represent every character in the Unicode character set, using one to four bytes.
- **UUID (Universally Unique Identifier)**: A 128-bit identifier used to uniquely identify information or resources across systems and networks, often formatted as a 36-character string.
- **UX (User Experience)**: The overall experience and satisfaction a user has when interacting with a product or service, encompassing factors like usability, design, and performance.
- **Validator**: A tool or process used to check the correctness and validity of code or data according to specific rules or standards, such as HTML, CSS, or JSON validators.
- **Value**: In programming and data contexts, “value” refers to the data stored in a variable or property, which can be of various types like numbers, strings, or objects.
- **Variable**: A symbolic name associated with a value or data that can change during program execution, used to store and manipulate information.
- **Vendor Prefix**: A prefix added to CSS properties to indicate that a feature is experimental or proprietary, and to ensure compatibility with different browsers (e.g., `-webkit-`, `-moz-`, `-ms-`).
- **Viewport**: The visible area of a web page or application on a device, which can be affected by device screen size, orientation, and zoom level.
- **Visual Viewport**: The portion of the viewport that is actually visible on the screen, excluding any scrollable area that may be present.
- **Void element**: In HTML, a type of element that does not have a closing tag and cannot contain child elements, such as `<img>`, `<input>`, and `<br>`.
- **VoIP (Voice over Internet Protocol)**: A technology that allows voice communication over the internet, enabling phone calls and voice messages to be transmitted using digital data packets.
