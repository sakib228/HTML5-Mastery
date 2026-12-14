# 09. Landmark Elements in HTML

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how semantic HTML landmarks help users and assistive technologies navigate webpage sections.

## 📚 Table of Contents

- [1. What are Landmark Elements?](#1-what-are-landmark-elements)
- [2. Why are Landmarks Important?](#2-why-are-landmarks-important)
- [3. Common HTML Landmark Elements](#3-common-html-landmark-elements)
- [4. Header Element](#4-header-element)
- [5. Nav Element](#5-nav-element)
- [6. Main Element](#6-main-element)
- [7. Aside Element](#7-aside-element)
- [8. Footer Element](#8-footer-element)
- [9. Landmark Labels](#9-landmark-labels)
- [10. Complete Example](#10-complete-example)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Best Practices](#12-best-practices)
- [13. Interview Questions](#13-interview-questions)
- [14. Practice Tasks](#14-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What are Landmark Elements?

**Landmark elements** are semantic HTML elements that identify important regions of a webpage. They help screen-reader users navigate directly to major areas of a page.

Examples include:
- Header
- Navigation
- Main content
- Complementary content
- Footer

---

## 2. Why are Landmarks Important?

Landmarks help:
- Screen-reader users navigate page regions.
- Users understand webpage structure.
- Developers organize HTML properly.
- Assistive technologies identify important sections.
- Maintain consistent page layouts.

---

## 3. Common HTML Landmark Elements

| HTML Element | Landmark Purpose |
| :--- | :--- |
| `<header>` | Banner landmark in the appropriate page context |
| `<nav>` | Navigation landmark |
| `<main>` | Main landmark |
| `<aside>` | Complementary landmark in the appropriate context |
| `<footer>` | Content information landmark in the appropriate page context |
| `<form>` | Form landmark when it has an accessible name |
| `<section>` | Region landmark when it has an accessible name |

> **Note:** Not every use of these elements automatically creates a landmark. Their context and accessible names matter.

---

## 4. Header Element

The `<header>` element represents introductory content for a page or section.

```html
<header>
  <h1>My Website</h1>

  <p>Welcome to my website.</p>
</header>
```

> A top-level page header commonly creates a banner landmark. A header inside an article or section is not a page banner landmark.

---

## 5. Nav Element

The `<nav>` element identifies a major navigation section.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
  <a href="/contact">Contact</a>
</nav>
```

If a page has multiple navigation landmarks, give each one a meaningful accessible name.

### Example

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about">About</a>
</nav>

<nav aria-label="Social media links">
  <a href="[https://example.com](https://example.com)">Example</a>
</nav>
```

---

## 6. Main Element

The `<main>` element represents the primary content of the webpage.

```html
<main>
  <h1>JavaScript Learning Guide</h1>

  <p>Start learning JavaScript step by step.</p>
</main>
```

> A page should generally have one visible main landmark.

---

## 7. Aside Element

The `<aside>` element represents content that is indirectly related to the main content.

It is commonly used for:
- Sidebars.
- Related articles.
- Additional resources.
- Advertisements.
- Supplementary information.

```html
<aside>
  <h2>Related Articles</h2>

  <ul>
    <li><a href="/html">HTML Guide</a></li>
    <li><a href="/css">CSS Guide</a></li>
  </ul>
</aside>
```

> An aside within an appropriate page context can create a complementary landmark.

---

## 8. Footer Element

The `<footer>` element represents footer information for a page or section.

```html
<footer>
  <p>&copy; 2026 My Website</p>

  <a href="/privacy">Privacy Policy</a>
</footer>
```

> A top-level page footer commonly creates a content information landmark. A footer inside an article or section belongs to that section and is not necessarily the page footer landmark.

---

## 9. Landmark Labels

When a page contains multiple landmarks of the same type, accessible names help users distinguish them.

### Example

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
</nav>

<nav aria-label="Footer navigation">
  <a href="/privacy">Privacy</a>
</nav>
```

> Use clear, concise labels. Do not add unnecessary labels to every landmark.

---

## 10. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Landmark Structure</title>
</head>
<body>

  <header>
    <h1>My Learning Website</h1>

    <nav aria-label="Main navigation">
      <a href="#home">Home</a>
      <a href="#courses">Courses</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section id="home">
      <h2>Welcome</h2>
      <p>Learn web development with practical examples.</p>
    </section>

    <section id="courses">
      <h2>Our Courses</h2>
      <p>Explore HTML, CSS, JavaScript, and React.</p>
    </section>

    <aside>
      <h2>Related Resources</h2>
      <a href="/resources">View learning resources</a>
    </aside>
  </main>

  <footer id="contact">
    <p>Contact: hello@example.com</p>
    <p>&copy; 2026 My Learning Website</p>
  </footer>

</body>
</html>
```

---

## 11. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Using `<div>` for every page region | Use semantic landmarks where appropriate |
| Missing main content landmark | Use `<main>` |
| Multiple confusing navigation regions | Give each `nav` a clear label |
| Using `aside` for unrelated primary content | Use it for complementary content |
| Incorrect nesting and structure | Organize semantic sections logically |
| Using landmarks only for styling | Use CSS for visual layout |

---

## 12. Best Practices

1. Use semantic HTML landmarks.
2. Provide a clear main content region.
3. Use navigation elements for major navigation.
4. Label multiple navigation landmarks meaningfully.
5. Use `aside` for complementary content.
6. Keep the document structure logical.
7. Do not use semantic elements only for their default appearance.
8. Test landmark navigation with assistive technology.

---

## 13. Interview Questions

**Q1. What are landmark elements?**  
They are semantic page regions that help assistive technologies identify and navigate important webpage areas.

**Q2. Which element represents the main content?**  
`<main>`.

**Q3. Which element represents a navigation section?**  
`<nav>`.

**Q4. Why should multiple `nav` elements have accessible names?**  
Their names help users distinguish between different navigation regions.

**Q5. What is the purpose of `aside`?**  
It represents complementary content related to the surrounding content.

**Q6. Does every `header` create a banner landmark?**  
No. A top-level page header commonly creates a banner landmark, but a header inside an article or section does not.

---

## 14. Practice Tasks

1. Create a webpage using `header`, `nav`, `main`, `aside`, and `footer`.
2. Add two navigation regions with different accessible names.
3. Add a related resources sidebar using `aside`.
4. Identify landmarks on an existing website.
5. Test landmark navigation using a screen reader.

---

## ✅ Final Checklist

- [ ] Understand landmark elements.
- [ ] Know the purpose of `header`.
- [ ] Know the purpose of `nav`.
- [ ] Know the purpose of `main`.
- [ ] Know the purpose of `aside`.
- [ ] Know the purpose of `footer`.
- [ ] Understand landmark labels.
- [ ] Build a semantic webpage layout.
- [ ] Complete all practice tasks.

**Next Topic:** SEO-Friendly HTML
