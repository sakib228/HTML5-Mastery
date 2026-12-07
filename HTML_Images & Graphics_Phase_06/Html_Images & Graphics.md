# Phase 05 — Images & Graphics

- **Level:** Beginner to Intermediate
- **Technology:** HTML5
- **Phase:** 05
- **Folder:** `05-Images-and-Graphics/`
- **Goal:** Learn how to add images, control their dimensions, create responsive images, use SVG graphics, and build image maps in HTML.

## 📚 Table of Contents

1. [Image Tag](#1-image-tag)
2. [Src Attribute](#2-src-attribute)
3. [Alt Attribute](#3-alt-attribute)
4. [Width and Height](#4-width-and-height)
5. [Image Paths](#5-image-paths)
6. [Figure and Figcaption](#6-figure-and-figcaption)
7. [Responsive Images](#7-responsive-images)
8. [Srcset and Sizes](#8-srcset-and-sizes)
9. [Picture Element](#9-picture-element)
10. [Image Loading](#10-image-loading)
11. [SVG in HTML](#11-svg-in-html)
12. [Image Map](#12-image-map)
13. [Common Mistakes](#13-common-mistakes)
14. [Interview Questions](#14-interview-questions)
15. [Practice Problems](#15-practice-problems)
16. [Final Project — Responsive Image Gallery](#16-final-project--responsive-image-gallery)
17. [Suggested Folder Structure](#17-suggested-folder-structure)
18. [Learning Checklist](#18-learning-checklist)

---

## 1. Image Tag

### English Explanation
The HTML `<img>` tag is used to display an image on a webpage. It is a **void element**, which means it does not have a closing tag.

The `<img>` element commonly uses:
- `src` — Specifies the image location.
- `alt` — Provides alternative text.
- `width` — Sets the image width.
- `height` — Sets the image height.

### সহজ বাংলা Explanation
HTML-এ webpage-তে কোনো ছবি দেখানোর জন্য `<img>` tag ব্যবহার করা হয়। এটি একটি void element। তাই এর আলাদা closing tag নেই।

### Syntax
```html
<img src="image.jpg" alt="Description of image">
```

### Code Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Image Example</title>
</head>
<body>

    <h1>My Favorite Place</h1>

    <img
        src="images/nature.jpg"
        alt="Beautiful green nature"
        width="400"
        height="250"
    >

</body>
</html>
```

### Expected Output
A heading named `"My Favorite Place"` and an image of nature will appear on the webpage, if the image path is correct.

### Real-life Use Cases
- Displaying product images in an online store
- Showing profile pictures
- Displaying blog thumbnails
- Adding banners and illustrations

---

## 2. Src Attribute

### English Explanation
The `src` attribute specifies the path or URL of the image that the browser should display. `src` stands for **source**.

It can contain:
1. A relative file path.
2. An absolute URL.

### সহজ বাংলা Explanation
`src` attribute browser-কে বলে দেয় ছবিটি কোথায় আছে। ছবির সঠিক path না দিলে browser ছবিটি খুঁজে পাবে না।

### Syntax
```html
<img src="image-path" alt="Image description">
```

### Code Example — Relative Path
```html
<img src="images/profile.jpg" alt="My profile picture">
```

### Code Example — Absolute URL
```html
<img
    src="[https://example.com/images/nature.jpg](https://example.com/images/nature.jpg)"
    alt="Nature"
>
```

### Expected Output
The browser displays the image if the specified source exists and is accessible.

### Real-life Use Cases
- Loading images from a project folder
- Displaying images hosted on a CDN
- Loading product images from an image server

> **Important:** External image URLs may stop working if the remote image is deleted or access is restricted.

---
