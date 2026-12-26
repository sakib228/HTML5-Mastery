<h1 align="center">HTML MASTERY</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-00-blue?style=for-the-badge" alt="Phase 00">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
   <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner & Intermediate </b><br>
   <b>Goal : Understand semantic HTML elements and learn how to build meaningful, accessible, and well-structured webpages.</b>
</p>



# HTML Mastery
## Phase 00 — Introduction to HTML

* **Level:** Beginner
* **Language:** English + বাংলা
* **Goal:** Understand HTML fundamentals and build a properly structured webpage.

---

## Table of Contents
1. [What is HTML?](#01--what-is-html)
2. [History of HTML](#02--history-of-html)
3. [What is HTML5?](#03--what-is-html5)
4. [HTML vs CSS vs JavaScript](#04--html-vs-css-vs-javascript)
5. [How Websites Work](#05--how-websites-work)
6. [How a Browser Works](#06--how-a-browser-works)
7. [HTML Elements and Tags](#07--html-elements-and-tags)
8. [HTML Attributes](#08--html-attributes)
9. [HTML Comments](#09--html-comments)
10. [HTML File Structure](#10--html-file-structure)
11. [Practice Project](#11--phase-00-practice-project)
12. [Interview Questions](#12--phase-00-interview-questions)
13. [Final Checklist](#13--completion-checklist)

---

## 01 — What is HTML?

### 1.1 English Explanation
HTML stands for **HyperText Markup Language**.
HTML is the standard markup language used to structure content on web pages.
It tells the browser what different pieces of content represent, such as:
- Heading
- Paragraph
- Image
- Link
- List
- Table
- Form

HTML is the foundation of a webpage.

### 1.2 সহজ বাংলা Explanation
HTML-এর পূর্ণরূপ হলো **HyperText Markup Language**।
HTML দিয়ে একটি webpage-এর structure বা কাঠামো তৈরি করা হয়।

যেমন:
- কোনটি heading হবে
- কোনটি paragraph হবে
- কোথায় image থাকবে
- কোন text একটি link হবে
- কোথায় list বা form থাকবে

সহজভাবে: **HTML হলো webpage-এর skeleton বা কাঠামো।**

### 1.3 What Does HyperText Mean?
HyperText is text that contains links to other documents or resources.

**Example:**
```html
<a href="https://www.google.com">Visit Google</a>
```
এখানে link-এ click করলে অন্য একটি webpage-এ যাওয়া যায়।

### 1.4 What Does Markup Language Mean?
A markup language uses tags or markers to describe the structure and meaning of content.

**Example:**
```html
<h1>Welcome to HTML</h1>
<p>This is my first webpage.</p>
```
Here:
- `<h1>` represents a main heading.
- `<p>` represents a paragraph.

### 1.5 Is HTML a Programming Language?
**No.** HTML is a markup language, not a programming language.
A programming language generally supports programming logic such as:
- Variables
- Conditions
- Loops
- Functions
- Calculations

HTML describes the structure and meaning of content. JavaScript is used to add programming logic and interactivity to webpages.

### 1.6 Basic Example
```html
<h1>My First Webpage</h1>
<p>Hello! I am learning HTML.</p>
```

**Expected Output:**
The browser displays:
> **My First Webpage**
> Hello! I am learning HTML.

### 1.7 Real-life Example
Think of a house:

| Technology | House Example |
| :--- | :--- |
| **HTML** | Structure of the house |
| **CSS** | Paint and decoration |
| **JavaScript** | Interactive systems |

HTML defines the structure, CSS controls the appearance, and JavaScript adds behavior.

### 1.8 Interview Questions
* **Q1. What is HTML?**
  HTML is the standard markup language used to structure content on webpages.
* **Q2. What does HTML stand for?**
  HyperText Markup Language.
* **Q3. Is HTML a programming language?**
  No. HTML is a markup language.
* **Q4. What is the purpose of HTML?**
  To define the structure and meaning of webpage content.

---

## 02 — History of HTML

### 2.1 English Explanation
HTML has evolved over time to support richer, more accessible, and more interactive websites.
The web initially focused on sharing linked documents. As web development progressed, HTML gained support for more structured content, multimedia, forms, and modern web applications.

### 2.2 সহজ বাংলা Explanation
HTML শুরু থেকেই modern ছিল না।
প্রথম দিকে webpage ছিল খুব simple। সেখানে মূলত text এবং hyperlink ব্যবহার করা হতো।
Internet-এর ব্যবহার বাড়ার সঙ্গে সঙ্গে HTML-এ নতুন feature যোগ হয়েছে।

### 2.3 HTML History Timeline

| Version / Period | Important Development |
| :--- | :--- |
| **Early HTML** | Basic documents and hyperlinks |
| **HTML 2.0** | Early standardized HTML specification |
| **HTML 3.2** | More webpage features |
| **HTML 4.01** | Improved structure, stylesheets, scripting |
| **XHTML** | HTML using XML-style syntax rules |
| **HTML5** | Modern semantic elements, multimedia, improved forms |
| **HTML Living Standard** | HTML continues to evolve |

### 2.4 Why Did HTML Evolve?
Modern websites need:
- Multimedia support
- Better forms
- Semantic structure
- Accessibility
- Responsive layouts
- Better integration with CSS and JavaScript

### 2.5 Important Note
HTML5 is not a completely separate language from HTML. Modern HTML continues to evolve through ongoing standards work.

### 2.6 Interview Questions
* **Q1. Why has HTML evolved?**
  To support modern web requirements such as multimedia, forms, semantics, and accessibility.
* **Q2. What is XHTML?**
  XHTML is a reformulation of HTML using XML syntax rules.
* **Q3. Is HTML still updated?**
  Yes. Modern HTML continues to evolve.

---

## 03 — What is HTML5?

### 3.1 English Explanation
HTML5 commonly refers to the major generation of HTML that introduced or popularized important modern web features.
Examples include:
- Semantic elements
- Native audio and video
- Improved form input types
- Better document structure

Today, HTML is maintained as an evolving standard.

### 3.2 সহজ বাংলা Explanation
HTML5 বলতে সাধারণভাবে modern HTML-এর গুরুত্বপূর্ণ feature-গুলোকে বোঝানো হয়।
HTML5-এর মাধ্যমে webpage-এ semantic structure, audio, video এবং নতুন form input type ব্যবহার করা সহজ হয়েছে।

### 3.3 Semantic Elements
Semantic elements describe the meaning of content.

```html
<header>
  <h1>My Website</h1>
</header>

<nav>
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

<main>
  <article>
    <h2>About HTML</h2>
    <p>HTML structures webpage content.</p>
  </article>
</main>

<footer>
  <p>Copyright information</p>
</footer>
```

**Important semantic elements:**
- `<header>`
- `<nav>`
- `<main>`
- `<section>`
- `<article>`
- `<aside>`
- `<footer>`

### 3.4 Audio Element
```html
<audio controls>
  <source src="audio.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```
The `controls` attribute displays audio controls.

### 3.5 Video Element
```html
<video controls width="400">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video.
</video>
```

### 3.6 Improved Form Input Types
```html
<form>
  <label for="email">Email:</label>
  <input type="email" id="email" name="email">

  <label for="date">Date:</label>
  <input type="date" id="date" name="date">

  <button type="submit">Submit</button>
</form>
```

### 3.7 HTML5 Document Declaration
```html
<!DOCTYPE html>
```
This declaration tells the browser to use standards mode. It is not an HTML tag.

### 3.8 Interview Questions
* **Q1. What is HTML5?**
  HTML5 commonly refers to the major modern generation of HTML and its features.
* **Q2. Name some HTML5-related features.**
  Semantic elements, native audio/video, and improved form input types.
* **Q3. What is the purpose of `<!DOCTYPE html>`?**
  It declares the document type and helps the browser use standards mode.

---

## 04 — HTML vs CSS vs JavaScript

### 4.1 English Explanation
HTML, CSS, and JavaScript are the three core technologies commonly used to build websites:
- **HTML** defines structure.
- **CSS** controls presentation.
- **JavaScript** adds logic and behavior.

### 4.2 সহজ বাংলা Explanation
একটি website তৈরি করতে সাধারণত তিনটি technology একসঙ্গে কাজ করে:
- **HTML** বলে content কী এবং কোথায় থাকবে।
- **CSS** বলে content দেখতে কেমন হবে।
- **JavaScript** বলে user interaction হলে কী ঘটবে।

### 4.3 Comparison Table

| HTML | CSS | JavaScript |
| :--- | :--- | :--- |
| **Structure** | **Design** | **Behavior** |
| Heading | Color | Button click |
| Paragraph | Font size | Form validation |
| Image | Layout | Dynamic content |
| Link | Spacing | API request |

### 4.4 Example

**HTML:**
```html
<button id="helloButton">Click Me</button>
<p id="message"></p>
```

**CSS:**
```css
button {
  background-color: royalblue;
  color: white;
  padding: 10px 16px;
  border: none;
  border-radius: 6px;
}
```

**JavaScript:**
```javascript
const button = document.querySelector("#helloButton");
const message = document.querySelector("#message");

button.addEventListener("click", function () {
  message.textContent = "Hello! You clicked the button.";
});
```

### 4.5 How It Works
1. HTML creates the button and paragraph.
2. CSS styles the button.
3. JavaScript listens for a click.
4. When clicked, JavaScript updates the paragraph.

### 4.6 Interview Questions
* **Q1. What is the role of HTML?**
  To structure webpage content.
* **Q2. What is the role of CSS?**
  To style and arrange webpage elements.
* **Q3. What is the role of JavaScript?**
  To add logic and interactivity.
* **Q4. Can a website work without JavaScript?**
  Yes. Many static websites work with HTML and CSS alone.

---

## 05 — How Websites Work

### 5.1 English Explanation
A website is a collection of web pages and resources that users access through a browser.
When you visit a website, your browser communicates with a server to request resources such as:
- HTML
- CSS
- JavaScript
- Images
- Fonts

### 5.2 সহজ বাংলা Explanation
তুমি browser-এ কোনো website-এর address লিখলে browser সেই website-এর server-এর সঙ্গে যোগাযোগ করে।
Server প্রয়োজনীয় file বা response পাঠায়।
Browser সেই file process করে webpage দেখায়।

### 5.3 Important Terms

| Term | Meaning |
| :--- | :--- |
| **Client** | A system requesting resources |
| **Server** | A system responding to requests |
| **URL** | Address of a resource |
| **DNS** | Helps resolve domain names |
| **HTTP** | Communication protocol |
| **HTTPS** | HTTP secured using TLS |
| **Browser** | Software used to access websites |

### 5.4 Website Request Flow

```text
User
  |
  v
Browser
  |
  v
DNS Resolution
  |
  v
Web Server
  |
  v
HTTP Response
  |
  v
HTML / CSS / JavaScript
  |
  v
Browser Processes Resources
  |
  v
Webpage Displayed
```

### 5.5 Step-by-Step Explanation
* **Step 1: Enter URL** — The user enters a website address (e.g., `https://example.com`).
* **Step 2: DNS Resolution** — The browser or operating system uses DNS to resolve the domain name to an IP address.
* **Step 3: Connect to Server** — The browser establishes a connection to the server. For HTTPS, a secure TLS connection is established.
* **Step 4: Send HTTP Request** — The browser requests a resource.
* **Step 5: Receive HTTP Response** — The server sends a response containing HTML or other data.
* **Step 6: Load Additional Resources** — The browser requests CSS, JavaScript, images, and fonts.
* **Step 7: Render the Webpage** — The browser processes the resources and displays the webpage.

### 5.6 Static vs Dynamic Website

**Static Website**
A static website serves stored files directly.
*Examples:* Personal portfolio, simple documentation website.

**Dynamic Website**
A dynamic website generates or updates content based on user input, database information, authentication, or application logic.
*Examples:* Online banking application, social media platform, e-commerce website.

### 5.7 Frontend vs Backend
* **Frontend:** The user-facing part of a website.
* **Backend:** Server-side logic, authentication, data processing, and database operations.

HTML is mainly used for frontend structure.

### 5.8 Interview Questions
* **Q1. What happens when you enter a URL?**
  The browser locates the server, sends a request, receives a response, and processes the resources.
* **Q2. What is DNS?**
  DNS helps map domain names to IP addresses.
* **Q3. What is a server?**
  A system or service that responds to client requests.
* **Q4. What is the difference between frontend and backend?**
  Frontend handles the user-facing interface; backend handles server-side operations.

---

## 06 — How a Browser Works

### 6.1 English Explanation
A web browser is software that retrieves web resources, interprets them, and displays web pages. It processes HTML, CSS, and JavaScript using different browser components.

### 6.2 সহজ বাংলা Explanation
Browser শুধু website download করে না। Browser HTML, CSS এবং JavaScript process করে webpage তৈরি করে এবং screen-এ দেখায়।

### 6.3 Simplified Browser Rendering Process

```text
HTML ──> HTML Parsing ──> DOM Tree  ──┐
                                      ├──> Render Tree ──> Layout ──> Paint ──> Compositing ──> Webpage Display
CSS  ──> CSS Parsing  ──> CSSOM     ──┘
```

### 6.4 HTML Parsing
The browser reads HTML and builds the DOM tree.

### 6.5 What is DOM?
**DOM** stands for **Document Object Model**.
The browser represents an HTML document as a tree of objects. JavaScript can use the DOM to read or update webpage content.

### 6.6 DOM Example

**HTML:**
```html
<body>
  <h1>My Website</h1>
  <p>Hello World</p>
</body>
```

**Simplified DOM:**
```text
Document
└── html
    ├── head
    └── body
        ├── h1
        │   └── "My Website"
        └── p
            └── "Hello World"
```

### 6.7 What is CSSOM?
**CSSOM** stands for **CSS Object Model**. It is the browser's structured representation of CSS rules.
- **DOM** represents document structure.
- **CSSOM** represents styling rules.

### 6.8 Render Tree
The browser combines relevant DOM and CSS information to determine what should be rendered.

### 6.9 Layout
The browser calculates the size and position of elements.

### 6.10 Paint
The browser draws visual content such as text, colors, borders, images, and shadows.

### 6.11 Compositing
The browser combines different visual layers before displaying them.

### 6.12 JavaScript and DOM
```html
<p id="demo">Original Text</p>

<script>
  const paragraph = document.querySelector("#demo");
  paragraph.textContent = "Updated by JavaScript";
</script>
```
JavaScript selects the paragraph and updates its text through the DOM.

### 6.13 Interview Questions
* **Q1. What is a browser?**
  Software that retrieves and displays web content.
* **Q2. What is DOM?**
  A tree-like object representation of an HTML document.
* **Q3. What is CSSOM?**
  A structured representation of CSS rules.
* **Q4. What is layout?**
  The process of calculating element sizes and positions.
* **Q5. What is paint?**
  The process of drawing visual content.

---

## 07 — HTML Elements and Tags

### 7.1 English Explanation
An **HTML tag** is markup written inside angle brackets.
An **HTML element** is a complete HTML unit that generally consists of:
- Start tag
- Content
- End tag

Some elements are void and do not have an end tag.

### 7.2 সহজ বাংলা Explanation
HTML tag হলো angle bracket-এর মধ্যে লেখা markup। Example: `<p>`
Element হলো সম্পূর্ণ HTML unit। Example: `<p>Hello HTML</p>`

### 7.3 Tag vs Element
```html
<p>Hello HTML</p>
```

| Part | Meaning |
| :--- | :--- |
| `<p>` | Opening tag |
| `Hello HTML` | Content |
| `</p>` | Closing tag |
| `<p>Hello HTML</p>` | Paragraph element |

### 7.4 Opening Tag vs Closing Tag
```html
<h1>Welcome</h1>
```
* **Opening tag:** `<h1>`
* **Closing tag:** `</h1>` (Closing tag-এর নামের আগে `/` থাকে।)

### 7.5 Paired Elements
Paired elements সাধারণত opening এবং closing tag দিয়ে content wrap করে।
```html
<p>This is a paragraph.</p>
<strong>Important text</strong>
```

### 7.6 Void Elements
Void elements cannot contain child content and do not have closing tags.

**Examples:**
```html
<br>
<hr>
<img src="photo.jpg" alt="A photo">
<input type="text">
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
```
HTML-এ void elements-এর closing tag লেখা হয় না।
* **Incorrect:** `<br></br>`
* **Correct:** `<br>`

### 7.7 Nesting Elements
Nesting means placing one element inside another.

**Correct:**
```html
<p>This is <strong>important</strong> text.</p>
```

**Incorrect:**
```html
<p><strong>Important text</p></strong>
```
> **Rule:** Close nested elements in the reverse order in which they were opened.

### 7.8 Common HTML Tags

| Tag | Purpose |
| :--- | :--- |
| `<html>` | Root element |
| `<head>` | Metadata |
| `<title>` | Document title |
| `<body>` | Main webpage content |
| `<h1>`–`<h6>` | Headings |
| `<p>` | Paragraph |
| `<a>` | Hyperlink |
| `<img>` | Image |
| `<ul>` | Unordered list |
| `<ol>` | Ordered list |
| `<li>` | List item |
| `<div>` | Generic block container |
| `<span>` | Generic inline container |
| `<strong>` | Strong importance |
| `<em>` | Emphasis |
| `<br>` | Line break |
| `<hr>` | Thematic break |
| `<form>` | Form |
| `<input>` | Input control |
| `<button>` | Button |
| `<table>` | Table |
| `<tr>` | Table row |
| `<th>` | Header cell |
| `<td>` | Data cell |
| `<header>` | Header content |
| `<nav>` | Navigation section |
| `<main>` | Main content |
| `<section>` | Thematic section |
| `<article>` | Independent content |
| `<footer>` | Footer content |

### 7.9 Block and Inline Elements
Many elements are traditionally described as block-level or inline based on their default CSS display behavior.
* **Block examples:** `<div>`, `<p>`, `<h1>`
* **Inline examples:** `<span>`, `<a>`, `<strong>`

*(Note: This is related to CSS display behavior. CSS can change how elements are displayed.)*

### 7.10 Common Mistakes
- Forgetting closing tags.
- Incorrectly nesting elements.
- Using `<br>` repeatedly for layout spacing.
- Using headings only for their visual size.
- Using `<div>` for everything.

### 7.11 Interview Questions
* **Q1. What is an HTML tag?**
  Markup written inside angle brackets.
* **Q2. What is an HTML element?**
  A complete HTML unit.
* **Q3. What is a void element?**
  An element that cannot contain content and has no closing tag.
* **Q4. What is nesting?**
  Placing one element inside another.

---

## 08 — HTML Attributes

### 8.1 English Explanation
HTML attributes provide additional information about an element. They are usually written inside the opening tag as a name-value pair.

### 8.2 সহজ বাংলা Explanation
Attribute কোনো HTML element সম্পর্কে extra information দেয় অথবা তার configuration নির্ধারণ করে।

**Example:**
```html
<a href="https://example.com">Visit Example</a>
```
Here:
- `href` is the attribute name.
- `https://example.com` is the attribute value.

### 8.3 Attribute Syntax
```html
<tagname attribute="value">Content</tagname>
```
**Example:**
```html
<img src="profile.jpg" alt="My profile photo" width="200">
```

### 8.4 Common Attributes

| Attribute | Purpose |
| :--- | :--- |
| `id` | Unique identifier |
| `class` | Groups elements |
| `style` | Inline CSS |
| `title` | Advisory information |
| `href` | Link destination |
| `src` | Resource source |
| `alt` | Alternative text |
| `width` | Width hint |
| `height` | Height hint |
| `target` | Where to open a link |
| `rel` | Relationship information |
| `type` | Type information |
| `name` | Name used by forms |
| `value` | Value of a control |
| `placeholder` | Input hint |
| `required` | Requires a value |
| `disabled` | Disables a control |
| `lang` | Language |
| `data-*` | Custom data attribute |

### 8.5 `id` vs `class`
```html
<h1 id="main-title">My Website</h1>
<p class="description">First paragraph</p>
<p class="description">Second paragraph</p>
```
* **`id`:** Should be unique within the document.
* **`class`:** Can be reused on multiple elements.

### 8.6 Boolean Attributes
Boolean attributes are `true` when present and `false` when absent.
```html
<input type="text" required>
<button disabled>Unavailable</button>
```
> **Important:** Writing `<input required="false">` still means `required` is present and therefore `true`. To make it `false`, remove the attribute completely.

### 8.7 Common Mistakes
- Forgetting quotation marks around values.
- Reusing the same `id`.
- Writing attributes in closing tags.
- Using meaningless `alt` text.
- Thinking `required="false"` disables the attribute.

### 8.8 Interview Questions
* **Q1. What is an HTML attribute?**
  Additional information or configuration provided to an element.
* **Q2. What is the difference between `id` and `class`?**
  An `id` identifies one element uniquely; a `class` can be shared.
* **Q3. What is a boolean attribute?**
  An attribute whose presence represents true and absence represents false.

---

## 09 — HTML Comments

### 9.1 English Explanation
HTML comments are notes in the source code that are not displayed as normal webpage content.

### 9.2 সহজ বাংলা Explanation
HTML comment হলো code-এর মধ্যে developer-এর জন্য লেখা note। Browser comment-কে webpage-এর visible content হিসেবে দেখায় না।

### 9.3 Syntax
```html
<!-- This is an HTML comment -->
```

### 9.4 Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>Comment Example</title>
</head>
<body>

  <!-- Main heading -->
  <h1>Hello World</h1>

  <!-- Introduction paragraph -->
  <p>This is my webpage.</p>

</body>
</html>
```

### 9.5 Temporarily Commenting Out Code
```html
<!--
<p>This paragraph is temporarily disabled.</p>
-->
```

### 9.6 Important Notes
- Comments are not displayed as normal page content.
- Comments can be seen in the page source (`Ctrl + U` or Inspect Element).
- Never store passwords or private information in comments.
- HTML comments cannot be nested reliably.
- Avoid using `--` inside comment content.

### 9.7 Interview Questions
* **Q1. What is an HTML comment?**
  A source-code note that is not rendered as normal page content.
* **Q2. Can users see HTML comments?**
  Yes. They can inspect the page source.
* **Q3. What is the syntax?**
  `<!-- Comment -->`

---

## 10 — HTML File Structure

### 10.1 English Explanation
A valid HTML document has a basic structure that helps browsers identify the document, metadata, and visible content.

### 10.2 সহজ বাংলা Explanation
HTML file-এর একটি standard structure থাকে। এই structure browser-কে বুঝতে সাহায্য করে:
- Document কোথা থেকে শুরু
- Metadata কোথায় থাকবে
- Webpage-এর content কোথায় থাকবে

### 10.3 HTML5 Boilerplate
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My First Webpage</title>
</head>
<body>

  <h1>Hello, HTML!</h1>
  <p>This is my first webpage.</p>

</body>
</html>
```

### 10.4 Explanation of Each Part
* **`<!DOCTYPE html>`**: Declares the document type and helps the browser use standards mode. It is not an HTML element.
* **`<html lang="en">`**: The root element of the document. The `lang` attribute identifies the primary language (For a Bangla page, use `<html lang="bn">`).
* **`<head>`**: Contains metadata and resource information. Most content inside `<head>` is not displayed as normal webpage content.
* **`<meta charset="UTF-8">`**: Declares the character encoding. UTF-8 supports almost all characters, including Bangla.
* **Viewport Meta Tag (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`)**: Helps the page adapt to the device's screen size.
* **`<title>`**: Defines the document title, which appears in the browser tab.
* **`<body>`**: Contains the main visible webpage content.

### 10.5 Recommended File Structure
```text
my-first-website/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    └── profile.jpg
```
*(For a beginner project, you can start with only `index.html`.)*

### 10.6 Connecting CSS
Inside `<head>`:
```html
<link rel="stylesheet" href="css/style.css">
```

### 10.7 Connecting JavaScript
Before the closing `</body>`:
```html
<script src="js/script.js"></script>
```
Or use `defer` inside the `<head>`:
```html
<script src="js/script.js" defer></script>
```
*(The `defer` attribute allows the browser to download the script while parsing HTML and execute it after parsing is complete.)*

### 10.8 Common Mistakes
- Forgetting `<!DOCTYPE html>`.
- Missing the `lang` attribute.
- Forgetting UTF-8 charset.
- Putting visible content inside `<head>`.
- Forgetting the viewport meta tag.
- Using incorrect file paths.
- Using multiple `<main>` elements for the same main content.

---

## 11 — Phase 00 Practice Project

### Project: Personal Profile Webpage
Create a webpage about yourself using HTML.

#### Requirements
Your webpage must contain:
1. Your name
2. A short introduction
3. Education
4. Skills
5. Hobbies
6. GitHub profile link
7. Email link
8. Header (`<header>`)
9. Main content (`<main>`)
10. Footer (`<footer>`)

#### Complete Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Profile</title>
</head>
<body>

  <header>
    <h1>Md. Sakib Hossain</h1>
    <p>CSE Student | Frontend Developer</p>
  </header>

  <main>

    <section>
      <h2>About Me</h2>
      <p>
        Hello! I am learning web development
        and enjoy solving programming problems.
      </p>
    </section>

    <section>
      <h2>Education</h2>
      <p>B.Sc. in Computer Science and Engineering</p>
    </section>

    <section>
      <h2>Skills</h2>
      <ul>
        <li>HTML</li>
        <li>CSS</li>
        <li>JavaScript</li>
      </ul>
    </section>

    <section>
      <h2>Hobbies</h2>
      <ol>
        <li>Programming</li>
        <li>Learning new technology</li>
        <li>Teaching</li>
      </ol>
    </section>

    <section>
      <h2>Contact</h2>
      <p>
        GitHub:
        <a
          href="https://github.com/"
          target="_blank"
          rel="noopener noreferrer"
        >
          Visit my GitHub
        </a>
      </p>

      <p>
        Email:
        <a href="mailto:hello@example.com">
          hello@example.com
        </a>
      </p>
    </section>

  </main>

  <footer>
    <p>&copy; 2026 My Profile</p>
  </footer>

</body>
</html>
```
*(Replace the example GitHub and email values with your own.)*

---

## 12 — Phase 00 Interview Questions

### Basic Questions
* **Q1. What is HTML?**
  HTML is the standard markup language used to structure webpage content.
* **Q2. What does HTML stand for?**
  HyperText Markup Language.
* **Q3. Is HTML a programming language?**
  No. HTML is a markup language.
* **Q4. What is a tag?**
  Markup written inside angle brackets.
* **Q5. What is an element?**
  A complete HTML unit.
* **Q6. What is an attribute?**
  Additional information or configuration provided to an element.
* **Q7. What is a void element?**
  An element that cannot contain content and has no closing tag.
* **Q8. What is the DOM?**
  A tree-like object representation of an HTML document.
* **Q9. What is the purpose of `<!DOCTYPE html>`?**
  It declares the document type and helps the browser use standards mode.
* **Q10. What is the purpose of the `<title>` tag?**
  It defines the document title.

### Intermediate Questions
* **Q11. What is the difference between HTML and HTML5?**
  HTML is the general markup language; HTML5 commonly refers to the major modern generation and its features.
* **Q12. What is the difference between `id` and `class`?**
  An `id` should be unique; a `class` can be reused.
* **Q13. What is semantic HTML?**
  HTML that uses meaningful elements to describe the purpose of content.
* **Q14. What is the difference between `<head>` and `<body>`?**
  `<head>` contains metadata and resource information; `<body>` contains the main webpage content.
* **Q15. What happens when a browser loads HTML?**
  The browser parses the HTML, builds the DOM, processes CSS and JavaScript, and renders the page.

---

## 13 — Completion Checklist
- [ ] I understand what HTML is.
- [ ] I know why HTML is called a markup language.
- [ ] I understand HTML vs HTML5.
- [ ] I can explain HTML, CSS, and JavaScript.
- [ ] I understand how websites work.
- [ ] I understand the basic browser rendering process.
- [ ] I know the difference between tags and elements.
- [ ] I can identify void elements.
- [ ] I understand nesting.
- [ ] I understand HTML attributes.
- [ ] I can use HTML comments.
- [ ] I can write a valid HTML document.
- [ ] I completed the personal profile webpage.

---

> **Phase 00 Completed!**
> You have learned the fundamental concepts of HTML.
> **Next Phase:** HTML Text Formatting, Links, Lists, Images, and Multimedia.
