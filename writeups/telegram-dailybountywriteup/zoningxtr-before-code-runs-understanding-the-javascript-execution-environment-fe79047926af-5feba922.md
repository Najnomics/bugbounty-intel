# Before Code Runs

- **Source URL:** https://medium.com/@zoningxtr/before-code-runs-understanding-the-javascript-execution-environment-fe79047926af?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250425161228/https://medium.com/@zoningxtr/before-code-runs-understanding-the-javascript-execution-environment-fe79047926af
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9455 (id 9455)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🎬 Before Code Runs: Understanding the JavaScript Execution Environment

**By @zoningxtr**

# 🧠 What is an “Execution Context”?

An **execution context** is the **environment in which JavaScript code runs**. Every time a script runs, it creates one.

Think of it like a box where variables, functions, and the `this` keyword live temporarily while code is executing.

# 🔥 All the Common Types of JavaScript Execution Contexts

# 1. Global Execution Context (GEC)

- Created when the JavaScript file or page loads.
- Only one per program.
- Creates the **global object** (`window` in browser, `global` in Node.js).

Example:

`var x = 10; function greet() {   console.log("Hi"); }`
# 2. Function Execution Context

- Created **every time** a function is called.
- Each function call creates its own new context.
- Stores arguments, local variables, and scope.

Example:

`function sayHi(name) {   var greeting = "Hi " + name;   console.log(greeting); } sayHi("Alice"); // new execution context created`
# 3. Eval Execution Context (rare and dangerous)

- Created when code is run inside `eval()`.
- Can access the local scope if `eval` is used directly.
- Dangerous and discouraged.

Example:

`eval("var z = 100;"); console.log(z); // 100`
# 🕳️ Non-standard or Tricky JavaScript Execution “Points”

These aren’t formal “execution contexts,” but **places where JS code is executed**:

# 4. Event Handlers (`onclick`, `onerror`, etc.)

- Inline code in HTML:

`<button onclick="alert('Clicked!')">Click</button>`
# 5. Timers

- Code is run in its own context when the timer fires.

`setTimeout(() => { alert("Delayed alert"); }, 1000);`

# 6. `javascript:` URLs

- Execution happens when the user clicks the link.

`<a href="javascript:alert('XSS')">Click</a>`
# 7. `<script>` Tags

- Code inside a `<script>` is executed in the global context.

`<script>alert("Running in Global Context")</script>`
# 8. Dynamic Code Execution:

- Using `eval()`, `new Function()`, or `setTimeout('...')`

`eval("alert('Eval!')"); new Function("alert('Function constructor!')")(); setTimeout("alert('From string')", 1000);`
# 9. `<iframe srcdoc>` or inline scripts in sandboxed frames

- These create a new context but can be isolated.

`<iframe srcdoc="<script>alert('iframe')</script>"></iframe>`

# 10. Service Workers / Web Workers

Have their own isolated context, separate from the DOM.

`const worker = new Worker("worker.js");`

# 11. WebAssembly & JS interop

- JS runs in its own context, but can interface with compiled code.

# 🔐 Security Tip

Most XSS attacks **aim to hijack one of these execution points** by injecting:

- Inline event handlers (`onerror`, `onclick`)
- Scripts
- `javascript:` URLs
- Dangerous dynamic evaluation like `eval()`
