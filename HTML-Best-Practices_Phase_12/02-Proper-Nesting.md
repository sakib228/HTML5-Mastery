# 🧩 Proper HTML Nesting

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Learn how to nest HTML elements properly, maintain valid parent-child relationships, and follow content model rules.

## 📚 Table of Contents

- [1. What Is HTML Nesting?](#1-what-is-html-nesting)
- [2. Parent and Child Elements](#2-parent-and-child-elements)
- [3. Correct Nesting Rules](#3-correct-nesting-rules)
- [4. Incorrect vs Correct Nesting](#4-incorrect-vs-correct-nesting)
- [5. Void Elements](#5-void-elements)
- [6. Code Examples](#6-code-examples)
- [7. Common Mistakes](#7-common-mistakes)
- [8. Interview Questions](#8-interview-questions)
- [9. Practice Problems](#9-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. What Is HTML Nesting?

### English Explanation
**HTML nesting** means placing one HTML element inside another element to create a parent-child relationship.

### সহজ বাংলা Explanation
একটি HTML element-এর ভিতরে অন্য element রাখাকে **HTML nesting** বলে।

যে element-এর ভিতরে অন্য element থাকে সেটি **Parent Element**। আর ভিতরে থাকা element হলো **Child Element**।

---

## 2. Parent and Child Elements

### Example

```html
<div>
  <h1>My Website</h1>
  <p>Welcome to my website.</p>
</div>
```

**Here:**
- `<div>` = Parent element.
- `<h1>` = Child element.
- `<p>` = Child element.

The `<h1>` and `<p>` are also **siblings** because they share the same parent.

### Relationship Types

| Relationship | Meaning |
| :--- | :--- |
| **Parent** | Element containing another element |
| **Child** | Element directly inside another element |
| **Descendant** | Any element nested inside another element |
| **Ancestor** | Any element containing another element |
| **Sibling** | Elements sharing the same parent |

---

## 3. Correct Nesting Rules

1. Close nested elements in reverse order of opening.
2. Follow the content model allowed for each element.
3. Do not place interactive elements inside other interactive elements when prohibited.
4. Do not place block-level content inside elements that only allow phrasing content.
5. Use semantic elements according to their permitted structure.
6. Remember that void elements do not have closing tags.

---

## 4. Incorrect vs Correct Nesting

### ❌ Incorrect Nesting

```html
<p>
  This is a paragraph.
  <div>This is a div.</div>
</p>
```

> A `<p>` element cannot contain a `<div>`. The browser may implicitly close the paragraph before the `<div>`.

### ✅ Correct Nesting

```html
<p>This is a paragraph.</p>

<div>
  This is a div.
</div>
```

### Another Example

❌ **Incorrect:**

```html
<strong>
  <em>Hello World</strong>
</em>
```

✅ **Correct:**

```html
<strong>
  <em>Hello World</em>
</strong>
```

> **Rule:** The last opened element should be closed first.

---

## 5. Void Elements

**Void elements** cannot contain child content and do not use closing tags.

### Common Void Elements

| Element | Purpose |
| :--- | :--- |
| `<img>` | Image |
| `<br>` | Line break |
| `<hr>` | Thematic break |
| `<input>` | Form input |
| `<meta>` | Metadata |
| `<link>` | External resource link |
| `<source>` | Media source |
| `<area>` | Image map area |
| `<wbr>` | Optional line-break opportunity |

### Example

```html
<img src="photo.jpg" alt="A mountain landscape">

<input type="text" placeholder="Enter your name">
```

> Do not write `<img src="photo.jpg"></img>`.

---

## 6. Code Examples

### Example 01 — Nested List

```html
<ul>
  <li>
    Frontend Development
    <ul>
      <li>HTML</li>
      <li>CSS</li>
      <li>JavaScript</li>
    </ul>
  </li>
</ul>
```

### Example 02 — Nested Page Structure

```html
<main>
  <section>
    <h2>My Skills</h2>

    <article>
      <h3>HTML</h3>
      <p>I use HTML to structure webpages.</p>
    </article>
  </section>
</main>
```

### Expected Output
- A nested list of frontend technologies.
- A webpage section containing an article about HTML.

---

## 7. Common Mistakes

- Closing tags in the wrong order.
- Putting a `<div>` inside a `<p>`.
- Nesting links inside links.
- Nesting buttons inside buttons.
- Using invalid parent-child combinations.
- Writing closing tags for void elements.
- Assuming browsers will always repair invalid markup as intended.

---

## 8. Interview Questions

1. What is HTML nesting?
2. What is a parent element?
3. What is a child element?
4. What is the difference between child and descendant?
5. What are sibling elements?
6. Why is correct nesting important?
7. What happens when HTML elements are incorrectly nested?
8. What are void elements?
9. Can a paragraph contain a `<div>`?
10. Can a button contain another button?

---

## 9. Practice Problems

1. Create a nested list of programming languages.
2. Create a page with `header`, `main`, `section`, `article`, and `footer`.
3. Find and fix five incorrect nesting examples.
4. Create a nested navigation structure.
5. Identify parent, child, descendant, and sibling elements in your code.

---

## 🔁 Quick Revision

- Nesting creates parent-child relationships.
- Close elements in reverse opening order.
- Follow HTML content models.
- Void elements have no closing tags.
- Correct nesting improves predictable document structure.
