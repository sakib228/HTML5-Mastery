# Phase 08 — Semantic HTML5

- **Level:** Beginner to Intermediate
- **Folder:** `08-Semantic-HTML/`
- **Goal:** Understand semantic HTML elements and learn how to build meaningful, accessible, and well-structured webpages.

---

## Table of Contents

1. [What is Semantic HTML?](#01-what-is-semantic-html)
2. [Non-Semantic vs Semantic](#02-non-semantic-vs-semantic)
3. [Header Element](#03-header-element)
4. [Nav Element](#04-nav-element)
5. [Main Element](#05-main-element)
6. [Section Element](#06-section-element)
7. [Article Element](#07-article-element)
8. [Aside Element](#08-aside-element)
9. [Footer Element](#09-footer-element)
10. [Details and Summary](#10-details-and-summary)
11. [Time Element](#11-time-element)
12. [Address Element](#12-address-element)
13. [Search Element](#13-search-element)
14. [Dialog Element](#14-dialog-element)
15. [Semantic HTML Practice](#15-semantic-html-practice)
16. [Common Mistakes](#16-common-mistakes)
17. [Interview Questions](#17-interview-questions)
18. [Final Project](#18-final-project)

---

## 01. What is Semantic HTML?

### English Explanation
Semantic HTML means using HTML elements that clearly describe the meaning and purpose of their content. The word **semantic** means *related to meaning*. Semantic elements tell browsers, developers, and assistive technologies what type of content an element represents.

**Examples:**
- `<header>` — Introductory content or a header.
- `<nav>` — Navigation links.
- `<main>` — Main content of the document.
- `<section>` — A thematic section.
- `<article>` — Independent, self-contained content.
- `<aside>` — Complementary content.
- `<footer>` — Footer information.

### সহজ বাংলা Explanation
**Semantic HTML** বলতে এমন HTML element ব্যবহার করাকে বোঝায়, যেগুলোর নাম দেখেই বোঝা যায় element-এর ভিতরে কী ধরনের content রয়েছে।

**যেমন:**
- `<header>` — Header বা পরিচিতিমূলক অংশ।
- `<nav>` — Navigation menu।
- `<main>` — Website-এর প্রধান content।
- `<article>` — স্বাধীন article বা post।
- `<footer>` — Footer information।

Semantic HTML ব্যবহার করলে code-এর structure সহজে বোঝা যায় এবং accessibility উন্নত হয়।

### Syntax
```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <section>
        <h2>About Us</h2>
        <p>Welcome to our website.</p>
    </section>
</main>

<footer>
    <p>&copy; 2026 My Website</p>
</footer>
```

### Expected Output
A webpage containing:
1. Website heading.
2. Navigation links.
3. Main content section.
4. Footer information.

### Why Use Semantic HTML?
1. Improves accessibility.
2. Makes code easier to understand.
3. Improves maintainability.
4. Helps search engines understand page structure.
5. Creates a meaningful document outline for developers and assistive technologies.

### Real-life Use Cases
- Blog websites.
- News websites.
- E-commerce websites.
- Portfolio websites.
- Educational platforms.

---

## 02. Non-Semantic vs Semantic

### English Explanation
HTML elements can be broadly divided into two categories:
1. **Semantic elements**
2. **Non-semantic elements**

Semantic elements describe the meaning of their content, whereas non-semantic elements do not describe the meaning of their content by themselves.

### সহজ বাংলা Explanation
Semantic element-এর নাম দেখলেই বোঝা যায় এর কাজ কী। অন্যদিকে non-semantic element শুধু content রাখার জন্য container হিসেবে কাজ করে। এর নাম থেকে content-এর নির্দিষ্ট meaning বোঝা যায় না।

### Non-Semantic Elements
**Common examples:**
- `<div>`
- `<span>`

**Example:**
```html
<div class="header">
    <h1>My Website</h1>
</div>

<div class="navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>

<div class="main-content">
    <h2>Welcome</h2>
    <p>This is my website.</p>
</div>
```

### Semantic Elements
**Example:**
```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>This is my website.</p>
</main>
```
### Comparison Table

| Feature | Semantic HTML | Non-Semantic HTML |
| :--- | :--- | :--- |
| **Meaning** | Describes content meaning | Does not describe specific meaning |
| **Examples** | `<header>`, `<nav>`, `<main>`, `<article>` | `<div>`, `<span>` |
| **Readability** | Easier to understand structure | Requires class names or context |
| **Accessibility** | Provides meaningful structural information | Requires additional semantic structure |
| **SEO** | Helps search engines understand content structure | Does not provide the same semantic meaning |
| **Usage** | Meaningful page structure | General grouping and styling |

### When Should You Use Them?
- Use **semantic elements** when the content has a clear semantic purpose.
- Use `<div>` when you need a general block container.
- Use `<span>` when you need a general inline container.

**Example:**
```html
<article>
    <h2>Learning HTML</h2>

    <p>
        HTML is the standard markup language
        for creating webpages.
    </p>

    <span class="badge">Beginner</span>
</article>
```
**Here:**
- `<article>` describes independent content.
- `<span>` provides a generic inline container for styling.

### Real-life Use Cases
- Structuring website layouts.
- Creating blog post containers.
- Organizing navigation.
- Grouping content for CSS styling.

---

## 03. Header Element

### English Explanation
The `<header>` element represents introductory content for a webpage or a section.

**It commonly contains:**
- Website logo.
- Website title.
- Navigation-related introductory content.
- Search or introductory information.

> **Note:** A webpage can contain more than one `<header>` element. For example, an `<article>` may have its own header.

### সহজ বাংলা Explanation
`<header>` element ব্যবহার করা হয় webpage বা কোনো section/article-এর introductory অংশ তৈরি করতে। সাধারণত website-এর logo, title এবং introductory content এখানে রাখা হয়।

### Syntax
```html
<header>
    <!-- Header content -->
</header>
```

### Code Example
```html
<header>
    <h1>Learn With Sakib</h1>

    <p>Learn HTML, CSS and JavaScript.</p>

    <nav>
        <a href="#home">Home</a>
        <a href="#courses">Courses</a>
        <a href="#contact">Contact</a>
    </nav>
</header>
```

### Article Header Example
```html
<article>
    <header>
        <h2>Introduction to HTML</h2>
        <p>Published by Sakib</p>
    </header>

    <p>
        HTML is used to structure webpages.
    </p>
</article>
```

### Important Points
- `<header>` does not automatically create a visible header design.
- CSS controls its appearance.
- It can be used inside an `<article>` or `<section>`.
- It should not be confused with the `<head>` element.

### `<head>` vs `<header>`

| `<head>` | `<header>` |
| :--- | :--- |
| Contains document metadata | Contains introductory page content |
| Not displayed as normal page content | Usually visible page content |
| Contains `<title>`, `<meta>`, `<link>`, etc. | Contains headings, logos, introductory content |
| Part of document structure | Part of the body content |

### Real-life Use Cases
- Website header.
- Blog article heading.
- News article introduction.
- Section introduction.
---

## 04. Nav Element

### English Explanation
The `<nav>` element represents a section of a webpage containing major navigation links. It helps users navigate between important pages or sections.

**Common examples:**
- Main navigation menu.
- Sidebar navigation.
- Table of contents navigation.
- Footer navigation.

> **Note:** Not every group of links needs to be inside `<nav>`. Use it for important navigation sections.

### সহজ বাংলা Explanation
`<nav>` element দিয়ে website-এর গুরুত্বপূর্ণ navigation links তৈরি করা হয়। যেমন Home, About, Services, Contact ইত্যাদি link।

### Syntax
```html
<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>
```

### Code Example
```html
<header>
    <h1>My Portfolio</h1>

    <nav aria-label="Main navigation">
        <ul>
            <li><a href="#home">Home</a></li>
            <li><a href="#about">About</a></li>
            <li><a href="#projects">Projects</a></li>
            <li><a href="#contact">Contact</a></li>
        </ul>
    </nav>
</header>
```

### Multiple Navigation Example
```html
<nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/courses">Courses</a>
</nav>

<nav aria-label="Breadcrumb">
    <a href="/">Home</a>
    <span aria-hidden="true"> / </span>
    <a href="/courses">Courses</a>
    <span aria-hidden="true"> / </span>
    <span>HTML</span>
</nav>
```

### Important Attributes
- `aria-label` can provide an accessible name when there are multiple navigation landmarks.

### Real-life Use Cases
- Main menu.
- Sidebar menu.
- Breadcrumb navigation.
- Table of contents.
- Footer navigation.

---

## 05. Main Element

### English Explanation
The `<main>` element represents the dominant content of the document. It contains content that is directly related to the primary purpose of the webpage. A document should have only one visible `<main>` element.

**The `<main>` element should not be placed inside:**
- `<article>`
- `<aside>`
- `<footer>`
- `<header>`
- `<nav>`

### সহজ বাংলা Explanation
`<main>` হলো webpage-এর সবচেয়ে গুরুত্বপূর্ণ বা প্রধান content রাখার জায়গা। যেমন একটি blog page-এর article, একটি course page-এর lesson content অথবা একটি portfolio page-এর main projects section। সাধারণত একটি webpage-এ একটি `<main>` element ব্যবহার করা হয়।

### Syntax
```html
<main>
    <!-- Main page content -->
</main>
```

### Code Example
```html
<header>
    <h1>My Learning Website</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/courses">Courses</a>
</nav>

<main>
    <h2>Welcome to HTML Learning</h2>

    <p>
        Learn HTML step by step.
    </p>

    <section>
        <h2>Available Courses</h2>
        <p>HTML, CSS and JavaScript.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>
```

### Important Points
- Use one `<main>` element for the primary page content.
- Do not use `<main>` for repeated site-wide content such as the header or footer.
- `<main>` represents the central content of the page.
- A page can have several sections inside `<main>`.

### Real-life Use Cases
- Main blog content.
- Product details.
- Course lesson content.
- Portfolio projects.
- News article content.

---

## 06. Section Element

### English Explanation
The `<section>` element represents a thematic grouping of content. A section usually has a heading that describes its topic. It helps organize related content into meaningful groups.

### সহজ বাংলা Explanation
একটি webpage-এর related content-কে আলাদা আলাদা topic অনুযায়ী group করার জন্য `<section>` ব্যবহার করা হয়।

**যেমন:**
- About section.
- Services section.
- Skills section.
- Contact section.

সাধারণত প্রতিটি section-এর একটি heading থাকা উচিত।

### Syntax
```html
<section>
    <h2>About Us</h2>
    <p>Information about our website.</p>
</section>
```

### Code Example
```html
<main>
    <section id="about">
        <h2>About Me</h2>
        <p>
            I am a Computer Science student
            learning web development.
        </p>
    </section>

    <section id="skills">
        <h2>My Skills</h2>
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </section>

    <section id="projects">
        <h2>My Projects</h2>
        <p>Here are some of my projects.</p>
    </section>
</main>
```

### Section vs Div

| Section (`<section>`) | Div (`<div>`) |
| :--- | :--- |
| Semantic element | Non-semantic element |
| Represents a thematic group | General-purpose container |
| Usually has a heading | Does not require a heading |
| Provides structural meaning | Does not provide specific meaning |

### When Should You Use Section?
- Use `<section>` when the content represents a distinct topic or thematic part of a document.
- Do not use `<section>` only to apply CSS styling. Use `<div>` for a generic styling container.

### Real-life Use Cases
- About section.
- Services section.
- Course modules.
- Portfolio sections.
- Product feature sections.

---

## 07. Article Element

### English Explanation
The `<article>` element represents independent, self-contained content. It should make sense on its own, even when separated from the surrounding page.

**Common examples:**
- Blog posts.
- News articles.
- Forum posts.
- Product reviews.
- User comments.

### সহজ বাংলা Explanation
`<article>` এমন content-এর জন্য ব্যবহার করা হয়, যেটি webpage থেকে আলাদা করলেও নিজের meaning ধরে রাখতে পারে। যেমন একটি blog post বা news article।

### Syntax
```html
<article>
    <h2>Article Title</h2>
    <p>Article content goes here.</p>
</article>
```

### Code Example
```html
<article>
    <header>
        <h2>Why Learn HTML?</h2>

        <p>
            Published by Sakib
            <time datetime="2026-12-10">
                December 10, 2026
            </time>
        </p>
    </header>

    <p>
        HTML is the foundation of web development.
        It helps developers create structured webpages.
    </p>

    <footer>
        <p>Category: Web Development</p>
    </footer>
</article>
```

### Multiple Articles Example
```html
<main>
    <h1>Latest Blog Posts</h1>

    <article>
        <h2>Learn HTML</h2>
        <p>HTML is used to structure webpages.</p>
    </article>

    <article>
        <h2>Learn CSS</h2>
        <p>CSS is used to style webpages.</p>
    </article>

    <article>
        <h2>Learn JavaScript</h2>
        <p>JavaScript adds interactivity.</p>
    </article>
</main>
```

### Article vs Section

| Article (`<article>`) | Section (`<section>`) |
| :--- | :--- |
| Independent content | Thematic grouping |
| Can stand alone | Usually part of a larger page |
| Examples: blog post, news story | Examples: About, Services, Skills |
| Can contain sections | Can contain articles |

### Real-life Use Cases
- Blog posts.
- News stories.
- Product reviews.
- Forum discussions.
- User-generated content.
---

## 08. Aside Element

### English Explanation
The `<aside>` element represents content that is indirectly related to the main content. It is commonly used for complementary information.

**Examples:**
- Sidebar.
- Related articles.
- Advertisements.
- Author information.
- Additional resources.

### সহজ বাংলা Explanation
`<aside>` দিয়ে main content-এর সাথে সম্পর্কিত কিন্তু মূল content-এর অংশ নয়—এমন অতিরিক্ত information রাখা হয়। যেমন blog website-এর sidebar-এ related posts, author information অথবা popular articles।

### Syntax
```html
<aside>
    <h2>Related Articles</h2>
    <p>Explore more articles.</p>
</aside>
```

### Code Example
```html
<main>
    <article>
        <h1>Introduction to HTML</h1>

        <p>
            HTML is the standard markup language
            for creating webpages.
        </p>
    </article>

    <aside>
        <h2>Related Posts</h2>

        <ul>
            <li><a href="#css">Introduction to CSS</a></li>
            <li><a href="#js">Introduction to JavaScript</a></li>
            <li><a href="#html5">HTML5 Features</a></li>
        </ul>
    </aside>
</main>
```

### Important Points
- Aside content should be related to surrounding content.
- It can be used inside or outside an `<article>`.
- It does not automatically create a sidebar layout.
- CSS controls its visual position.

### Real-life Use Cases
- Blog sidebar.
- Related posts.
- Author profile.
- Advertisement area.
- Additional reading resources.

---

## 09. Footer Element

### English Explanation
The `<footer>` element represents footer information for its nearest sectioning content or the page itself.

**It commonly contains:**
- Copyright information.
- Contact information.
- Author information.
- Related links.
- Social media links.

> **Note:** A webpage can contain multiple `<footer>` elements. For example, an `<article>` can have its own footer, and the entire webpage can have another footer.

### সহজ বাংলা Explanation
`<footer>` হলো webpage বা কোনো article/section-এর শেষের information রাখার element।

**যেমন:**
- Copyright.
- Contact information.
- Social media links.
- Website policies.
- Author details.

### Syntax
```html
<footer>
    <p>Copyright 2026 My Website</p>
</footer>
```

### Code Example
```html
<footer>
    <h2>Learn With Sakib</h2>

    <p>
        Learn HTML, CSS and JavaScript.
    </p>

    <nav aria-label="Footer navigation">
        <a href="#privacy">Privacy Policy</a>
        <a href="#terms">Terms and Conditions</a>
        <a href="#contact">Contact</a>
    </nav>

    <p>
        &copy; 2026 Learn With Sakib.
        All rights reserved.
    </p>
</footer>
```

### Article Footer Example
```html
<article>
    <h2>HTML Introduction</h2>

    <p>
        HTML is used to structure web content.
    </p>

    <footer>
        <p>Written by Sakib</p>
    </footer>
</article>
```

### Header vs Footer

| Header (`<header>`) | Footer (`<footer>`) |
| :--- | :--- |
| Introductory content | Closing or supplementary information |
| Often contains title and navigation | Often contains copyright and related links |
| Appears near the beginning of a section | Appears near the end of a section |

### Real-life Use Cases
- Website footer.
- Article author information.
- Copyright notice.
- Privacy and policy links.

---

## 10. Details and Summary

### English Explanation
The `<details>` element creates a disclosure widget that users can open and close. The `<summary>` element provides the visible heading or label for that widget. By default, the content inside `<details>` is hidden until the user opens it.

### সহজ বাংলা Explanation
`<details>` এবং `<summary>` দিয়ে এমন content তৈরি করা যায়, যেটি user click করলে open হবে এবং আবার click করলে close হবে। যেমন FAQ section-এ question click করলে answer দেখা যায়।

### Syntax
```html
<details>
    <summary>What is HTML?</summary>

    <p>
        HTML is the standard markup language
        for creating webpages.
    </p>
</details>
```

### Code Example — FAQ
```html
<h2>Frequently Asked Questions</h2>

<details>
    <summary>What is HTML?</summary>
    <p>
        HTML stands for HyperText Markup Language.
    </p>
</details>

<details>
    <summary>What is CSS?</summary>
    <p>
        CSS is used to style HTML elements.
    </p>
</details>

<details>
    <summary>What is JavaScript?</summary>
    <p>
        JavaScript adds interactivity to webpages.
    </p>
</details>
```

### Open Attribute
The `open` attribute makes the `<details>` element initially expanded.

```html
<details open>
    <summary>About HTML</summary>

    <p>HTML is a markup language.</p>
</details>
```

### Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `open` | Opens the `<details>` element by default |
| `name` | Groups disclosure widgets so only one in the group is open at a time in supporting browsers |

### Real-life Use Cases
- FAQ section.
- Expandable information.
- Product specifications.
- Help sections.
- Documentation pages.

---

## 11. Time Element

### English Explanation
The `<time>` element represents a specific time, date, or duration. The `datetime` attribute provides a machine-readable value. It helps browsers and other tools understand the date or time represented by the content.

### সহজ বাংলা Explanation
`<time>` element দিয়ে webpage-এ date, time অথবা duration বোঝানো যায়। `datetime` attribute ব্যবহার করে date/time-এর machine-readable format দেওয়া যায়।

### Syntax
```html
<time datetime="2026-12-10">
    December 10, 2026
</time>
```
### Code Example — Date
```html
<p>
    Published on:
    <time datetime="2026-12-10">
        December 10, 2026
    </time>
</p>
```

### Code Example — Time
```html
<p>
    Meeting starts at:
    <time datetime="14:30">
        2:30 PM
    </time>
</p>
```

### Code Example — Date and Time
```html
<p>
    Event:
    <time datetime="2026-12-10T14:30">
        December 10, 2026 at 2:30 PM
    </time>
</p>
```

### Code Example — Duration
```html
<p>
    Course duration:
    <time datetime="PT3H">
        3 hours
    </time>
</p>
```

### Understanding `datetime` Values

| Value | Meaning |
| :--- | :--- |
| `2026-12-10` | Date |
| `14:30` | Time |
| `2026-12-10T14:30` | Date and time |
| `PT3H` | Duration of 3 hours |
| `P2D` | Duration of 2 days |

### Real-life Use Cases
- Blog publication date.
- Event schedules.
- News timestamps.
- Course duration.
- Meeting information.

---

## 12. Address Element

### English Explanation
The `<address>` element provides contact information for the nearest `<article>` or the document.

**It can include:**
- Author contact information.
- Organization contact details.
- Email address.
- Website link.
- Physical mailing address.

> **Note:** It is not intended for arbitrary postal addresses that have no connection to the relevant page or article.

### সহজ বাংলা Explanation
`<address>` element দিয়ে কোনো article বা webpage-এর author অথবা organization-এর contact information দেওয়া হয়। যেমন email, website বা যোগাযোগের ঠিকানা।

### Syntax
```html
<address>
    Contact: example@email.com
</address>
```

### Code Example
```html
<footer>
    <h2>Contact Information</h2>

    <address>
        Written by Sakib Hossain<br>

        Email:
        <a href="mailto:sakib@example.com">
            sakib@example.com
        </a>
        <br>

        Website:
        <a href="[https://example.com](https://example.com)">
            example.com
        </a>
    </address>
</footer>
```

### Article Author Example
```html
<article>
    <h2>Learning Semantic HTML</h2>

    <p>
        Semantic HTML improves document structure.
    </p>

    <address>
        Article author:
        <a href="mailto:author@example.com">
            author@example.com
        </a>
    </address>
</article>
```
### Important Points
- Use `<address>` for contact information.
- It does not automatically make text an email link.
- Use `mailto:` to create an email link.
- Use `tel:` to create a telephone link.

### Real-life Use Cases
- Author contact details.
- Company contact information.
- Blog author information.
- Organization website footer.

---

## 13. Search Element

### English Explanation
The `<search>` element represents a part of a webpage that contains search or filtering controls. It provides semantic meaning to search-related functionality.

**It is commonly used for:**
- Website search forms.
- Product filters.
- Search controls.
- Content filtering interfaces.

### সহজ বাংলা Explanation
`<search>` element দিয়ে webpage-এর search-related অংশ বোঝানো হয়। যেমন website-এর search box বা product filtering form।

### Syntax
```html
<search>
    <form action="/search" method="get">
        <input type="search" name="q">
        <button type="submit">Search</button>
    </form>
</search>
```

### Code Example
```html
<header>
    <h1>My Learning Website</h1>

    <search>
        <form action="/search" method="get">
            <label for="site-search">
                Search Tutorials:
            </label>

            <input
                type="search"
                id="site-search"
                name="q"
                placeholder="Search HTML tutorials..."
            >

            <button type="submit">
                Search
            </button>
        </form>
    </search>
</header>
```

### Important Difference
`<search>` and `<input type="search">` are not the same.

| `<search>` | `<input type="search">` |
| :--- | :--- |
| Semantic container | Input control |
| Represents search functionality | Collects search text |
| Can contain a search form | Used inside a form or other suitable context |

### Real-life Use Cases
- Website search.
- Blog search.
- E-commerce product filtering.
- Documentation search.
- Search interfaces.

---

## 14. Dialog Element

### English Explanation
The `<dialog>` element represents a dialog box or interactive modal window.

**It can be used to display:**
- Confirmation messages.
- Login dialogs.
- Notifications.
- Form dialogs.
- Important information.

**JavaScript can control a dialog using methods such as:**
- `show()`
- `showModal()`
- `close()`

### সহজ বাংলা Explanation
`<dialog>` element দিয়ে webpage-এ popup dialog বা modal window তৈরি করা যায়।

**যেমন:**
- Login popup.
- Confirmation message.
- Delete confirmation.
- Alert information.

JavaScript ব্যবহার করে dialog open এবং close করা যায়।

### Syntax
```html
<dialog id="myDialog">
    <p>Hello! This is a dialog.</p>
    <button>Close</button>
</dialog>
```

### Code Example — Modal Dialog
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >
    <title>Dialog Example</title>
</head>

<body>

    <h1>HTML Dialog Example</h1>

    <button id="openDialog">
        Open Dialog
    </button>

    <dialog id="myDialog">
        <h2>Welcome!</h2>
        <p>
            This is an HTML dialog box.
        </p>
        <button id="closeDialog">
            Close
        </button>
    </dialog>

    <script>
        const dialog = document.getElementById("myDialog");
        const openButton = document.getElementById("openDialog");
        const closeButton = document.getElementById("closeDialog");

        openButton.addEventListener("click", () => {
            dialog.showModal();
        });

        closeButton.addEventListener("click", () => {
            dialog.close();
        });
    </script>

</body>

</html>
```

### Important Dialog Methods

| Method | Purpose |
| :--- | :--- |
| `show()` | Opens a non-modal dialog |
| `showModal()` | Opens a modal dialog |
| `close()` | Closes the dialog |

### Dialog Attributes

| Attribute | Purpose |
| :--- | :--- |
| `open` | Indicates that the dialog is open |
| `id` | Identifies the dialog |
| `autofocus` | Requests focus when the dialog opens |

### Modal vs Non-Modal

| Modal Dialog | Non-Modal Dialog |
| :--- | :--- |
| Opened with `showModal()` | Opened with `show()` |
| Blocks interaction with the rest of the page | Allows interaction with the rest of the page |
| Appears in the modal layer | Appears in normal document rendering |

### Real-life Use Cases
- Login popup.
- Confirmation dialog.
- Delete confirmation.
- Subscription popup.
- Important notification.

---
## 15. Semantic HTML Practice

### Practice Goal
Create a webpage using semantic HTML elements.

**Your webpage should include:**
- Header
- Navigation
- Main content
- Section
- Article
- Aside
- Footer
- Details and Summary
- Time
- Address
- Search
- Dialog

### Practice Tasks
- **Practice 1 — Basic Semantic Layout:** Create a webpage with:
  1. Header.
  2. Navigation.
  3. Main content.
  4. Footer.
- **Practice 2 — Blog Article:** Create a blog article using `<article>`, `<header>`, `<time>`, `<p>`, and `<footer>`.
- **Practice 3 — Sidebar:** Create a blog layout with a main article, an `<aside>` sidebar, and related posts.
- **Practice 4 — FAQ Section:** Use `<details>` and `<summary>` to create at least five FAQ questions.
- **Practice 5 — Search Area:** Create a search form inside a `<search>` element.
- **Practice 6 — Contact Information:** Use `<address>` to display author or organization contact details.
- **Practice 7 — Dialog Popup:** Create a dialog that opens when a button is clicked and closes when another button is clicked.

---

## 16. Common Mistakes

| Mistake | Correct Practice |
| :--- | :--- |
| Using `<div>` for every layout area | Use semantic elements when they match the content's meaning |
| Using multiple visible `<main>` elements | Use one `<main>` element for the page's primary content |
| Using `<section>` only for styling | Use `<div>` for generic styling containers |
| Using `<article>` for every small container | Use `<article>` for independent, self-contained content |
| Putting unrelated content inside `<aside>` | Use `<aside>` for complementary content |
| Using `<nav>` for every group of links | Reserve `<nav>` for important navigation sections |
| Confusing `<head>` and `<header>` | `<head>` contains metadata; `<header>` contains introductory page content |
| Using `<address>` for every postal address | Use `<address>` for relevant author or organization contact information |
| Using `<time>` without a meaningful `datetime` value | Provide a machine-readable `datetime` value when appropriate |
| Using `<summary>` outside `<details>` | Place `<summary>` inside `<details>` |
| Trying to open dialog using CSS alone | Use dialog methods (`showModal()`, `show()`) or the appropriate open behavior |
| Thinking semantic elements automatically create layouts | Use CSS for layout and visual styling |

---

## 17. Interview Questions

### Basic Questions

1. **What is Semantic HTML?**
   Semantic HTML means using HTML elements that describe the meaning and purpose of their content.

2. **Why is Semantic HTML important?**
   It improves accessibility, code readability, maintainability, and helps search engines understand page structure.

3. **What is the difference between semantic and non-semantic elements?**
   Semantic elements describe content meaning. Non-semantic elements are generic containers.

4. **Give five examples of semantic HTML elements.**
   `<header>`, `<nav>`, `<main>`, `<article>`, and `<footer>`.

5. **What is the purpose of the `<header>` element?**
   It represents introductory content for a page or section.

6. **What is the purpose of `<nav>`?**
   It represents a major navigation section.

7. **What is the purpose of `<main>`?**
   It represents the primary content of a document.

### Intermediate Questions

8. **What is the difference between `<section>` and `<article>`?**
   `<section>` groups related thematic content. `<article>` represents independent, self-contained content.

9. **What is the purpose of `<aside>`?**
   It represents complementary content related to the surrounding content.

10. **Can a webpage have multiple `<header>` elements?**
    Yes. A page and its individual articles or sections can have their own headers.

11. **Can a webpage have multiple `<footer>` elements?**
    Yes. Different articles or sections can have their own footers.

12. **How many visible `<main>` elements should a document have?**
    Generally, one visible `<main>` element.

13. **What is the purpose of `<details>`?**
    It creates an expandable disclosure widget.

14. **What is the purpose of `<summary>`?**
    It provides the visible label for a `<details>` element.

15. **What is the purpose of the `datetime` attribute?**
    It provides a machine-readable date or time value.

### Advanced Questions

16. **What is the difference between `<head>` and `<header>`?**
    `<head>` contains document metadata. `<header>` contains introductory content displayed as part of the webpage.

17. **What is the difference between `<search>` and `<input type="search">`?**
    `<search>` is a semantic container for search functionality. `<input type="search">` is an actual text input control.

18. **What is the purpose of `<dialog>`?**
    It represents an interactive dialog or modal window.

19. **What is the difference between `show()` and `showModal()`?**
    `show()` opens a non-modal dialog. `showModal()` opens a modal dialog that blocks interaction with the rest of the page.

20. **Does Semantic HTML automatically improve SEO rankings?**
    No. Semantic HTML helps search engines understand page structure, but it does not guarantee higher rankings.

21. **Is `<div>` still useful when using Semantic HTML?**
    Yes. `<div>` is useful as a generic container when no semantic element is appropriate.

22. **Does `<section>` always need a heading?**
    A section should generally have a heading that describes its topic.

23. **Can an `<article>` contain a `<section>`?**
    Yes. An article can contain multiple sections.

24. **Can a `<section>` contain an `<article>`?**
    Yes. A section can contain multiple independent articles.

25. **What is the relationship between Semantic HTML and accessibility?**
    Semantic elements provide meaningful structure that assistive technologies can use to help users understand and navigate content.

---

## 18. Final Project

### Final Project — Semantic Blog Website

#### Project Overview
Build a complete blog website using Semantic HTML5.

#### Required Structure
Your webpage must include:

1. **Header**
   - Website logo or title.
   - Short introduction.
   - Navigation menu.
2. **Navigation**
   - Home.
   - About.
   - Blog.
   - Contact.
3. **Main Content**
   - Main heading.
   - Blog content.
   - Multiple articles.
4. **Article**
   Each article should include:
   - Article title.
   - Author information.
   - Publication date using `<time>`.
   - Paragraphs.
   - Optional image.
   - Article footer.
5. **Sidebar**
   Use `<aside>` for:
   - Related posts.
   - Popular articles.
   - Author information.
6. **FAQ Section**
   Use `<details>` and `<summary>`.
7. **Search Area**
   Use `<search>` with a search form.
8. **Dialog**
   Create a modal popup using `<dialog>` and JavaScript.
9. **Footer**
   Include:
   - Copyright information.
   - Contact information.
   - Social links.
   - Privacy policy.

#### Complete Semantic Blog Website Example
```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >
    <title>Semantic Blog Website</title>
</head>

<body>

    <!-- Website Header -->
    <header>
        <h1>Learn With Sakib</h1>
        <p>Learn Web Development Step by Step</p>

        <!-- Main Navigation -->
        <nav aria-label="Main navigation">
            <a href="#home">Home</a>
            <a href="#about">About</a>
            <a href="#blog">Blog</a>
            <a href="#contact">Contact</a>
        </nav>

        <!-- Search Area -->
        <search>
            <form action="/search" method="get">
                <label for="search">
                    Search Blog:
                </label>

                <input
                    type="search"
                    id="search"
                    name="q"
                    placeholder="Search articles..."
                >

                <button type="submit">
                    Search
                </button>
            </form>
        </search>
    </header>

    <!-- Main Content -->
    <main id="home">
        <h2>Welcome to My Blog</h2>

        <!-- About Section -->
        <section id="about">
            <h2>About This Website</h2>
            <p>
                This website provides tutorials
                about HTML, CSS and JavaScript.
            </p>
        </section>

        <!-- Blog Section -->
        <section id="blog">
            <h2>Latest Blog Posts</h2>

            <!-- First Article -->
            <article>
                <header>
                    <h3>Introduction to HTML</h3>
                    <p>
                        Published by Sakib on
                        <time datetime="2026-12-10">
                            December 10, 2026
                        </time>
                    </p>
                </header>

                <p>
                    HTML stands for HyperText Markup Language.
                    It is used to structure webpages.
                </p>

                <footer>
                    <p>Category: HTML</p>
                </footer>
            </article>

            <!-- Second Article -->
            <article>
                <header>
                    <h3>Introduction to CSS</h3>
                    <p>
                        Published by Sakib on
                        <time datetime="2026-12-09">
                            December 9, 2026
                        </time>
                    </p>
                </header>

                <p>
                    CSS is used to style HTML elements
                    and create attractive webpages.
                </p>

                <footer>
                    <p>Category: CSS</p>
                </footer>
            </article>
        </section>

        <!-- FAQ Section -->
        <section>
            <h2>Frequently Asked Questions</h2>

            <details>
                <summary>What is HTML?</summary>
                <p>
                    HTML is a markup language
                    used to structure webpages.
                </p>
            </details>

            <details>
                <summary>What is CSS?</summary>
                <p>
                    CSS is used to style webpages.
                </p>
            </details>
        </section>

        <!-- Sidebar -->
        <aside>
            <h2>Related Articles</h2>

            <ul>
                <li>
                    <a href="#html">
                        HTML Basics
                    </a>
                </li>
                <li>
                    <a href="#css">
                        CSS Basics
                    </a>
                </li>
                <li>
                    <a href="#javascript">
                        JavaScript Basics
                    </a>
                </li>
            </ul>
        </aside>

        <!-- Dialog -->
        <section>
            <h2>Join Our Community</h2>

            <button id="openDialog">
                Join Now
            </button>

            <dialog id="joinDialog">
                <h3>Welcome!</h3>
                <p>
                    Thank you for visiting our website.
                </p>
                <button id="closeDialog">
                    Close
                </button>
            </dialog>
        </section>
    </main>

    <!-- Website Footer -->
    <footer id="contact">
        <h2>Contact Information</h2>

        <address>
            Email:
            <a href="mailto:sakib@example.com">
                sakib@example.com
            </a>
        </address>

        <p>
            &copy; 2026 Learn With Sakib.
            All rights reserved.
        </p>
    </footer>

    <!-- Dialog JavaScript -->
    <script>
        const dialog = document.getElementById("joinDialog");
        const openButton = document.getElementById("openDialog");
        const closeButton = document.getElementById("closeDialog");

        openButton.addEventListener("click", () => {
            dialog.showModal();
        });

        closeButton.addEventListener("click", () => {
            dialog.close();
        });
    </script>

</body>

</html>
```

#### Expected Output
The webpage contains:
1. A website header.
2. A main navigation menu.
3. A search area.
4. An about section.
5. Multiple blog articles.
6. A sidebar with related links.
7. An FAQ section.
8. A modal dialog.
9. A footer with contact information.

---

### Suggested Folder Structure
```text
08-Semantic-HTML/
│
├── README.md
│
├── 01-What-is-Semantic-HTML.md
├── 02-Non-Semantic-vs-Semantic.md
├── 03-Header-Element.md
├── 04-Nav-Element.md
├── 05-Main-Element.md
├── 06-Section-Element.md
├── 07-Article-Element.md
├── 08-Aside-Element.md
├── 09-Footer-Element.md
├── 10-Details-and-Summary.md
├── 11-Time-Element.md
├── 12-Address-Element.md
├── 13-Search-Element.md
├── 14-Dialog-Element.md
└── 15-Semantic-HTML-Practice.md
```

### Learning Checklist
- [ ] Understand Semantic HTML.
- [ ] Understand Semantic vs Non-Semantic elements.
- [ ] Use the `<header>` element.
- [ ] Create navigation using `<nav>`.
- [ ] Understand the `<main>` element.
- [ ] Organize content using `<section>`.
- [ ] Create independent content using `<article>`.
- [ ] Use `<aside>` for complementary content.
- [ ] Create footer sections.
- [ ] Build expandable content using `<details>` and `<summary>`.
- [ ] Represent dates and times using `<time>`.
- [ ] Add contact information using `<address>`.
- [ ] Create search areas using `<search>`.
- [ ] Build dialogs using `<dialog>`.
- [ ] Complete the Semantic Blog Website project.

---

### Phase 08 Complete — Semantic HTML5
> **Key Takeaway:** Semantic HTML is not just about writing HTML tags. It is about giving meaning to webpage content. Use the right element for the right purpose.
>
> **Write Meaningful HTML. Build Accessible Websites.**
