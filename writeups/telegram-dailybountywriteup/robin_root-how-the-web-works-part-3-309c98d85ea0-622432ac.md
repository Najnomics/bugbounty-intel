# How The Web Works [Part 3]

- **Source URL:** https://medium.com/@robin_root/how-the-web-works-part-3-309c98d85ea0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142523/https://medium.com/@robin_root/how-the-web-works-part-3-309c98d85ea0
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11160 (id 11160)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 💻How The Web Works \[Part 3\]

***link Room*** — [https://tryhackme.com/room/howwebsiteswork](https://tryhackme.com/room/howwebsiteswork)

## How Websites Work

When you visit a website, your browser (like Safari or Google Chrome) sends a request to a web server asking for information about the page you want. The server is a computer somewhere else that handles your requests and replies with the data your browser uses to display the page.

### Two Main Components of a Website

- **Front End (Client-Side)** — How the page looks and is rendered in your browser. This includes:
- HTML: the page structure
- CSS: styling and layout
- JavaScript: interactivity
- **Back End (Server-Side)** — The server that receives your request, processes it, and returns data. This can involve:
- a database to store user data or content
- business logic to handle requests
- producing data to be shown in the browser

### **What Happens When You Enter a URL?**

1. You type the website address in the browser.
2. The browser sends a request to the server hosting the site.
3. The server processes the request and sends back the necessary data (usually HTML/CSS/JS).
4. The browser reads and renders the page for you.

**Answer the questions below**

What term best describes the component of a web application rendered by your browser? **Front End**


## HTML

### Websites are primarily created using:

- **HTML**, to build websites and define their structure
- **CSS**, to make websites look pretty by adding styling options
- **JavaScript**, to implement complex features on pages using interactivity

### HTML: the language of the pages

- Hyper Text Markup Language (HTML) is the language websites are written in. Elements (also known as tags) are the building blocks of HTML pages and tell the browser how to display content.
- The code snippet below shows a simple HTML document, whose structure is the same for every website:

```
<!DOCTYPE html>
<html>
  <head>
    <title>Example Page</title>
  </head>
  <body>
    <h1>Welcome to my website</h1>
    <p>This is a simple paragraph.</p>
  </body>
</html>
```
### The HTML structure: main components

- The `<!DOCTYPE html>` defines that the page is an HTML5 document. This helps with standardization across different browsers and tells the browser to use HTML5 to interpret the page.
- The `<html>` element is the root element of the HTML page — all other elements come after this element.
- The `<head>` element contains information about the page (such as the page title).
- The `<body>` element defines the HTML document's body; only content inside of the body is shown in the browser.
- The `<h1>` element defines a large heading.
- The `<p>` element defines a paragraph.

### Other common HTML elements

- Tags for various content:
- `<button>` for clickable buttons
- `<img>` for images
- Lists (e.g., `<ul>`, `<ol>`, `<li>`)
- Tags can have attributes to customize behavior or styling, for example:
- `class` attribute to apply CSS styles:
`<p class="bold-text">`
- `src` attribute to specify an image location:
`<img src="img/cat.jpg">`
- An element can have multiple attributes, e.g.
`<p attribute1="value1" attribute2="value2">`

### IDs vs. classes

- id attribute (e.g., `<p id="example">`) is unique to the element. It must be unique within the page and is often used for precise styling or JavaScript targeting.
- class attribute can be shared by multiple elements ( `<p class="bold-text">`). It’s useful for applying the same styling to a group of elements.
- \> **Resources HTML Learn** [https://html.com/](https://html.com/)

**Answer the questions below**

One of the images on the cat website is broken — fix it, and the image will reveal the hidden text answer! ? **HTMLHERO**


Add a dog image to the page by adding another img tag (\<img>) on line 11. The dog image location is img/dog-1.png. What is the text in the dog image? **DOGHTML**


## JavaScript

- JavaScript is one of the most popular coding languages in the world and it enables pages to become interactive.
- HTML builds the structure and content of a page.
- JavaScript controls the functionality and interactivity of web pages. Without JS, pages would be static.

### How JavaScript is added to a page

- You can place JS code directly in the page using `<script>` tags.
- Or you can include an external file and load it with the `src` attribute:

`<script src="/location/of/javascript_file.js"></script>`
### A simple example: updating content

- The following code finds an HTML element with the id `"demo"` and changes its contents to `"Hack the Planet"`:

`document.getElementById("demo").innerHTML = "Hack the Planet";`
### Interactivity with events

- HTML elements can have events like `onclick` or `onhover` that run JavaScript when the event happens.
- Example: changing text when a button is clicked

`<button onclick='document.getElementById("demo").innerHTML = "Button Clicked";'>Click Me!</button>`
- **Note:** onclick events can also be defined inside a JavaScript script block, not only on the element itself.

### Quick recap

- HTML structures the page.
- CSS (not covered here) styles the page.
- JavaScript adds interactivity and dynamic behavior.
- JavaScript can be inline or loaded from an external file.
- Events (like `onclick`) trigger JS code in response to user actions.

**Answer the questions below**

Click the “View Site” button on this task. On the right-hand side, add JavaScript that changes the demo element’s content to “Hack the Planet” ? **JSISFUN**


## Sensitive Data Exposure

- **Description:** Occurs when a website does not protect sensitive information in clear text for the end-user, often found in the frontend code.

### Why it happens

- Websites are built from HTML, JavaScript, and CSS, and users can view this code via “View Page Source” or developer tools.
- Developers may leave sensitive data exposed in:
- HTML comments containing temporary credentials
- Hidden links to private parts of the application
- JavaScript variables containing sensitive data
- API keys or passwords embedded in the code

### Potential examples

- HTML comments with temporary login credentials
- Hidden links that lead to admin or sensitive areas
- API keys or passwords stored in inline JavaScript
- Credentials embedded in code that could grant backend access

### How it impacts security

- An attacker could use exposed data to access parts of the application or other sensitive information.
- It may facilitate attacks like unauthenticated sessions, data interception, or trust erosion.

### Simple checklist for testing (developers and security practitioners)

1. Open the page and use “View Page Source” or Developer Tools.
2. Look for:

- HTML comments containing passwords or temporary credentials
- Values stored directly in JavaScript
- Hidden links or unrounded paths to sensitive areas
- API keys or secrets in inline JavaScript or source files

1. Ensure sensitive data is separated from the client and handled server-side only.
2. Remove any sensitive data from the source before publishing. Practices include:

- Use environment variables on the server
- Do not include keys in JavaScript files delivered to the browser
- Encrypt or securely store sensitive data as needed

### Important notes

- Data present in the page source is not inherently safe; it may be publicly visible.
- Protecting sensitive data requires server-side controls and secure configuration, not just client-side protections.

**Answer the questions below**

View the website on [this link](https://static-labs.tryhackme.cloud/sites/howwebsiteswork/html_data_exposure/). What is the password hidden in the source code? **testpasswd**


## HTML Injection

- **Description:** HTML Injection occurs when unfiltered user input is displayed on the page. If a website fails to sanitize user input, that input can be used to inject HTML or JavaScript into a vulnerable site.
- ***Summary*:** The user controls what is displayed on the page, so they can inject HTML or JavaScript tags into the input field.

### Why this happens

- Websites accept input from users and display it in the frontend.
- If inputs are not cleaned of HTML or JavaScript, they will be rendered as-is on the page.

### Simple example to illustrate the issue

```
<input type="text" id="name" />
<div id="greeting"></div>
<script>
  const name = document.getElementById('name').value;
  document.getElementById('greeting').innerHTML = "Hello, " + name;
</script>
```
- If a user types: `<h1>Hacked!</h1>`, it will be rendered as actual HTML on the page instead of plain text.

### How to prevent HTML Injection

- *Input sanitisation*: Remove HTML tags or script content from user input before displaying it.
- *Output encoding*: Convert special characters to safe entities, e.g.:
- `<` -> `<`
- `>` -> `>`
- `&` -> `&`
- *Avoid using* *innerHTML*
- Setting text only with `textContent` or `createTextNode`
- Manipulating the DOM without injecting raw HTML
- *Input restrictions*: Enforce allowed input (characters, length, patterns, etc.).
- *Disable executable content*: When necessary to render HTML, use trusted sanitisation libraries and ensure strict policies.

**Answer the questions below**

View the website on this task and inject HTML so that a malicious link to [http://hacker.com](http://hacker.com) is shown. ? **HTML\_INJ3CTI0N**


### — — —— — — — — — — — — The End — — — — — — — — — — — —

```
# Thank you for reading, I hope you benefit from the article. 
✍ Written by Mohamed Hamdi ✎ Robin_Root
```
