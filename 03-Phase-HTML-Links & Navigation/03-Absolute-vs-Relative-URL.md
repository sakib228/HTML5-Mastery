# 03 — Absolute URL vs Relative URL

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What is a URL?](#1-what-is-a-url)
2. [What is an Absolute URL?](#2-what-is-an-absolute-url)
3. [What is a Relative URL?](#3-what-is-a-relative-url)
4. [Difference Between Absolute and Relative URL](#4-difference-between-absolute-and-relative-url)
5. [Syntax](#5-syntax)
6. [Relative URL Path Examples](#6-relative-url-path-examples)
7. [Real-world Example](#7-real-world-example)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What is a URL?

### English Explanation
URL stands for **Uniform Resource Locator**. It specifies the address of a resource on the internet or within a website.

### সহজ বাংলা Explanation
URL হলো কোনো webpage, image, file অথবা online resource-এর address।

---

## 2. What is an Absolute URL?

An absolute URL contains the complete address of a resource. It generally includes the protocol and domain name.

```html
<a href="[https://www.google.com](https://www.google.com)">
    Google
</a>
```

### সহজ বাংলা Explanation
Absolute URL-এ সম্পূর্ণ address দেওয়া থাকে। এতে সাধারণত protocol এবং domain name থাকে।

---

## 3. What is a Relative URL?

A relative URL specifies the location of a resource relative to the current document or a defined base URL.

```html
<a href="about.html">
    About
</a>
```

### সহজ বাংলা Explanation
Relative URL-এ সম্পূর্ণ domain দেওয়া লাগে না। বর্তমান webpage-এর location অনুযায়ী অন্য file-এর path দেওয়া হয়।

---

## 4. Difference Between Absolute and Relative URL

| Feature | Absolute URL | Relative URL |
| :--- | :--- | :--- |
| **Full Address** | Yes | No |
| **Domain Name** | Usually included | Not required |
| **Protocol** | Usually included | Not required |
| **Common Use** | External websites | Internal files |
| **Example** | `https://example.com` | `about.html` |

---

## 5. Syntax

**Absolute:**
```html
<a href="[https://example.com/page.html](https://example.com/page.html)">
    Visit Page
</a>
```

**Relative:**
```html
<a href="page.html">
    Visit Page
</a>
```

---

## 6. Relative URL Path Examples

### Same Folder
```html
<a href="about.html">About</a>
```

### Child Folder
```html
<a href="pages/contact.html">Contact</a>
```

### Parent Folder
```html
<a href="../index.html">Home</a>
```

### Nested Folder
```html
<a href="../pages/about.html">About</a>
```

---

## 7. Real-world Example

### Project Structure
```text
website/
│
├── index.html
│
├── pages/
│   ├── about.html
│   └── contact.html
│
└── assets/
    └── images/
        └── profile.jpg
```

### From `index.html`
```html
<a href="pages/about.html">About</a>

<a href="pages/contact.html">Contact</a>

<img src="assets/images/profile.jpg" alt="Profile">
```

### From `pages/about.html`
```html
<a href="../index.html">Home</a>

<img src="../assets/images/profile.jpg" alt="Profile">
```

---

## 8. Common Mistakes

1. Using the wrong relative path.
2. Forgetting `../` when navigating to a parent folder.
3. Confusing `/` with `../`.
4. Using a local computer path instead of a website path.
5. Incorrect capitalization in filenames on case-sensitive hosting.

---

## 9. Interview Questions

**Q1. What is an absolute URL?**  
**Answer:** A complete URL that identifies a resource.

**Q2. What is a relative URL?**  
**Answer:** A URL that identifies a resource relative to the current document or base URL.

**Q3. What does `../` mean?**  
**Answer:** It navigates to the parent directory.

**Q4. Which URL is commonly used for internal navigation?**  
**Answer:** Relative URLs are commonly used.

**Q5. Can relative URLs link images?**  
**Answer:** Yes.

---

## 10. Practice Problems

1. Link an external website using an absolute URL.
2. Link `about.html` using a relative URL.
3. Link a file inside a `pages` folder.
4. Navigate from a child folder to the parent folder.
5. Link an image stored inside an `assets` folder.

---

**Previous Topic:** `02 — Href Attribute`  
**Next Topic:** `04 — Internal Links`
