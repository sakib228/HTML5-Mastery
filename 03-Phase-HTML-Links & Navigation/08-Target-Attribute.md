# 08 — `target` Attribute

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What is the Target Attribute?](#1-what-is-the-target-attribute)
2. [Why do we use Target?](#2-why-do-we-use-target)
3. [Target Attribute Values](#3-target-attribute-values)
4. [Syntax](#4-syntax)
5. [Basic Example](#5-basic-example)
6. [Different Target Values](#6-different-target-values)
7. [Real-world Example](#7-real-world-example)
8. [Security Considerations](#8-security-considerations)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Target Attribute?

### English Explanation
The `target` attribute specifies where the linked resource should open.

### সহজ বাংলা Explanation
`target` attribute নির্ধারণ করে link-এ click করলে webpage কোথায় open হবে।

---

## 2. Why do we use Target?

- Open links in the same tab
- Open links in a new tab
- Open links in a parent browsing context
- Open links in the top-level browsing context

---

## 3. Target Attribute Values

| Value | Meaning |
| :--- | :--- |
| `_self` | Opens in the current browsing context |
| `_blank` | Opens in a new browsing context |
| `_parent` | Opens in the parent context |
| `_top` | Opens in the top-level context |
| Custom name | Opens in a named browsing context |

---

## 4. Syntax

```html
<a href="URL" target="value">
    Link Text
</a>
```

---

## 5. Basic Example

```html
<a href="[https://www.google.com](https://www.google.com)" target="_blank">
    Open Google
</a>
```

---

## 6. Different Target Values

### A. `target="_self"`
```html
<a href="about.html" target="_self">
    About
</a>
```
Opens in the current browsing context.

### B. `target="_blank"`
```html
<a href="[https://github.com](https://github.com)" target="_blank" rel="noopener">
    GitHub
</a>
```
Opens in a new browsing context.

### C. `target="_parent"`
```html
<a href="page.html" target="_parent">
    Open Parent
</a>
```
Opens in the parent browsing context when one exists.

### D. `target="_top"`
```html
<a href="page.html" target="_top">
    Open Top
</a>
```
Opens in the top-level browsing context.

---

## 7. Real-world Example

```html
<nav>
    <a href="index.html" target="_self">
        Home
    </a>

    <a
        href="[https://github.com](https://github.com)"
        target="_blank"
        rel="noopener"
    >
        GitHub
    </a>
</nav>
```

---

## 8. Security Considerations

When opening external websites in a new tab:

```html
<a
    href="[https://example.com](https://example.com)"
    target="_blank"
    rel="noopener noreferrer"
>
    Visit Website
</a>
```

- `noopener` prevents access through `window.opener`.
- `noreferrer` prevents sending referrer information and also implies `noopener`.

---

## 9. Common Mistakes

1. Using `_blank` for every link unnecessarily.
2. Forgetting security considerations.
3. Confusing `_self` and `_blank`.
4. Thinking `_parent` always creates a new tab.
5. Using `target` values incorrectly.

---

## 10. Interview Questions

**Q1. What is the `target` attribute?**  
**Answer:** It specifies where the linked resource opens.

**Q2. What is the default `target` value?**  
**Answer:** `_self`.

**Q3. What does `_blank` do?**  
**Answer:** Opens the linked resource in a new browsing context.

**Q4. What is the difference between `_self` and `_blank`?**  
**Answer:** `_self` uses the current context, while `_blank` opens a new context.

**Q5. What does `_top` mean?**  
**Answer:** It targets the top-level browsing context.

---

## 11. Practice Problems

1. Create a link using `_self`.
2. Create a link using `_blank`.
3. Create an external link with `noopener`.
4. Test links inside an `iframe` to understand `_parent` and `_top`.

---

**Previous Topic:** `07 — Phone Links`  
**Next Topic:** `09 — Download Attribute`
