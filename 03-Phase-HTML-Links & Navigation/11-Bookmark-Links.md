# 11 — Bookmark Links

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What are Bookmark Links?](#1-what-are-bookmark-links)
2. [Why do we use Bookmark Links?](#2-why-do-we-use-bookmark-links)
3. [How do Bookmark Links work?](#3-how-do-bookmark-links-work)
4. [Syntax](#4-syntax)
5. [Basic Example](#5-basic-example)
6. [Multiple Bookmark Links](#6-multiple-bookmark-links)
7. [Real-world Example: Table of Contents](#7-real-world-example-table-of-contents)
8. [Back to Top Link](#8-back-to-top-link)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What are Bookmark Links?

### English Explanation
Bookmark links allow users to navigate directly to a specific section of the same webpage or another webpage. They are also known as **fragment links** or **in-page links**.

### সহজ বাংলা Explanation
একটি webpage-এর নির্দিষ্ট section-এ সরাসরি যাওয়ার link-কে Bookmark Link বলা হয়। এতে পুরো page scroll না করেও নির্দিষ্ট section-এ যাওয়া যায়।

---

## 2. Why do we use Bookmark Links?

- Create a Table of Contents
- Navigate to specific sections
- Build long-page navigation
- Improve user experience
- Create back-to-top links

---

## 3. How do Bookmark Links work?

Bookmark links use:
- `id` attribute on the destination element.
- `href="#id"` on the anchor element.

The browser navigates to the element with the matching `id`.

---

## 4. Syntax

```html
<a href="#section-name">
    Go to Section
</a>

<section id="section-name">
    <h2>Section Name</h2>
</section>
```

---

## 5. Basic Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Bookmark Example</title>
</head>
<body>

    <h1>HTML Tutorial</h1>

    <a href="#about">Go to About</a>

    <br><br><br><br><br><br>

    <section id="about">
        <h2>About HTML</h2>

        <p>
            HTML is used to structure webpages.
        </p>
    </section>

</body>
</html>
```

---

## 6. Multiple Bookmark Links

```html
<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
</nav>

<section id="home">
    <h2>Home</h2>
</section>

<section id="about">
    <h2>About</h2>
</section>

<section id="services">
    <h2>Services</h2>
</section>

<section id="contact">
    <h2>Contact</h2>
</section>
```

---

## 7. Real-world Example: Table of Contents

```html
<h1>HTML Learning Guide</h1>

<h2>Table of Contents</h2>

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#elements">HTML Elements</a></li>
    <li><a href="#attributes">HTML Attributes</a></li>
</ul>

<section id="introduction">
    <h2>Introduction</h2>
    <p>Introduction to HTML.</p>
</section>

<section id="elements">
    <h2>HTML Elements</h2>
    <p>Learn about HTML elements.</p>
</section>

<section id="attributes">
    <h2>HTML Attributes</h2>
    <p>Learn about HTML attributes.</p>
</section>
```

---

## 8. Back to Top Link

```html
<a href="#top">Back to Top</a>
```

The browser's `top` fragment targets the top of the document. You can also create your own target:

```html
<body id="top">

    <h1>My Website</h1>

    <!-- Page Content -->

    <a href="#top">Back to Top</a>

</body>
```

---

## 9. Common Mistakes

1. Forgetting the `id` attribute.
2. Using a different `id` in `href`.
3. Using duplicate `id` values on the same page.
4. Using spaces in `id` values unnecessarily.
5. Forgetting the `#` symbol in `href`.

---

## 10. Interview Questions

**Q1. What is a bookmark link?**  
**Answer:** A link that navigates to a specific section of a webpage.

**Q2. Which attribute identifies the destination section?**  
**Answer:** The `id` attribute.

**Q3. How do you link to an element with ID `about`?**  
**Answer:** Use `href="#about"`.

**Q4. Can bookmark links work across different webpages?**  
**Answer:** Yes. For example, `about.html#team` navigates to the element with ID `team` on `about.html`.

**Q5. Can multiple elements have the same ID?**  
**Answer:** IDs should be unique within a document.

---

## 11. Practice Problems

1. Create a Table of Contents.
2. Create five sections on one webpage.
3. Connect each section with bookmark links.
4. Create a Back to Top link.
5. Create links to sections on another webpage.

---

**Previous Topic:** `10 — Page Navigation`  
**Phase Completed:** `Phase 03 — Links & Navigation`  
**Next Phase:** `Phase 04 — Lists`
