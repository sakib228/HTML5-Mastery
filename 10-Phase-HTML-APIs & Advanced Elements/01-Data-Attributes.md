# 🏷️ HTML Data Attributes (`data-*`)

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `01-Data-Attributes.md`

---

## Table of Contents

1. [What are Data Attributes?](#1-what-are-data-attributes)
2. [Why Do We Use Data Attributes?](#2-why-do-we-use-data-attributes)
3. [Syntax](#3-syntax)
4. [JavaScript Dataset](#4-javascript-dataset)
5. [Updating Data Attributes](#5-updating-data-attributes)
6. [Real-Life Use Cases](#6-real-life-use-cases)
7. [Common Mistakes](#7-common-mistakes)
8. [Interview Questions](#8-interview-questions)
9. [Practice Problems](#9-practice-problems)

---

## 1. What are Data Attributes?

- **English:** Data attributes allow developers to store custom information directly inside HTML elements.
- **বাংলা:** HTML element-এর মধ্যে নিজের প্রয়োজন অনুযায়ী অতিরিক্ত তথ্য রাখার জন্য `data-*` attributes ব্যবহার করা হয়।

These attributes do not change the visual appearance of an element by themselves.

---

## 2. Why Do We Use Data Attributes?

- Store custom information.
- Connect HTML elements with JavaScript.
- Store IDs, categories, or status values.
- Create dynamic interfaces.

---

## 3. Syntax

```html
<div data-user-id="101" data-role="admin">
  User Information
</div>
```

### Rules
- Attribute names start with `data-`.
- Use lowercase letters and hyphens in HTML attribute names.
- Attribute values are strings.

---

## 4. JavaScript Dataset

```html
<button id="userBtn" data-user-id="101" data-role="admin">
  View User
</button>

<script>
  const button = document.getElementById("userBtn");

  console.log(button.dataset.userId);
  console.log(button.dataset.role);
</script>
```

### Expected Output
```text
101
admin
```

### Explanation
- `dataset` provides access to custom data attributes.
- `data-user-id` becomes `dataset.userId`.
- `data-role` becomes `dataset.role`.

---

## 5. Updating Data Attributes

```javascript
button.dataset.role = "editor";

console.log(button.dataset.role);
```

### Output
```text
editor
```

---

## 6. Real-Life Use Cases

- Product IDs in shopping websites.
- User IDs in profile cards.
- Categories in filtering systems.
- Status information in dashboards.

---

## 7. Common Mistakes

- Forgetting the `data-` prefix.
- Using incorrect `dataset` property names.
- Assuming `dataset` values are numbers automatically.
- Storing sensitive information in HTML attributes.

---

## 8. Interview Questions

1. What are HTML data attributes?
2. Why do we use `data-*`?
3. What is the `dataset` property?
4. How does `data-user-id` map to `dataset.userId`?
5. What type of value does `dataset` return?

---

## 9. Practice Problems

1. Create a button with `data-product-id`.
2. Create a profile card with `data-user-name` and `data-role`.
3. Read all custom data attributes using JavaScript.
4. Update a user's role using `dataset`.
5. Create three product cards with different data IDs.
