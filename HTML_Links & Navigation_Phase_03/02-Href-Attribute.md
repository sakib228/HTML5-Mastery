# 02 — `href` Attribute

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What is the Href Attribute?](#1-what-is-the-href-attribute)
2. [Why do we use Href?](#2-why-do-we-use-href)
3. [How does Href work?](#3-how-does-href-work)
4. [Syntax](#4-syntax)
5. [Basic Example](#5-basic-example)
6. [Different Href Values](#6-different-href-values)
7. [Real-world Example](#7-real-world-example)
8. [Expected Output](#8-expected-output)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Href Attribute?

### English Explanation
The `href` attribute specifies the URL or destination of a hyperlink. It is commonly used with the HTML anchor (`<a>`) element.

### সহজ বাংলা Explanation
`href` হলো একটি HTML attribute, যা নির্ধারণ করে link-এ click করলে user কোথায় যাবে। অর্থাৎ, link-এর destination নির্ধারণ করে `href`।

---

## 2. Why do we use Href?

We use `href` to:
- Link another webpage
- Connect external websites
- Navigate to page sections
- Open email applications
- Open phone applications
- Link files

---

## 3. How does Href work?

The browser reads the URL specified inside `href`. When a user clicks the link, the browser navigates to that destination.

---

## 4. Syntax

```html
<a href="destination">Link Text</a>
```

---

## 5. Basic Example

```html
<a href="[https://www.google.com](https://www.google.com)">
    Google
</a>
```

---

## 6. Different Href Values

### A. Absolute URL
```html
<a href="[https://www.google.com](https://www.google.com)">
    Google
</a>
```

### B. Relative URL
```html
<a href="about.html">
    About
</a>
```

### C. Email URL
```html
<a href="mailto:example@gmail.com">
    Send Email
</a>
```

### D. Phone URL
```html
<a href="tel:+8801700000000">
    Call Us
</a>
```

### E. Bookmark URL
```html
<a href="#contact">
    Contact Section
</a>
```

### F. Empty Href
```html
<a href="">
    Example
</a>
```

> **Note:** An empty `href` generally resolves to the current document URL. Avoid using it as a placeholder.

---

## 7. Real-world Example

```html
<h1>Contact Information</h1>

<a href="mailto:hello@example.com">
    Email Us
</a>

<br>

<a href="tel:+8801700000000">
    Call Us
</a>
```

---

## 8. Expected Output

```text
Email Us
Call Us
```

- The first link opens the user's email application.
- The second link can open a calling application on supported devices.

---

## 9. Common Mistakes

1. Writing `herf` instead of `href`.
2. Forgetting quotation marks.
3. Using incorrect URL paths.
4. Using `href="#"` as a fake link.
5. Forgetting the correct file extension.

---

## 10. Interview Questions

**Q1. What is `href`?**  
**Answer:** `href` is an attribute that specifies the destination URL of a hyperlink.

**Q2. Is `href` an HTML tag?**  
**Answer:** No. It is an HTML attribute.

**Q3. Which element commonly uses `href`?**  
**Answer:** The anchor (`<a>`) element.

**Q4. Can `href` link to an email address?**  
**Answer:** Yes, by using `mailto:`.

**Q5. What does `href="#about"` mean?**  
**Answer:** It navigates to the element with `id="about"` in the current document.

---

## 11. Practice Problems

1. Create a Google hyperlink.
2. Create an email link.
3. Create a phone link.
4. Create a link to `about.html`.
5. Create a link to an element with ID `services`.

---

**Previous Topic:** `01 — Anchor Tag`  
**Next Topic:** `03 — Absolute vs Relative URL`
