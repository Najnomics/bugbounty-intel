# DOM-Based XSS in AngularJS LAB EN

- **Source URL:** https://medium.com/@daboss7er/dom-xss-angularjs-expression-lab-en-f5f0986d064f
- **Fetched from:** https://medium.com/feed/@daboss7er
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*بسم الله الرحمن الرحيم*

هناك نسخه للمقاله بالعربيه

**A practical walkthrough of a PortSwigger lab, from understanding AngularJS Expressions to the Function Constructor.**

### Introduction

In this article, we’re going to explore a DOM-Based XSS vulnerability involving the AngularJS library and solve a lab from PortSwigger Web Security Academy.

Instead of simply using and memorizing the Payload, we’ll try to understand the idea behind it, how AngularJS handles Expressions, and how the Function Constructor can be used to execute JavaScript.

We’ll start by understanding the basic concepts and then connect them to understand the Payload used in this lab.

### 1. Understanding the Vulnerability

The vulnerability involves a JavaScript library called **AngularJS**, developed by Google.

Note: Official support for AngularJS ended on December 31, 2021. Google announced the end of its long-term support in January 2022, meaning the framework no longer receives official support or updates.

The lab contains a vulnerability in the search functionality. We can observe that the website uses AngularJS and that the search input is reflected within a region processed by AngularJS.

Let’s start by looking at the Payload and then understand how it works:

`{{$on.constructor('alert(1)')()}}`
But before understanding the Payload, let’s experiment with AngularJS first.

### 2. Setting Up AngularJS

First, we need to include the AngularJS library by adding the following code inside the head tag:

\<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js">\</script>

Then, to tell the HTML document that we want to use AngularJS, we’ll add the ng-app directive to the body tag:

\<body ng-app>

The ng-app attribute is a directive that defines the region where AngularJS will operate.

This allows AngularJS to recognize and evaluate Expressions written like this:

`{{1 + 1}}`
The result will be:

2

Now we understand how to prepare a page to use AngularJS.

Before understanding the Payload, we need to learn two things: how to invoke a Function immediately and what the constructor property is, since we'll use both concepts later.

### 3. How Can We Make a Function Invoke Itself?

One way to do this is to wrap a Function inside parentheses and add another pair of parentheses at the end, like this:

`(function test() {`    `return console.log("Test");`
})();

This technique is called an **Immediately Invoked Function Expression (IIFE)**.

The Function is invoked immediately when the Expression is evaluated.

### 4. What Is the constructor Property?

The constructor property references the Function responsible for creating an Object of a particular type.

For example:

let arr = \[1, 2, 3, 4, 5\];

Here, arr is an Array.

console.log(arr.constructor);

The Console will display the Array Constructor.

Since constructor references the Function responsible for creating this type of Object, what if we used it to create another Array?

For example:

console.log(arr.constructor(4, 5, 6));

The result will be:

\[4, 5, 6\]

That’s an interesting idea. What if we had a variable containing a Function and wanted to use its Constructor to create another Function?

For example:

```
let fun = function() {
    console.log("Test");
};
```
Now, let’s try:

`fun.constructor('console.log("XSS")');`
The Constructor will create a new Function containing the code we passed to it, but the Function hasn’t been executed yet.

So, how do we execute it?

`fun.constructor('console.log("XSS")')();`
Here, we added another pair of parentheses at the end to invoke the newly created Function immediately.

In other words, we passed code to the Function Constructor, which created a new Function containing that code, and then we invoked it.

### 5. How Can We Identify the Functions Available on the Website?

Now we want to understand what Functions are available within the AngularJS Scope.

First, we’ll open the page source and inspect the HTML elements to find an element with an ID.

For example:

\<p id="pr">Example\</p>

The Paragraph has an ID of pr, so we'll write the following code in the browser Console:

`var scope = angular.element(document.getElementById('pr')).scope();`
This attempts to retrieve the Scope associated with that element, provided that the element is linked to AngularJS and Scope debugging information is available.

What if the element doesn’t have an ID but has a Class instead?

For example:

\<p class="blog-post">Example\</p>

We can use:

`var scope = angular.element(document.querySelector('.blog-post')).scope();`
After that, we’ll type:

scope.

The Console may display autocomplete suggestions for the Properties and Functions available on the Scope. Among them, we can find Functions whose names start with $.

For example:

scope.$eval

Or:

scope.$on

Both are Methods available on the AngularJS Scope object.

Note: Whether the Scope is accessible depends on AngularJS debugging settings. Not every HTML element is necessarily associated with a Scope.

### 6. Applying These Concepts to the Payload

The Payload used in this lab is:

`{{$on.constructor('alert(1)')()}}`
Let’s break it down step by step.

**First:**

`{{ }}`
We use these curly braces because AngularJS recognizes the content inside them as an AngularJS Expression and evaluates it.

**Second:**

$on

We choose the $on Function, which is a Method available on the AngularJS Scope object.

**Third:**

.constructor

Here, we access the Function Constructor through $on.

Since $on is a Function, its Constructor is the built-in JavaScript Function Constructor.

**Fourth:**

`('alert(1)')`
Here, we pass the code that we want the newly created Function to execute.

The Function Constructor creates a new Function containing:

alert(1);

**Fifth:**

()

We add these parentheses at the end to invoke the newly created Function immediately.

Therefore, the complete Payload is:

`{{$on.constructor('alert(1)')()}}`
This allows us to create a new Function containing our Payload and invoke it immediately, resulting in JavaScript execution.

And that’s it! The lab is solved.

### Conclusion

In this lab, we learned how AngularJS handles Expressions and how we can access the Function Constructor through a Function available on the Scope.

We also understood the difference between creating a new Function and invoking it, and how these concepts work together to explain the Payload used in this lab.

**The most important thing: Don’t just memorize the Payload. Understand every part of it, because understanding the underlying concept will help you approach different scenarios in the future.**

### References

Writen

❤ — \_ — :)
