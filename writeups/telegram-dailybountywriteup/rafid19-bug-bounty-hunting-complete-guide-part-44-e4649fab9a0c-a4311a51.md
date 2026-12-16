# Bug Bounty Hunting — Complete Guide (Part-44)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-44-e4649fab9a0c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817003513/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-44-e4649fab9a0c
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6795 (id 6795)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-44)

4 min readJul 26, 2024

Some important definitions (Starting with “M” alphabet)

- **Main Axis**: In CSS Flexbox, the main axis is the primary axis along which flex items are laid out. It is defined by the `flex-direction` property, and it can be horizontal (row) or vertical (column).
- **Main Thread**: In web development, the main thread is the thread in which the browser’s rendering engine operates. It handles tasks such as parsing HTML, CSS, and executing JavaScript. Performance bottlenecks often occur if long tasks run on the main thread.
- **Markup**: Markup refers to the annotations or codes added to text to define the structure and format of the document. In web development, this usually refers to HTML, which is used to create and structure web pages.
- **MathML**: MathML (Mathematical Markup Language) is an XML-based markup language designed to display mathematical notation and structure on web pages.
- **Media**: In web development, media often refers to various types of content such as images, audio, video, and other multimedia elements that can be included in a web page.
- **Media Query**: Media queries are a feature of CSS that allows styles to be applied based on the characteristics of the device displaying the content, such as screen width, resolution, or orientation. They are used in responsive design to create layouts that adapt to different devices.
- **Metadata**: Metadata is data that provides information about other data. In the context of web development, metadata often refers to information included in HTML `<meta>` tags that provide information about the web page, such as description, keywords, and author.
- **Method**: In programming, a method is a function that is associated with an object or class. It defines behaviors that objects created from a class can perform.
- **Microsoft Edge**: Microsoft Edge is a web browser developed by Microsoft. It replaced Internet Explorer as the default browser in Windows 10 and later versions and is based on the Chromium engine.
- **Microsoft Internet Explorer**: Internet Explorer (IE) was a series of graphical web browsers developed by Microsoft. It was widely used in the past but has been succeeded by Microsoft Edge.
- **Middleware**: Middleware is software that acts as an intermediary layer between different software applications or components, enabling communication and data exchange. It is often used in web servers, databases, and enterprise applications.
- **MIME**: MIME (Multipurpose Internet Mail Extensions) is a standard that extends the format of email messages to support text in character sets other than ASCII, as well as attachments such as audio, video, images, and application programs.
- **MIME Type**: A MIME type is a standard way of classifying file types on the internet. It tells browsers and other clients how to interpret or handle a file. For example, `text/html` for HTML files and `image/png` for PNG images.
- **Minification**: Minification is the process of removing unnecessary characters (such as white spaces, comments, and line breaks) from code files (like JavaScript, CSS, or HTML) to reduce file size and improve loading times.
- **MitM**: MitM stands for “Man-in-the-Middle,” a type of cyberattack where an attacker intercepts and potentially alters the communication between two parties without their knowledge.
- **Mixin**: In programming, a mixin is a class or module that provides methods and properties that can be used by other classes or modules, enabling code reuse without inheritance. They are common in object-oriented languages and frameworks.
- **Mobile First**: Mobile First is a design philosophy and approach where web designs are created initially for mobile devices and then progressively enhanced for larger screens. This ensures that mobile users receive an optimized experience.
- **Modem**: A modem (modulator-demodulator) is a device that modulates and demodulates digital data to and from analog signals for transmission over telephone lines, cable systems, or other communication mediums. It enables internet connectivity.
- **Modularity**: Modularity refers to the design principle of breaking down a system into smaller, interchangeable components or modules, each of which can be developed, tested, and maintained independently. This promotes code reusability and easier maintenance.
- **Mozilla Firefox**: Mozilla Firefox is a free and open-source web browser developed by the Mozilla Foundation. It is known for its speed, privacy features, and support for web standards.
- **Mutable**: In programming, mutable refers to objects or data structures that can be modified after they are created. For example, lists and dictionaries in Python are mutable because you can change their contents.
- **MVC**: MVC stands for Model-View-Controller, a design pattern used in software development to separate an application into three interconnected components: the Model (data and business logic), the View (user interface), and the Controller (input handling and application logic). This separation helps manage complex applications and enhances scalability and maintainability.
