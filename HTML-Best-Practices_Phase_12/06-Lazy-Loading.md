# 💤 HTML Lazy Loading

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Learn how native lazy loading defers off-screen images and iframes to reduce initial page load work and improve user experience.

## 📚 Table of Contents

- [1. What Is Lazy Loading?](#1-what-is-lazy-loading)
- [2. Why Use Lazy Loading?](#2-why-use-lazy-loading)
- [3. Loading Attribute](#3-loading-attribute)
- [4. Lazy vs Eager Loading](#4-lazy-vs-eager-loading)
- [5. Image Lazy Loading](#5-image-lazy-loading)
- [6. Iframe Lazy Loading](#6-iframe-lazy-loading)
- [7. When Not to Use Lazy Loading](#7-when-not-to-use-lazy-loading)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Interview Questions](#9-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. What Is Lazy Loading?

### English Explanation
**Lazy loading** is a technique that delays loading certain resources until they are closer to being needed.

For HTML images and iframes, browsers support native lazy loading through the `loading` attribute.

### সহজ বাংলা Explanation
একটি webpage open করার সময় সব image বা iframe একসঙ্গে load না করে, প্রয়োজনের কাছাকাছি আসলে load করানোর পদ্ধতিকে **Lazy Loading** বলে।

ধরো, একটি page-এ ২০টি image আছে। User প্রথমে শুধু উপরের অংশ দেখছে। নিচের image-গুলো সঙ্গে সঙ্গে download না করে পরে load করা যেতে পারে।

---

## 2. Why Use Lazy Loading?

- Reduces unnecessary initial downloads.
- Saves bandwidth.
- Can improve initial page loading.
- Helps pages containing many images or embeds.
- Improves experience for users with slower connections.

---

## 3. Loading Attribute

The `loading` attribute supports these values for images and iframes:

| Value | Meaning |
| :--- | :--- |
| `lazy` | Browser may defer loading until the resource is near the viewport |
| `eager` | Load immediately; do not defer using lazy-loading behavior |
| `auto` | Browser decides the loading behavior |

---

## 4. Lazy vs Eager Loading

### Lazy Loading

```html
<img
  src="gallery-image.webp"
  alt="A beautiful landscape"
  width="800"
  height="600"
  loading="lazy"
>
```

### Eager Loading

```html
<img
  src="hero-banner.webp"
  alt="Welcome to our website"
  width="1200"
  height="500"
  loading="eager"
>
```

> **Important:** `eager` does not guarantee that an image will be the first resource downloaded. It simply tells the browser not to defer it through lazy loading.

---

## 5. Image Lazy Loading

Use `loading="lazy"` for images that are below the initial viewport or otherwise unlikely to be needed immediately.

```html
<section>
  <h2>Our Gallery</h2>

  <img
    src="image-01.webp"
    alt="A mountain covered in snow"
    width="600"
    height="400"
    loading="lazy"
  >

  <img
    src="image-02.webp"
    alt="A lake surrounded by green trees"
    width="600"
    height="400"
    loading="lazy"
  >
</section>
```

---

## 6. Iframe Lazy Loading

The `loading` attribute also works with `<iframe>` elements.

```html
<iframe
  src="[https://www.youtube.com/embed/VIDEO_ID](https://www.youtube.com/embed/VIDEO_ID)"
  title="HTML tutorial video"
  width="560"
  height="315"
  loading="lazy"
  allowfullscreen
>
</iframe>
```

> This can reduce the initial work required to load third-party embedded content.

---

## 7. When Not to Use Lazy Loading

Avoid lazy-loading resources that are immediately important to the user.

**Examples:**
- Main hero image.
- Important above-the-fold content image.
- Likely Largest Contentful Paint (LCP) image.

For an important hero image, consider normal loading or `fetchpriority="high"` when appropriate.

### Example

```html
<img
  src="hero-banner.webp"
  alt="Welcome to our learning platform"
  width="1200"
  height="500"
  fetchpriority="high"
>
```

> Use high fetch priority selectively, not on every image.

---

## 8. Common Mistakes

- Lazy-loading every image.
- Lazy-loading the main hero image unnecessarily.
- Forgetting `width` and `height`.
- Assuming lazy loading compresses images.
- Assuming `loading="lazy"` means the resource loads only after scrolling.
- Using lazy loading without testing performance.

---

## 9. Interview Questions

1. What is lazy loading?
2. Why is lazy loading useful?
3. What is the purpose of the `loading` attribute?
4. What is the difference between `lazy` and `eager`?
5. Can we lazy-load iframes?
6. Should we lazy-load the hero image?
7. Does lazy loading reduce image file size?
8. How can lazy loading improve initial page loading?
9. What is LCP?
10. Why should image dimensions be specified?

---

## 10. Practice Problems

1. Create a webpage with ten gallery images.
2. Add `loading="lazy"` to suitable off-screen images.
3. Keep the main hero image eagerly available.
4. Add lazy loading to an embedded YouTube iframe.
5. Compare page loading before and after lazy loading using DevTools.

---

## 🔁 Quick Revision

- Lazy loading delays loading until resources are near being needed.
- Use `loading="lazy"` for suitable off-screen images and iframes.
- Avoid lazy-loading important above-the-fold images.
- Set image dimensions.
- Measure the real performance impact.
