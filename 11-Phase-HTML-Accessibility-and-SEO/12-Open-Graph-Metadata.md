# 12. Open Graph Metadata

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how Open Graph metadata controls the appearance of webpage previews when shared on social media platforms.

## 📚 Table of Contents

- [1. What is Open Graph?](#1-what-is-open-graph)
- [2. Why is Open Graph Important?](#2-why-is-open-graph-important)
- [3. Where Do We Add Open Graph Tags?](#3-where-do-we-add-open-graph-tags)
- [4. Important Open Graph Properties](#4-important-open-graph-properties)
- [5. Open Graph Example](#5-open-graph-example)
- [6. Complete HTML Example](#6-complete-html-example)
- [7. Open Graph Image](#7-open-graph-image)
- [8. Open Graph vs Meta Description](#8-open-graph-vs-meta-description)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Best Practices](#10-best-practices)
- [11. Interview Questions](#11-interview-questions)
- [12. Practice Tasks](#12-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What is Open Graph?

**Open Graph** is a metadata protocol that helps webpages provide structured information when shared on social media and other platforms.

It was originally introduced by Facebook.

Open Graph metadata can control:
- Preview title.
- Preview description.
- Preview image.
- Page URL.
- Content type.

---

## 2. Why is Open Graph Important?

When someone shares a webpage, social platforms may display a preview card. Open Graph helps define how that preview should appear.

### Benefits
- Creates attractive link previews.
- Makes shared content easier to recognize.
- Provides a relevant title and description.
- Helps users understand shared links.
- Improves the presentation of shared content.

> Open Graph controls social sharing previews. It is not itself a direct search ranking factor.

---

## 3. Where Do We Add Open Graph Tags?

Open Graph metadata is added inside the HTML `<head>` element.

### Syntax

```html
<meta property="og:title" content="Page Title">
```

> Open Graph uses the `property` attribute to identify each metadata property.

---

## 4. Important Open Graph Properties

| Property | Purpose |
| :--- | :--- |
| `og:title` | Title of the shared webpage |
| `og:type` | Type of content |
| `og:image` | Preview image |
| `og:url` | Canonical URL of the shared page |
| `og:description` | Description of the webpage |
| `og:image:alt` | Text alternative describing the preview image |

### 4.1 `og:title`
Defines the title shown in the preview.

```html
<meta property="og:title" content="Learn HTML from Beginner to Advanced">
```

### 4.2 `og:type`
Defines the type of content.

```html
<meta property="og:type" content="website">
```

Common values include:
- `website`
- `article`
- `profile`
- `video.other`

### 4.3 `og:image`
Defines the image used in the preview.

```html
<meta
  property="og:image"
  content="[https://example.com/images/preview.jpg](https://example.com/images/preview.jpg)">
```

> Use an absolute URL so sharing platforms can locate the image.

### 4.4 `og:url`
Defines the URL of the shared page.

```html
<meta
  property="og:url"
  content="[https://example.com/html-tutorial](https://example.com/html-tutorial)">
```

### 4.5 `og:description`
Provides a description for the shared preview.

```html
<meta
  property="og:description"
  content="Explore HTML concepts with examples and practical exercises.">
```

### 4.6 `og:image:alt`
Provides alternative text describing the preview image.

```html
<meta
  property="og:image:alt"
  content="HTML tutorial displayed in a code editor">
```

---

## 5. Open Graph Example

```html
<meta property="og:title" content="My Developer Portfolio">

<meta property="og:type" content="website">

<meta
  property="og:url"
  content="[https://example.com/portfolio](https://example.com/portfolio)">

<meta
  property="og:image"
  content="[https://example.com/images/portfolio-preview.jpg](https://example.com/images/portfolio-preview.jpg)">

<meta
  property="og:description"
  content="Explore my web development projects, skills, and portfolio.">

<meta
  property="og:image:alt"
  content="Preview of my developer portfolio website">
```

---

## 6. Complete HTML Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">

  <meta
    name="viewport"
    content="width=device-width, initial-scale=1.0">

  <title>My Developer Portfolio</title>

  <meta
    name="description"
    content="Explore my frontend development projects and technical skills.">

  <!-- Open Graph Metadata -->

  <meta property="og:title" content="My Developer Portfolio">

  <meta property="og:type" content="website">

  <meta
    property="og:url"
    content="[https://example.com/portfolio](https://example.com/portfolio)">

  <meta
    property="og:image"
    content="[https://example.com/images/portfolio-preview.jpg](https://example.com/images/portfolio-preview.jpg)">

  <meta
    property="og:description"
    content="Explore my projects, skills, and web development journey.">

  <meta
    property="og:image:alt"
    content="Developer portfolio website preview">

</head>
<body>

  <main>
    <h1>Welcome to My Portfolio</h1>

    <p>
      Explore my web development projects and skills.
    </p>
  </main>

</body>
</html>
```

---

## 7. Open Graph Image

The `og:image` property defines the image that may appear when a page is shared.

### Recommended Practices
- Use a high-quality image.
- Use an appropriate aspect ratio.
- Make sure the image is publicly accessible.
- Use an absolute URL.
- Avoid unnecessarily large files.
- Ensure important text and visuals are not cropped.

> A commonly used preview image size is **1200 × 630 pixels**. Different platforms may crop or display images differently.

---

## 8. Open Graph vs Meta Description

| Feature | Meta Description | Open Graph |
| :--- | :--- | :--- |
| **Main Purpose** | Search result summary | Social sharing preview |
| **HTML Attribute** | `name` | `property` |
| **Example** | `name="description"` | `property="og:title"` |
| **Used By** | Search engines | Social platforms and sharing services |
| **Controls Preview Image** | No | Yes, using `og:image` |

> Both can be included in the same webpage.

---

## 9. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Missing `og:title` | Add a descriptive title |
| Missing `og:image` | Provide a preview image |
| Using an invalid image URL | Use a publicly accessible absolute URL |
| Missing `og:description` | Add a relevant summary |
| Incorrect `og:url` | Use the correct page URL |
| Duplicate or misleading metadata | Keep metadata accurate |
| Forgetting image accessibility text | Add `og:image:alt` where appropriate |

---

## 10. Best Practices

1. Add Open Graph metadata inside `<head>`.
2. Use a unique title for each page.
3. Write a useful description.
4. Use a high-quality preview image.
5. Use absolute URLs.
6. Keep `og:url` accurate.
7. Add image alternative text.
8. Test how shared links appear on target platforms.
9. Update preview metadata when page content changes.

---

## 11. Interview Questions

**Q1. What is Open Graph?**  
Open Graph is a metadata protocol that helps define how webpages appear when shared on social platforms.

**Q2. Where do we add Open Graph metadata?**  
Inside the HTML `<head>` element.

**Q3. What is `og:title`?**  
It defines the title of a shared webpage.

**Q4. What is `og:image`?**  
It specifies the image used in a shared link preview.

**Q5. What is `og:description`?**  
It provides a description for the shared webpage preview.

**Q6. What is the difference between Open Graph and meta description?**  
Meta description provides a webpage summary often used by search engines, while Open Graph defines information used in social sharing previews.

---

## 12. Practice Tasks

1. Add Open Graph metadata to your portfolio.
2. Add `og:title`.
3. Add `og:description`.
4. Add `og:image`.
5. Add `og:url`.
6. Add `og:type`.
7. Add `og:image:alt`.
8. Test your page's social preview using an appropriate platform debugging tool.

---

## ✅ Final Checklist

- [ ] Understand Open Graph.
- [ ] Know why it is used.
- [ ] Understand important OG properties.
- [ ] Add Open Graph metadata.
- [ ] Understand `og:image`.
- [ ] Understand Open Graph vs meta description.
- [ ] Avoid common mistakes.
- [ ] Complete practice tasks.

**Next Topic:** HTML Validation
