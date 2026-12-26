# 📋 HTML Template Element

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `09-Template-Element.md`

---

## Table of Contents

1. [What is the Template Element?](#1-what-is-the-template-element)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Syntax](#3-syntax)
4. [Using Template with JavaScript](#4-using-template-with-javascript)
5. [Important Concepts](#5-important-concepts)
6. [Multiple Cards Example](#6-multiple-cards-example)
7. [Important Notes](#7-important-notes)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Template Element?

- **English:** The `<template>` element stores HTML content that is not rendered immediately when the page loads.
- **বাংলা:** `<template>` element-এর মধ্যে reusable HTML content রাখা যায়, যা page load হওয়ার সঙ্গে সঙ্গে সাধারণত display হয় না। JavaScript দিয়ে প্রয়োজন হলে সেই content ব্যবহার করা যায়।

---

## 2. Why Do We Use It?

- Create reusable HTML structures.
- Generate dynamic cards.
- Build product lists.
- Avoid repeating HTML markup.

---

## 3. Syntax

```html
<template id="cardTemplate">
  <article>
    <h2>Product Name</h2>
    <p>Product description.</p>
  </article>
</template>
```

The template content is stored but not displayed by default.

---

## 4. Using Template with JavaScript

```html
<template id="userTemplate">
  <article class="user-card">
    <h2>User Name</h2>
    <p>User description.</p>
  </article>
</template>

<div id="container"></div>

<script>
  const template = document.getElementById("userTemplate");
  const container = document.getElementById("container");

  const clone = template.content.cloneNode(true);

  container.appendChild(clone);
</script>
```

### Expected Output
A user card appears inside the container.

---

## 5. Important Concepts

| Property / Method | Purpose |
| :--- | :--- |
| `template.content` | Accesses the template's `DocumentFragment` |
| `cloneNode(true)` | Clones the content and its descendants |
| `appendChild()` | Inserts the cloned content |

---

## 6. Multiple Cards Example

```html
<template id="productTemplate">
  <div class="product">
    <h3>Product</h3>
  </div>
</template>

<div id="products"></div>

<script>
  const template = document.getElementById("productTemplate");
  const products = document.getElementById("products");

  for (let i = 1; i <= 3; i++) {
    const clone = template.content.cloneNode(true);

    clone.querySelector("h3").textContent = `Product ${i}`;

    products.appendChild(clone);
  }
</script>
```

### Expected Output
```text
Product 1
Product 2
Product 3
```

---

## 7. Important Notes

- Template content is not displayed immediately.
- JavaScript is commonly used to clone and insert it.
- `cloneNode(true)` creates a deep clone.
- The `<template>` element itself remains in the document.

---

## 8. Real-Life Use Cases

- Product cards.
- User profile cards.
- Comment sections.
- Reusable list items.
- Dynamic dashboards.

---

## 9. Common Mistakes

- Assuming template content appears automatically.
- Forgetting to clone the content.
- Using `cloneNode(false)` when descendants are needed.
- Forgetting to insert the cloned content into the document.

---

## 10. Interview Questions

1. What is the `<template>` element?
2. Is template content displayed immediately?
3. What is `template.content`?
4. What does `cloneNode(true)` do?
5. Why is `<template>` useful for dynamic interfaces?

---

## 11. Practice Problems

1. Create a reusable profile card template.
2. Generate three product cards.
3. Create a comment template.
4. Generate user cards from an array.
5. Build a simple product listing using templates.
