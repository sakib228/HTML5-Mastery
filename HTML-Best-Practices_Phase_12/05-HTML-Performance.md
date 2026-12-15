# ⚡ HTML Performance Optimization

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Learn how HTML structure, image optimization, and resource loading hints affect webpage loading speed and user experience.

## 📚 Table of Contents

- [1. What Is HTML Performance?](#1-what-is-html-performance)
- [2. Why Performance Matters](#2-why-performance-matters)
- [3. Factors Affecting Performance](#3-factors-affecting-performance)
- [4. Image Optimization](#4-image-optimization)
- [5. Resource Loading](#5-resource-loading)
- [6. Code Examples](#6-code-examples)
- [7. Performance Tools](#7-performance-tools)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. What Is HTML Performance?

### English Explanation
**HTML performance** refers to how efficiently a browser can receive, parse, and use an HTML document and its referenced resources to display a webpage.

HTML is only one part of website performance. CSS, JavaScript, images, fonts, network conditions, server response, and browser rendering also matter.

### সহজ বাংলা Explanation
একটি webpage কত দ্রুত load হয় এবং user কত দ্রুত content দেখতে ও ব্যবহার করতে পারে, তার সঙ্গে HTML structure এবং HTML থেকে load হওয়া resources-এর সম্পর্ক রয়েছে।

শুধু HTML ছোট করলেই website fast হয় না। Images, CSS, JavaScript, fonts এবং server performance-ও গুরুত্বপূর্ণ।

---

## 2. Why Performance Matters

- Improves user experience.
- Reduces unnecessary network requests and data transfer.
- Helps users on slower connections.
- Improves perceived loading speed.
- Supports better Core Web Vitals.
- Can contribute to better search experience.

---

## 3. Factors Affecting Performance

| Factor | Impact |
| :--- | :--- |
| **Large images** | Increase download time |
| **Too many resources** | Increase network work |
| **Render-blocking CSS** | Can delay rendering |
| **Blocking JavaScript** | Can delay HTML parsing |
| **Large fonts** | Increase resource transfer |
| **Poor server response** | Delays document delivery |
| **Unnecessary embeds** | Add extra loading work |
| **Layout shifts** | Create unstable visual experience |

---

## 4. Image Optimization

Images often account for a large part of webpage downloads.

### Best Practices
- Choose suitable image dimensions.
- Compress images.
- Use modern formats such as WebP or AVIF when appropriate.
- Provide descriptive `alt` text.
- Specify `width` and `height` to help reserve layout space.
- Use responsive images when different sizes are needed.
- Lazy-load suitable off-screen images.
- Do not lazy-load the main above-the-fold/LCP image unnecessarily.

### Example

```html
<img
  src="course-thumbnail.webp"
  alt="HTML course dashboard showing lesson topics"
  width="800"
  height="450"
>
```

---

## 5. Resource Loading

### `defer`

A deferred external classic script is downloaded while HTML parsing continues and executes after parsing finishes, before `DOMContentLoaded`.

```html
<script src="app.js" defer></script>
```

### `async`

An async external classic script is downloaded while HTML parsing continues, then executes as soon as it is ready. Its execution order is not guaranteed.

```html
<script src="analytics.js" async></script>
```

### `preload`

Use preload for important resources needed soon by the current page.

```html
<link
  rel="preload"
  href="/fonts/site-font.woff2"
  as="font"
  type="font/woff2"
  crossorigin
>
```

> Use resource hints carefully. Preloading too many resources can compete for bandwidth.

---

## 6. Code Examples

### Example 01 — Efficient Document Setup

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Performance-Friendly Page</title>

    <link rel="stylesheet" href="style.css">

    <script src="app.js" defer></script>
  </head>

  <body>
    <main>
      <h1>Welcome</h1>

      <img
        src="banner.webp"
        alt="A student learning web development"
        width="1200"
        height="500"
      >
    </main>
  </body>
</html>
```

### Example 02 — Responsive Image

```html
<img
  src="image-800.webp"
  srcset="
    image-400.webp 400w,
    image-800.webp 800w,
    image-1200.webp 1200w
  "
  sizes="(max-width: 600px) 100vw, 800px"
  alt="Students working together on a project"
  width="800"
  height="533"
>
```

### Expected Output
- The browser can choose an appropriate image resource based on viewport and layout information.
- The image has descriptive alternative text.
- Dimensions help the browser reserve layout space.

---

## 7. Performance Tools

| Tool | Purpose |
| :--- | :--- |
| **Lighthouse** | Audit performance and other quality areas |
| **PageSpeed Insights** | Analyze real-world and lab performance data |
| **Chrome DevTools** | Inspect network and rendering behavior |
| **WebPageTest** | Test page loading under different conditions |
| **Network Panel** | Inspect resource sizes and loading time |

---

## 8. Common Mistakes

- Uploading huge images without optimization.
- Loading unnecessary scripts.
- Using `async` when script execution order matters.
- Preloading too many resources.
- Lazy-loading the main visible image.
- Forgetting image dimensions.
- Embedding too many third-party widgets.
- Treating minification as the only performance solution.

---

## 9. Interview Questions

1. What is web performance?
2. How does HTML affect page performance?
3. Why should images be optimized?
4. What is the difference between `async` and `defer`?
5. What does `preload` do?
6. Why should image dimensions be specified?
7. What are Core Web Vitals?
8. What is render-blocking CSS?
9. Which tools can audit website performance?
10. Does minifying HTML guarantee a fast website?

---

## 10. Practice Problems

1. Create a page with optimized images.
2. Add `width` and `height` to all content images.
3. Load a classic JavaScript file using `defer`.
4. Compare `async` and `defer` behavior using DevTools.
5. Run Lighthouse on one of your previous projects.
6. Identify the largest resources in the Network panel.

---

## 🔁 Quick Revision

- Optimize images and resources.
- Use `defer` for suitable scripts.
- Use `async` when execution order does not matter.
- Preload only critical resources.
- Measure performance with tools instead of guessing.
