# Phase 06 — Images & Graphics

- **Level:** Beginner to Intermediate
- **Technology:** HTML5
- **Phase:** 06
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
## 3. Alt Attribute

### English Explanation
The `alt` attribute provides alternative text for an image. It is useful when:
- An image cannot load.
- A screen reader describes the page to a visually impaired user.
- The image is unavailable.

Good `alt` text describes the meaningful information of an image.

### সহজ বাংলা Explanation
কোনো image load না হলে অথবা screen reader ব্যবহার করলে `alt` attribute ছবির বিকল্প description দেয়। এটি website accessibility এবং SEO-এর জন্যও গুরুত্বপূর্ণ।

### Syntax
```html
<img src="student.jpg" alt="A student reading a book">
```

### Code Example
```html
<h2>Student Profile</h2>

<img
    src="student.jpg"
    alt="A student reading a programming book"
>
```

### Decorative Images
যদি কোনো image শুধু decoration-এর জন্য ব্যবহার করা হয় এবং অতিরিক্ত তথ্য না দেয়, তাহলে empty `alt` ব্যবহার করা যায়।

```html
<img src="decorative-line.png" alt="">
```

### Good vs Bad Alt Text

| Bad Alt Text | Better Alt Text |
| :--- | :--- |
| `image` | A red bicycle beside a tree |
| `photo` | A student writing in a notebook |
| `picture123` | A golden retriever playing in a park |

### Real-life Use Cases
- Screen-reader accessibility
- Image fallback information
- Better understanding of image content
- Supporting accessible websites

> **Important:** `alt` attribute-এ keyword stuffing করা উচিত নয়। Image-এর প্রকৃত অর্থ বর্ণনা করো।

---

## 4. Width and Height

### English Explanation
The `width` and `height` attributes define the displayed dimensions of an image. They help the browser reserve the required space before the image loads, reducing unexpected layout shifts. HTML dimension values are generally specified in CSS pixels.

### সহজ বাংলা Explanation
`width` দিয়ে image-এর প্রস্থ এবং `height` দিয়ে উচ্চতা নির্ধারণ করা হয়। এগুলো ব্যবহার করলে image load হওয়ার আগেই browser তার জন্য জায়গা রাখতে পারে।

### Syntax
```html
<img
    src="photo.jpg"
    alt="A beautiful landscape"
    width="400"
    height="300"
>
```

### Code Example
```html
<img
    src="images/mountain.jpg"
    alt="Mountain covered with snow"
    width="500"
    height="300"
>
```

### CSS Alternative
```html
<img
    src="images/mountain.jpg"
    alt="Snow-covered mountain"
    class="mountain-image"
>
```

```css
.mountain-image {
    width: 500px;
    height: auto;
}
```

### Important Concept
If you change only the width and want to preserve the image's original proportions, use `height: auto` in CSS. If both width and height are forced to unrelated proportions, the image may look stretched or distorted.

### Real-life Use Cases
- Product image sizing
- Profile image dimensions
- Blog thumbnails
- Image layout stability

---

## 5. Image Paths

### English Explanation
An image path tells the browser where an image file is located. There are two common types:
1. Relative path
2. Absolute path

### সহজ বাংলা Explanation
Image path হলো image file-এর location বা ঠিকানা। Project folder-এর ভেতরে image থাকলে relative path ব্যবহার করা যায়। আর সম্পূর্ণ web address থাকলে absolute URL ব্যবহার করা হয়।

### Example Folder Structure
```text
my-project/
│
├── index.html
│
├── images/
│   ├── profile.jpg
│   └── nature.png
│
└── pages/
    └── about.html
```

### Relative Path Examples

1. **Same folder:**
```html
<img src="profile.jpg" alt="Profile">
```

2. **Inside a subfolder:**
```html
<img src="images/profile.jpg" alt="Profile">
```

3. **Move one directory up:**
```html
<img src="../images/profile.jpg" alt="Profile">
```

4. **From `pages/about.html` to the main `images` folder:**
```html
<img src="../images/nature.png" alt="Nature">
```

### Absolute URL Example
```html
<img
    src="[https://example.com/assets/logo.png](https://example.com/assets/logo.png)"
    alt="Company logo"
>
```

### Path Symbols

| Symbol | Meaning |
| :--- | :--- |
| `./` | Current directory |
| `../` | Parent directory |
| `/` | Root-relative path |
| `https://` | External web address |

### Common Mistakes
- Writing the wrong folder name
- Using the wrong file extension
- Ignoring uppercase and lowercase differences on case-sensitive servers
- Forgetting `../` when moving between folders

---
