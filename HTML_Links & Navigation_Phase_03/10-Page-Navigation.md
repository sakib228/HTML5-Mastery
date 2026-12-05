# 10 — Page Navigation

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What is Page Navigation?](#1-what-is-page-navigation)
2. [Why do we use Navigation?](#2-why-do-we-use-navigation)
3. [How does Navigation work?](#3-how-does-navigation-work)
4. [Navigation Element Syntax](#4-navigation-element-syntax)
5. [Basic Example](#5-basic-example)
6. [Multi-page Website Structure](#6-multi-page-website-structure)
7. [Real-world Example](#7-real-world-example)
8. [Navigation Best Practices](#8-navigation-best-practices)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is Page Navigation?

### English Explanation
Page navigation allows users to move between different webpages within a website.

### সহজ বাংলা Explanation
একটি website-এর বিভিন্ন page-এর মধ্যে যাতায়াত করার ব্যবস্থাকে Page Navigation বলা হয়।

---

## 2. Why do we use Navigation?

- Improve user experience
- Organize website pages
- Help visitors find information
- Connect important pages
- Provide consistent website structure

---

## 3. How does Navigation work?

HTML navigation commonly uses:
- `<nav>` element
- `<a>` anchor elements
- `href` attributes

The `<nav>` element represents a section containing navigation links.

---

## 4. Navigation Element Syntax

```html
<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="contact.html">Contact</a>
</nav>
```

---

## 5. Basic Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Navigation Example</title>
</head>
<body>

    <header>
        <h1>My Website</h1>

        <nav>
            <a href="index.html">Home</a>
            <a href="about.html">About</a>
            <a href="services.html">Services</a>
            <a href="contact.html">Contact</a>
        </nav>
    </header>

</body>
</html>
```

---

## 6. Multi-page Website Structure

```text
my-website/
│
├── index.html
├── about.html
├── services.html
└── contact.html
```

Every page can share the same navigation structure.

---

## 7. Real-world Example

An educational website may have:

```html
<nav>
    <a href="index.html">Home</a>
    <a href="courses.html">Courses</a>
    <a href="tutorials.html">Tutorials</a>
    <a href="about.html">About</a>
    <a href="contact.html">Contact</a>
</nav>
```

---

## 8. Navigation Best Practices

- Use meaningful link names.
- Keep navigation consistent.
- Use semantic `<nav>` elements.
- Avoid unnecessary links.
- Make sure every destination exists.
- Use CSS to improve visual appearance.
- Ensure keyboard accessibility.

---

## 9. Common Mistakes

1. Using incorrect file paths.
2. Creating broken navigation links.
3. Using too many navigation links.
4. Using unclear text.
5. Forgetting semantic structure.

---

## 10. Interview Questions

**Q1. What is the `nav` element?**  
**Answer:** It represents a section containing major navigation links.

**Q2. Is `nav` a semantic HTML element?**  
**Answer:** Yes.

**Q3. Can a webpage contain multiple `nav` elements?**  
**Answer:** Yes, when there are separate navigation sections.

**Q4. Which element creates clickable navigation links?**  
**Answer:** The anchor (`<a>`) element.

---

## 11. Practice Problems

1. Create a website navigation menu.
2. Build a four-page website.
3. Connect all pages.
4. Create a course navigation system.
5. Build a portfolio navigation structure.

---

**Previous Topic:** `09 — download Attribute`  
**Next Topic:** `11 — Bookmark Links`
