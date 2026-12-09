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
পরের অংশগুলো (Section 04 থেকে শুরু করে) পাঠান, আমি ঠিক এই ফরম্যাটেই সাজিয়ে দিচ্ছি যাতে আপনি নিচে নিচে পেস্ট করে নিতে পারেন।
