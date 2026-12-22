# HTML for Deep Understanding

- **Source URL:** https://medium.com/@zoningxtr/html-for-deep-understanding-da69c8204e55?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250409221055/https://medium.com/@zoningxtr/html-for-deep-understanding-da69c8204e55
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9316 (id 9316)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔷 How HTML Arranges Elements by Default

# 🔹 There are two main types of elements:

# 🔸 Example:

```
<p>This is a paragraph.</p>
<p>This is another one.</p>
```
This will render as two separate lines:

```
This is a paragraph.
This is another one.
```
But this:

```
<span>This is span one.</span>
<span>This is span two.</span>
```
Will render like this:

`This is span one.This is span two.`
# 🔷 2. Line-by-Line Rendering — What’s Actually Happening

Let’s break it down:

# ✅ HTML Document Flow Rules:

1. **HTML reads top to bottom** — From the top of the file (`<html>`, `<head>`, `<body>`) down to the bottom.
2. **Elements are arranged in nesting blocks** — Outer containers (like `<body>`, `<div>`) hold other elements.
3. **Block elements stack vertically** — Each block-level element appears on a new “line” in the layout.
4. **Inline elements are horizontal** — Placed side-by-side until they run out of space.
5. **Line breaks**:

- HTML **ignores whitespace and newlines** in code unless you use specific tags (`<br>`, `<pre>`).
- If you want to force a line break, use `<br>`.

# 🔷 3. Visual Example

```
<body>
  <h1>Hello</h1>
  <p>This is a <strong>paragraph</strong> with <span style="color:red;">inline</span> elements.</p>
  <img src="image.jpg" alt="A cat">
  <br>
  <a href="#">Click me</a>
</body>
```
# How this is rendered line-by-line:

```
Line 1: Hello                         <-- h1 (block)
Line 2: This is a paragraph with inline elements.  <-- p (block), with inline tags inside
Line 3: [image shown inline]          <-- img is inline but on its own line here
Line 4: [Click me (link)]            <-- a is inline, shown next to whatever is there
```
# 🧠 PART 1: BASIC STRUCTURE OF AN HTML PAGE

# Every HTML page starts with a basic skeleton:

```
<!DOCTYPE html>
<html>
  <head>
    <title>My Page</title>
  </head>
  <body>
    <!-- content goes here -->
  </body>
</html>
```
# 🔹 Explanation:

`<!DOCTYPE html>`Declares HTML5 document type

`<html>`Root element of the HTML page

`<head>`Metadata: title, styles, links, scripts

`<title>`Sets the title shown on browser tab

`<body>`Main visible content of the webpage

# 🧱 PART 2: BLOCK-LEVEL ELEMENTS (Stack Vertically)

These elements **start on a new line** and usually take up the **full width** of their container.

# ✅ Common Block-Level Tags:

# 🔸 Behavior:

- Each block starts on a **new line**
- Stack vertically
- Can contain inline or other block elements
- Width: 100% by default

# 🧬 PART 3: INLINE ELEMENTS (Flow Horizontally)

These elements **do not break the line**. They sit **inside block-level elements** and flow inline with text.

# ✅ Common Inline Tags:

# 🔸 Behavior:

- Sit **within lines of text**
- Do **not start a new line**
- Only take up as much width as needed

# 📐 PART 4: HOW THE BROWSER ARRANGES HTML LINE BY LINE

# ✅ Rules of Rendering:

1. **Top to bottom** — HTML is read in order.
2. **Block-level tags appear one after the other**, each on a new “line”.
3. **Inline elements are rendered inside blocks**, next to each other.
4. **Whitespace and line breaks in code are ignored** unless:

- You use `<br>`, `<pre>`, or CSS to preserve spacing.

1. **Nested structure matters**:

- Inline elements inside block-level elements are shown in a single flow.
