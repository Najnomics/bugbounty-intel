# Bug Bounty Hunting — Complete Guide (Part-49)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-49-2ef3a8eb3b4b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817003516/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-49-2ef3a8eb3b4b
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6805 (id 6805)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-49)

6 min readJul 26, 2024

Some important definitions (Starting with “S” alphabet)

- **Safe**: In computing, “safe” often refers to practices or environments designed to protect data and system integrity from accidental or malicious harm.
- **Salt**: In cryptography, “salt” is random data added to passwords before hashing to ensure that identical passwords produce unique hashes.
- **Same-origin policy**: A security feature in web browsers that restricts how documents or scripts loaded from one origin can interact with resources from another origin.
- **SCM (Source Code Management)**: Tools and practices used to track and manage changes to source code over time, e.g., Git.
- **Scope**: In programming, scope refers to the context within which variables or functions are defined and accessible.
- **Screen reader**: A software application that helps visually impaired users by reading aloud text displayed on the screen.
- **Script-supporting element**: HTML elements like `<script>` that are used to include or define JavaScript code.
- **Scroll boundary**: The limit or edge within which a user can scroll a webpage or element.
- **Scroll chaining**: The behavior where scrolling an element causes the scroll position of a parent or child element to be affected.
- **Scroll container**: An element that has its own scrollable area, allowing content within it to be scrolled independently of other content.
- **SCTP (Stream Control Transmission Protocol)**: A transport layer protocol used for transmitting multiple streams of data between endpoints.
- **SDK (Software Development Kit)**: A set of tools and libraries provided to developers for building software applications for specific platforms or frameworks.
- **SDP (Session Description Protocol)**: A format for describing multimedia communication sessions for the purposes of session announcement, invitation, and parameter negotiation.
- **Search engine**: A web-based tool that indexes and searches the content of the internet to help users find relevant information.
- **Second-level Domain (SLD)**: The part of a domain name directly below the top-level domain (TLD), e.g., “example” in “example.com”.
- **Secure Context**: A security feature in web browsers ensuring that certain operations and APIs are only accessible in secure (HTTPS) environments.
- **Secure Sockets Layer (SSL)**: An older protocol for encrypting data transmitted over the internet; now mostly replaced by TLS.
- **Selector (CSS)**: A pattern used in CSS to select and style HTML elements based on attributes like id, class, or tag name.
- **Self-Executing Anonymous Function**: A JavaScript function that executes immediately after it is defined, typically written as an Immediately Invoked Function Expression (IIFE).
- **Semantics**: In computing, semantics refers to the meaning and interpretation of elements within programming languages, markup languages, or other systems.
- **SEO (Search Engine Optimization)**: The practice of improving website visibility and ranking in search engine results through various techniques and strategies.
- **Serializable object**: An object that can be converted into a format suitable for storage or transmission and then reconstructed later.
- **Serialization**: The process of converting an object into a format that can be easily stored or transmitted, and then reconstructed into its original state.
- **Server**: A computer or system that provides resources, data, or services to other computers over a network.
- **Server Timing**: A web performance API that allows servers to send timing information about the request and response process.
- **Session Hijacking**: A security attack where an attacker gains unauthorized access to a user’s session by stealing or predicting session tokens.
- **SGML (Standard Generalized Markup Language)**: A standard for defining generalized markup languages for documents, the precursor to HTML and XML.
- **Shadow tree**: A concept in web development related to encapsulating DOM elements and styles within a web component to prevent outside interference.
- **Shallow copy**: A copy of an object that duplicates only the top level of the object; nested objects are still references to the original.
- **Shim**: A piece of code used to handle compatibility issues between different systems or to bridge functionality gaps.
- **Signature**: In cryptography, a digital signature is a method of verifying the authenticity and integrity of a digital message or document.
- **SIMD (Single Instruction, Multiple Data)**: A type of parallel computing where a single instruction processes multiple data points simultaneously.
- **SISD (Single Instruction, Single Data)**: A computing architecture where a single instruction operates on a single data point at a time.
- **Site**: A collection of related web pages and resources, typically hosted on the same server and accessible via a common domain name.
- **Site map**: A file or page that lists all the pages on a website to help search engines and users navigate the site more effectively.
- **SLD (Second-Level Domain)**: The part of a domain name that is directly below the top-level domain, often used to represent a specific entity or purpose.
- **Sloppy mode**: A non-standard, more lenient mode in JavaScript where some errors are suppressed and less strict syntax rules are applied.
- **Slug**: A URL-friendly version of a string, often used to create readable and SEO-friendly URLs, e.g., “my-first-article” in “example.com/my-first-article”.
- **Smoke Test**: A preliminary test to check whether a software build is stable enough for more thorough testing.
- **SMPTE (Society of Motion Picture and Television Engineers)**: An organization that develops standards for the motion picture and television industry.
- **SMTP (Simple Mail Transfer Protocol)**: A protocol used for sending and receiving email between servers.
- **Snake case**: A naming convention where words are separated by underscores, e.g., “my\_variable\_name”.
- **Snap positions**: In web design, positions where scrolling can be “snapped” to, often used for scrollable elements to align with specific points.
- **SOAP (Simple Object Access Protocol)**: A protocol for exchanging structured information in web services using XML.
- **SPA (Single-page application)**: A web application that interacts with the user by dynamically rewriting the current page rather than loading entire new pages.
- **Specification**: A detailed description of the design, behavior, or features of a system or component.
- **Speculative parsing**: A technique where a browser or parser guesses about the structure of a document and parses it accordingly, even if the document is incomplete or malformed.
- **Speed index**: A web performance metric that measures how quickly the content on a page becomes visible during loading.
- **SQL (Structured Query Language)**: A language used for managing and querying relational databases.
- **SQL Injection**: A type of security vulnerability where an attacker can manipulate SQL queries to execute unauthorized commands or access data.
- **SRI (Subresource Integrity)**: A security feature that ensures files loaded from external sources have not been tampered with by verifying their cryptographic hash.
- **Stacking context**: A hierarchical structure in which elements are layered on top of each other, affecting their z-order and stacking order in a web page.
- **State machine**: A computational model consisting of a set of states, transitions between states, and actions, used to design algorithms and systems.
- **Statement**: A single line of code in programming that performs a specific action or represents a specific instruction.
- **Static method**: A method that belongs to a class rather than an instance of the class and can be called without creating an instance.
- **Static typing**: A programming paradigm where variable types are explicitly declared and checked at compile-time rather than at runtime.
- **Sticky activation**: In web development, a concept where an element remains fixed in a specific position relative to the viewport while scrolling.
- **Strict mode**: A subset of JavaScript that imposes stricter parsing and error handling rules, aimed at improving code quality and security.
- **String**: A data type used to represent text in programming, consisting of a sequence of characters.
- **Stringifier**: A function or process that converts a data structure or object into a string representation.
- **STUN (Session Traversal Utilities for NAT)**: A protocol used to help devices behind NAT (Network Address Translation) find their public IP address and establish peer-to-peer connections.
- **Style origin**: The origin of CSS styles applied to a document, which can be external, internal, or inline.
- **Stylesheet**: A file or set of rules that define the visual appearance of elements in a web page or document.
- **Submit button**: A button in web forms that triggers the submission of form data to a server or processing script.
- **SVG (Scalable Vector Graphics)**: A file format and XML-based language for describing two-dimensional vector graphics, which can be scaled without loss of quality.
- **SVN (Subversion)**: A version control system used to manage changes to source code and other files over time.
- **Symbol**: In programming, a unique and immutable primitive value used as an identifier for object properties in JavaScript.
- **Symmetric-key cryptography**: An encryption method where the same key is used for both encryption and decryption of data.
- **Synchronous**: Refers to operations that occur in sequence, where each step must wait for the previous one to complete before proceeding.
- **Syntax**: The set of rules and structure governing the formation of valid statements or expressions in a programming language.
- **Syntax error**: An error that occurs when code does not conform to the syntax.
