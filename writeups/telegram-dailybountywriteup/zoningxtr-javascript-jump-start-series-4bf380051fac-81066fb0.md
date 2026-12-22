# JavaScript Jump Start Series.

- **Source URL:** https://medium.com/@zoningxtr/javascript-jump-start-series-4bf380051fac?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501115047/https://medium.com/@zoningxtr/javascript-jump-start-series-4bf380051fac
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9284 (id 9284)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🚀JavaScript Jump Start Series.

2 min readApr 6, 2025

# 1. What is JavaScript?

*JavaScript is a client-side scripting language that runs in the browser. It’s used to add interactivity like:*


- Popups
- Sliders
- Form validation
- Live content updates
- Games, animations, and more!

# 📦 2. How to Use JavaScript

# 🔸 Option 1: Inline (not recommended for large scripts)

`<button onclick="alert('Hello!')">Click Me</button>`
# 🔸 Option 2: In `<script>` Tag

```
<!DOCTYPE html>
<html>
<head><title>My JS Page</title></head>
<body>
  <script>
    alert("Hello from inside the script tag!");
  </script>
</body>
</html>
```
# 🔸 Option 3: External File (best practice)

Create a `script.js`:

`console.log("Hello from external JS file!");`
Link it in HTML:

`<script src="script.js"></script>`
# ✨ 3. JavaScript Syntax

# ✅ Variables

```
let name = "John";     // can be changed
const age = 30;        // constant value
var city = "London";   // older way (not recommended)
```
# ✅ Data Types

String`"Hello"`

Number`123`, `3.14`

Boolean`true`, `false`

Array`[1, 2, 3]`

Object`{name: "John", age: 30}`

Null`null`

Undefined`undefined`

# 🧠 4. Functions

```
function greet(name) {
  console.log("Hello, " + name);
}
```
`greet("Alice");  // Output: Hello, Alice`
# 🔄 5. Conditionals

`let age = 20;````
if (age >= 18) {
  console.log("Adult");
} else {
  console.log("Minor");
}
```
# 🔁 6. Loops

# 🔹 `for` loop

```
for (let i = 0; i < 5; i++) {
  console.log("Number: " + i);
}
```
# 🔹 `while` loop

```
let count = 0;
while (count < 3) {
  console.log("Count: " + count);
  count++;
}
```
# 📦 7. Arrays

`let fruits = ["Apple", "Banana", "Mango"];````
console.log(fruits[0]); // Apple
fruits.push("Orange");  // Add new item
```
# 🧱 8. Objects

```
let user = {
  name: "Alice",
  age: 25,
  city: "Paris"
};
```
`console.log(user.name); // Alice`
# 📞 9. Events

`<button onclick="sayHi()">Click me</button>````
<script>
  function sayHi() {
    alert("Hi there!");
  }
</script>
```
# 🔗 10. DOM Manipulation (Dynamic Web Pages)

```
<p id="message">Hello</p>
<button onclick="changeText()">Change</button>
```
```
<script>
  function changeText() {
    document.getElementById("message").innerText = "Text changed!";
  }
</script>
```
# 🧪 11. Console

Use this in your browser’s DevTools (`F12`):

```
console.log("This shows in the console");
console.error("Error!");
console.warn("Warning!");
```
