# ⚠️ HTML Common Mistakes

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Identify frequent HTML mistakes across structure, nesting, semantics, attributes, accessibility, SEO, and performance—and learn how to fix them.

## 📚 Table of Contents

- [1. Why Learn Common HTML Mistakes?](#1-why-learn-common-html-mistakes)
- [2. Document Structure Mistakes](#2-document-structure-mistakes)
- [3. Nesting Mistakes](#3-nesting-mistakes)
- [4. Semantic Mistakes](#4-semantic-mistakes)
- [5. Attribute Mistakes](#5-attribute-mistakes)
- [6. Accessibility Mistakes](#6-accessibility-mistakes)
- [7. SEO Mistakes](#7-seo-mistakes)
- [8. Performance Mistakes](#8-performance-mistakes)
- [9. Debugging Workflow](#9-debugging-workflow)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. Why Learn Common HTML Mistakes?

### English Explanation
Understanding common HTML mistakes helps developers write more reliable, readable, valid, and accessible webpages.

### সহজ বাংলা Explanation
HTML লেখার সময় যে ভুলগুলো beginner থেকে professional developer পর্যন্ত করতে পারে, সেগুলো আগে থেকে জানা থাকলে debugging সহজ হয় এবং code quality ভালো থাকে।

---

## 2. Document Structure Mistakes

### Mistake 01 — Missing `DOCTYPE`

❌ **Incorrect:**

```html
<html>
  <body>
    <h1>Hello</h1>
  </body>
</html>
```

✅ **Better:**

```html
<!DOCTYPE html>
<html lang="en">
  <body>
    <h1>Hello</h1>
  </body>
</html>
```

> `<!DOCTYPE html>` helps browsers use standards mode.

### Mistake 02 — Missing Character Encoding

**Recommended:**

```html
<meta charset="UTF-8">
```

> Place it near the beginning of the `<head>`.

### Mistake 03 — Missing Viewport Metadata

**Recommended:**

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

> This helps pages display appropriately on mobile devices.

---

## 3. Nesting Mistakes

❌ **Incorrect:**

```html
<p>
  Hello
  <div>World</div>
</p>
```

✅ **Correct:**

```html
<p>Hello</p>
<div>World</div>
```

> Always follow the content model of the elements.

---

## 4. Semantic Mistakes

### Mistake 01 — Using Only `<div>` Elements

❌ **Generic structure:**

```html
<div class="header">
  <div class="navigation">Menu</div>
</div>
```

✅ **Semantic structure:**

```html
<header>
  <nav aria-label="Main navigation">
    Menu
  </nav>
</header>
```

> Use semantic elements when they accurately describe the content.

### Mistake 02 — Using Headings for Styling

❌ **Incorrect purpose:**

```html
<h1>This text is large</h1>
```

> If the content is not actually a heading, use a suitable element and style it with CSS.

---

## 5. Attribute Mistakes

### Mistake 01 — Missing `alt` Text

❌ **Incorrect:**

```html
<img src="profile.jpg">
```

✅ **Better:**

```html
<img src="profile.jpg" alt="Student profile portrait">
```

> For decorative images, use `alt=""`.

### Mistake 02 — Duplicate `id`s

❌ **Incorrect:**

```html
<div id="content">First</div>
<div id="content">Second</div>
```

✅ **Better:**

```html
<div id="first-content">First</div>
<div id="second-content">Second</div>
```

> An `id` should be unique within the document.

### Mistake 03 — Missing Form Labels

❌ **Incorrect:**

```html
<input type="email" placeholder="Email">
```

✅ **Better:**

```html
<label for="email">Email</label>
<input type="email" id="email" name="email">
```

> Placeholder text is not a replacement for a label.

---

## 6. Accessibility Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| **Vague link text** | Use descriptive link text |
| **No keyboard access** | Use native interactive elements |
| **Missing labels** | Associate labels with controls |
| **No visible focus** | Provide clear focus styles |
| **Unnecessary ARIA** | Prefer native HTML semantics |
| **Missing image alternatives** | Add appropriate `alt` text |

---

## 7. SEO Mistakes

- Missing or generic page title.
- Duplicate titles across different pages.
- Missing useful meta description.
- Unclear heading structure.
- Vague link text.
- Misleading structured data.
- Broken internal links.
- Keyword stuffing.

---

## 8. Performance Mistakes

- Using very large images.
- Not specifying image dimensions.
- Lazy-loading the main hero image unnecessarily.
- Loading unnecessary scripts.
- Using `async` when execution order matters.
- Preloading too many resources.
- Embedding unnecessary third-party content.

---

## 9. Debugging Workflow

When you find an HTML problem:
1. Reproduce the issue in the browser.
2. Inspect the relevant element using DevTools.
3. Check the original HTML source.
4. Review element nesting and attributes.
5. Check the browser console for related errors.
6. Validate HTML using the Nu HTML Checker.
7. Test the corrected version.
8. Review accessibility and performance separately.

---

## 10. Interview Questions

1. What are common HTML mistakes?
2. Why is `<!DOCTYPE html>` important?
3. Why should `id`s be unique?
4. Why should images have `alt` text?
5. Why is `placeholder` not a replacement for a label?
6. Why should we avoid unnecessary `<div>` elements?
7. What happens with incorrect nesting?
8. Why should we avoid deprecated elements?
9. How do you debug HTML?
10. How do you validate HTML?

---

## 11. Practice Problems

Find and fix the mistakes in this code:

```html
<html>
  <head>
    <title>My Page</title>
  </head>

  <body>
    <p>
      Welcome
      <div>HTML Learning</div>
    </p>

    <img src="photo.jpg">

    <div id="content">First</div>
    <div id="content">Second</div>

    <input type="email" placeholder="Email">
  </body>
</html>
```

### Your Tasks
- [ ] Add the correct document declaration.
- [ ] Add the document language.
- [ ] Add character encoding and viewport metadata.
- [ ] Fix incorrect nesting.
- [ ] Add suitable image alternative text.
- [ ] Fix duplicate `id`s.
- [ ] Add a proper form label.
- [ ] Validate the corrected document.

---

## 🔁 Quick Revision

- Use a complete document structure.
- Follow correct nesting.
- Avoid duplicate `id`s.
- Use semantic elements.
- Add `alt` text and labels.
- Optimize images and scripts.
- Validate your final HTML.
