# 🏗️ Semantic HTML Structure

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Learn how semantic HTML elements communicate meaning, structure documents clearly, and support accessibility and maintainability.

## 📚 Table of Contents

- [1. What Is Semantic HTML?](#1-what-is-semantic-html)
- [2. Why Semantic Structure Matters](#2-why-semantic-structure-matters)
- [3. Semantic vs Non-Semantic Elements](#3-semantic-vs-non-semantic-elements)
- [4. Important Semantic Elements](#4-important-semantic-elements)
- [5. Professional Page Structure](#5-professional-page-structure)
- [6. Code Examples](#6-code-examples)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. What Is Semantic HTML?

### English Explanation
**Semantic HTML** means using HTML elements that clearly describe the meaning and purpose of their content.

### সহজ বাংলা Explanation
যে HTML element তার ভিতরের content-এর কাজ বা অর্থ বুঝিয়ে দেয়, তাকে **Semantic HTML element** বলা হয়।

### Example

```html
<header>
  <h1>My Website</h1>
</header>
```

> Here, `<header>` tells us that this content belongs to the introductory header area.

---

## 2. Why Semantic Structure Matters

- Makes HTML easier to understand.
- Improves document organization.
- Provides useful structure to assistive technologies.
- Helps browsers and search engines interpret content.
- Makes maintenance easier.
- Reduces unnecessary generic containers.

---

## 3. Semantic vs Non-Semantic Elements

| Semantic Element | Non-Semantic Element |
| :--- | :--- |
| `<header>` | `<div>` |
| `<nav>` | `<div>` |
| `<main>` | `<div>` |
| `<article>` | `<div>` |
| `<section>` | `<div>` |
| `<footer>` | `<div>` |

> Non-semantic elements are not bad. Use `<div>` and `<span>` when no more suitable semantic element exists.

---

## 4. Important Semantic Elements

| Element | Purpose |
| :--- | :--- |
| `<header>` | Introductory content |
| `<nav>` | Navigation links |
| `<main>` | Main content of the document |
| `<section>` | Thematic grouping of content |
| `<article>` | Self-contained content |
| `<aside>` | Complementary content |
| `<footer>` | Footer information |
| `<figure>` | Self-contained figure or illustration |
| `<figcaption>` | Caption for a figure |
| `<time>` | Date or time information |
| `<address>` | Contact information for a relevant person or organization |

### Important Differences

**`<section>` vs `<article>`**
- `<section>` groups content around a theme.
- `<article>` represents self-contained content that could stand on its own or be distributed independently.

**`<main>` vs `<section>`**
- `<main>` identifies the page's primary content.
- `<section>` groups a thematic part of content.

---

## 5. Professional Page Structure

```text
body
│
├── header
│   ├── logo
│   └── nav
│
├── main
│   ├── section
│   │   └── article
│   │
│   └── aside
│
└── footer
```

> A page may have multiple `header` or `footer` elements in different contexts, but generally should have one `main` landmark representing its primary content.

---

## 6. Code Examples

### Example 01 — Semantic Blog Page

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Blog</title>
  </head>

  <body>
    <header>
      <h1>My Blog</h1>

      <nav aria-label="Main navigation">
        <a href="/">Home</a>
        <a href="/articles.html">Articles</a>
        <a href="/contact.html">Contact</a>
      </nav>
    </header>

    <main>
      <article>
        <header>
          <h2>Learning HTML</h2>
          <p>Published on <time datetime="2026-12-15">December 15, 2026</time></p>
        </header>

        <p>HTML provides structure for webpages.</p>
      </article>

      <aside>
        <h2>Related Topics</h2>
        <p>Learn CSS and JavaScript next.</p>
      </aside>
    </main>

    <footer>
      <p>&copy; 2026 My Blog</p>
    </footer>
  </body>
</html>
```

### Expected Output

A blog page with:
- Website header and navigation.
- Main article and publication date.
- Related content sidebar.
- Footer.

### Example 02 — Figure and Caption

```html
<figure>
  <img
    src="html-logo.png"
    alt="HTML5 logo"
    width="200"
    height="200"
  >

  <figcaption>HTML5 logo</figcaption>
</figure>
```

---

## 7. Common Mistakes

- Using `<div>` for every section.
- Using `<section>` only for styling.
- Using multiple `<main>` elements as primary content.
- Choosing `<article>` when content is not self-contained.
- Using headings only to make text bigger.
- Forgetting meaningful document structure.
- Assuming semantic HTML automatically makes an entire website accessible.

---

## 8. Interview Questions

1. What is semantic HTML?
2. Why is semantic HTML important?
3. What is the difference between semantic and non-semantic elements?
4. What is the purpose of `<main>`?
5. What is the difference between `<section>` and `<article>`?
6. What is the purpose of `<aside>`?
7. Can a page contain multiple `<header>` elements?
8. What is the purpose of `<figure>`?
9. Why should we use semantic elements instead of unnecessary `<div>` elements?
10. Does semantic HTML improve accessibility?

---

## 9. Practice Problems

1. Build a semantic portfolio page.
2. Create a blog article using `<article>`.
3. Create a navigation bar using `<nav>`.
4. Build a page with `<main>`, `<section>`, and `<aside>`.
5. Replace unnecessary `<div>` elements with suitable semantic elements.

---

## 🔁 Quick Revision

- Semantic HTML describes meaning.
- Use `<main>` for primary content.
- Use `<nav>` for navigation.
- Use `<article>` for self-contained content.
- Use `<section>` for thematic grouping.
- Use `<div>` when no more appropriate semantic element exists.
