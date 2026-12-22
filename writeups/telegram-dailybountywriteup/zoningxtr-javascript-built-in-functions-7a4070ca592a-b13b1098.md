# JavaScript Built-in Functions

- **Source URL:** https://medium.com/@zoningxtr/javascript-built-in-functions-7a4070ca592a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250408071543/https://medium.com/@zoningxtr/javascript-built-in-functions-7a4070ca592a
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9285 (id 9285)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*Built-in functions are pre-defined functions in JavaScript that you can use right away — no need to define them yourself.*


They come from:

- The **JavaScript language itself**
- The **Browser environment** (like `alert`, `prompt`, etc.)
- **Objects** like `Math`, `Array`, `String`, etc.

# 📚 Categories of Built-in Functions

We’ll explore built-in functions from:

1. 📢 Browser Functions
2. 🧮 Math Functions
3. 📜 String Functions
4. 📦 Array Functions
5. 📅 Date Functions
6. 🔧 Type Checking / Conversion Functions

# 1️⃣ 📢 Browser Functions

`alert()`Shows a popup alert

`prompt()`Shows a text box and gets user input

`confirm()`Shows Yes/No popup, returns true/false

`console.log()`Prints to browser console

```
alert("Hello!");
let name = prompt("What is your name?");
let ok = confirm("Are you sure?");
console.log("User said:", ok);
```
# 2️⃣ 🧮 Math Functions

JavaScript provides a built-in `Math` object:

FunctionDescription`Math.round(x)`Rounds to nearest integer

`Math.ceil(x)`Rounds up

`Math.floor(x)`Rounds down

`Math.random()`Random number (0 to \<1)

`Math.max(a,b)`Returns the highest number

`Math.min(a,b)`Returns the lowest number

`Math.pow(a,b)`a to the power of b

`Math.sqrt(x)`Square root

```
console.log(Math.round(4.6));  // 5
console.log(Math.random());   // e.g. 0.38289
console.log(Math.pow(2, 3));  // 8
```
# 3️⃣ 📜 String Functions

These are for manipulating text:

`length`Gets string length

`toUpperCase()`Converts to uppercase

`toLowerCase()`Converts to lowercase

`charAt(index)`Gets character at a position`includes("text")`Checks if string contains text`indexOf("text")`Finds position of text`slice(start, end)`Cuts a part of the string`replace("a", "b")`Replaces text`trim()`Removes spaces from start & end`split("separator")`Splits into array

```
let msg = " Hello World ";
console.log(msg.trim());             // "Hello World"
console.log(msg.toUpperCase());      // " HELLO WORLD "
console.log(msg.includes("World"));  // true
console.log(msg.charAt(1));          // "H"
```
# 4️⃣ 📦 Array Functions

`push(item)`Adds item at the end

`pop()`Removes last item

`shift()`Removes first item

`unshift(item)`Adds item at the start

`length`Returns number of items

`join(",")`Converts array to string

`concat(arr)`Joins arrays

`slice(start, end)`Gets part of array

`splice(start, count)`Removes/adds items

`indexOf(item)`Finds index of item

`includes(item)`Checks if array has item

`forEach()`Loops through array

`map()`Creates a new array with modified values

`ilter()`Filters items based on condition

`reduce()`Reduces array to a single value

```
let fruits = ["apple", "banana", "mango"];
fruits.push("orange");     // ["apple", "banana", "mango", "orange"]
fruits.pop();              // removes "orange"
fruits.forEach(f => console.log(f)); // loops all
```
# 5️⃣ 📅 Date Functions

```
let now = new Date();
console.log(now.toString());       // full date and time
console.log(now.getFullYear());   // year
console.log(now.getMonth());      // month (0 = Jan)
console.log(now.getDate());       // day of the month
console.log(now.getHours());      // hour
```
# 6️⃣ 🔧 Type Checking / Conversion

`typeof x`Returns the type of a variable

`parseInt("123")`Converts string to integer

`parseFloat("3.14")`Converts string to float

`Number("5")`Converts to number

`String(123)`Converts to string

`isNaN(x)`Checks if value is Not a Number

```
let x = "123";
console.log(typeof x);        // "string"
console.log(Number(x));       // 123
console.log(isNaN("abc"));    // true
```
