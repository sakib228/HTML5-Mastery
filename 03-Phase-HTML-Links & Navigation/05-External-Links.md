# 05 — External Links

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What are External Links?](#1-what-are-external-links)
2. [Why do we use External Links?](#2-why-do-we-use-external-links)
3. [How do External Links work?](#3-how-do-external-links-work)
4. [Syntax](#4-syntax)
5. [Basic Example](#5-basic-example)
6. [Target and Rel Attributes](#6-target-and-rel-attributes)
7. [Real-world Example](#7-real-world-example)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What are External Links?

### English Explanation
External links connect a webpage to a resource located on another website or domain.

### সহজ বাংলা Explanation
একটি website থেকে অন্য website-এ যাওয়ার link-কে External Link বলা হয়।

---

## 2. Why do we use External Links?

- Reference external resources
- Connect social media profiles
- Provide additional information
- Link documentation
- Share useful websites

---

## 3. How do External Links work?

External links generally use **absolute URLs**.

```html
<a href="[https://developer.mozilla.org/](https://developer.mozilla.org/)">
    MDN Documentation
</a>
```

---

## 4. Syntax

```html
<a href="[https://example.com](https://example.com)">
    Visit Website
</a>
```

---

## 5. Basic Example

```html
<h1>Useful Websites</h1>

<a href="[https://www.google.com](https://www.google.com)">
    Google
</a>

<br>

<a href="[https://github.com](https://github.com)">
    GitHub
</a>

<br>

<a href="[https://developer.mozilla.org](https://developer.mozilla.org)">
    MDN
</a>
```

---

## 6. Target and Rel Attributes

```html
<a
    href="[https://github.com](https://github.com)"
    target="_blank"
    rel="noopener"
>
    Visit GitHub
</a>
```

- `target="_blank"` opens the link in a new browsing context, usually a new tab.
- `rel="noopener"` prevents the opened page from accessing the opener window.

> **Note:** Modern browsers generally provide implicit `noopener` behavior for `_blank`, but explicitly including it is still a clear practice.

---

## 7. Real-world Example

```html
<footer>
    <h2>Follow Me</h2>

    <a href="[https://github.com/](https://github.com/)">
        GitHub
    </a>

    <a href="[https://www.linkedin.com/](https://www.linkedin.com/)">
        LinkedIn
    </a>
</footer>
```

---

## 8. Common Mistakes

1. Forgetting `https://` in an absolute URL.
2. Using incorrect domain names.
3. Opening links in new tabs unnecessarily.
4. Using unsafe target patterns without considering `rel`.
5. Writing unclear link text.

---

## 9. Interview Questions

**Q1. What are external links?**  
**Answer:** Links that navigate to another website or domain.

**Q2. Which URL type is commonly used for external links?**  
**Answer:** Absolute URL.

**Q3. What does `target="_blank"` do?**  
**Answer:** It opens the linked resource in a new browsing context.

**Q4. What is `rel="noopener"`?**  
**Answer:** It prevents the newly opened page from accessing the original window through `window.opener`.

---

## 10. Practice Problems

1. Create a link to GitHub.
2. Create a link to MDN.
3. Create links to three social media websites.
4. Open an external link in a new tab.
5. Use `rel="noopener"` with a new-tab link.

---

**Previous Topic:** `04 — Internal Links`  
**Next Topic:** `06 — Email Links`
