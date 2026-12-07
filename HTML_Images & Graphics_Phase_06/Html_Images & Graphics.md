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
## 6. Figure and Figcaption

### English Explanation
The `<figure>` element represents self-contained content, such as an image, diagram, illustration, or code example. The `<figcaption>` element provides a caption or description for that content.

### সহজ বাংলা Explanation
`<figure>` দিয়ে image বা diagram-এর মতো content-কে একটি meaningful group হিসেবে রাখা হয়। `<figcaption>` দিয়ে সেই image বা content-এর caption দেওয়া হয়।

### Syntax
```html
<figure>
    <img src="mountain.jpg" alt="A mountain landscape">
    <figcaption>Beautiful mountain landscape</figcaption>
</figure>
```

### Code Example
```html
<article>
    <h2>Nature Photography</h2>

    <figure>
        <img
            src="images/forest.jpg"
            alt="A green forest with tall trees"
            width="500"
            height="300"
        >

        <figcaption>
            Figure 1: A beautiful green forest.
        </figcaption>
    </figure>
</article>
```

### Expected Output
The webpage displays an image with a caption below it.

### Real-life Use Cases
- Blog article images
- Educational diagrams
- Scientific illustrations
- Photography galleries
- Charts and graphs

> **Important:** A `<figure>` does not have to contain an image. It can also contain other self-contained content.

---

## 7. Responsive Images

### English Explanation
Responsive images adapt to different screen sizes and available layout space. A responsive image should fit its container without overflowing or breaking the layout.

A common CSS technique is:
```css
img {
    max-width: 100%;
    height: auto;
}
```

### সহজ বাংলা Explanation
Responsive image এমন image, যা mobile, tablet এবং desktop-এর মতো বিভিন্ন screen size অনুযায়ী নিজের জায়গা adjust করতে পারে। সাধারণত `max-width: 100%` এবং `height: auto` ব্যবহার করা হয়।

### Code Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Image</title>

    <style>
        .responsive-image {
            max-width: 100%;
            height: auto;
            display: block;
        }
    </style>
</head>
<body>

    <h1>Responsive Image Example</h1>

    <img
        src="images/nature.jpg"
        alt="Beautiful nature"
        class="responsive-image"
        width="1200"
        height="800"
    >

</body>
</html>
```

### How It Works
- `max-width: 100%` prevents the image from becoming wider than its container.
- `height: auto` preserves the image's aspect ratio.
- `display: block` removes the extra inline-image baseline space.

### Real-life Use Cases
- Mobile-friendly websites
- Responsive blog layouts
- Product galleries
- Portfolio websites

---

## 8. Srcset and Sizes

### English Explanation
The `srcset` attribute provides multiple image files so the browser can choose an appropriate image. The `sizes` attribute describes how much space the image is expected to occupy at different viewport widths. Together, they help browsers select suitable image resources.

### সহজ বাংলা Explanation
একই image-এর একাধিক size থাকলে `srcset` দিয়ে সেগুলো browser-কে দেওয়া যায়। `sizes` browser-কে জানায় বিভিন্ন screen size-এ image কতটুকু জায়গা নেবে। এতে browser প্রয়োজন অনুযায়ী উপযুক্ত image নির্বাচন করতে পারে।

### Syntax
```html
<img
    src="small.jpg"
    srcset="small.jpg 480w, medium.jpg 800w, large.jpg 1200w"
    sizes="(max-width: 600px) 100vw, (max-width: 1000px) 80vw, 800px"
    alt="Nature landscape"
>
```

### Code Example
```html
<img
    src="images/nature-800.jpg"
    srcset="
        images/nature-480.jpg 480w,
        images/nature-800.jpg 800w,
        images/nature-1200.jpg 1200w
    "
    sizes="
        (max-width: 600px) 100vw,
        (max-width: 1000px) 80vw,
        800px
    "
    alt="Green forest landscape"
    width="1200"
    height="800"
>
```

### Understanding `w` Descriptors

| Descriptor | Meaning |
| :--- | :--- |
| `480w` | Image resource is 480 pixels wide |
| `800w` | Image resource is 800 pixels wide |
| `1200w` | Image resource is 1200 pixels wide |

### Important Difference
- `src` provides a default image fallback.
- `srcset` provides multiple image candidates.
- `sizes` describes the expected rendered image width under different conditions.

> **Note:** `srcset` can also use pixel-density descriptors such as `1x` and `2x`. Do not mix width (`w`) and pixel-density (`x`) descriptors in the same `srcset`.

### Real-life Use Cases
- High-resolution product images
- Mobile and desktop image optimization
- Responsive photography websites
- Performance-focused websites

---
## 9. Picture Element

### English Explanation
The `<picture>` element allows developers to provide different image sources for different conditions. It is useful for:
- Art direction
- Different image formats
- Different screen conditions

The `<source>` element is placed inside `<picture>`, followed by an `<img>` fallback.

### সহজ বাংলা Explanation
`<picture>` ব্যবহার করে screen size বা supported image format অনুযায়ী আলাদা image দেওয়া যায়। যেমন desktop-এ wide image এবং mobile-এ portrait image দেখানো সম্ভব।

### Syntax
```html
<picture>
    <source media="(max-width: 600px)" srcset="mobile.jpg">
    <source media="(min-width: 601px)" srcset="desktop.jpg">

    <img src="desktop.jpg" alt="Beautiful landscape">
</picture>
```

### Code Example — Art Direction
```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="images/mobile-banner.jpg"
    >

    <source
        media="(min-width: 601px)"
        srcset="images/desktop-banner.jpg"
    >

    <img
        src="images/desktop-banner.jpg"
        alt="Website promotional banner"
        width="1200"
        height="500"
    >
</picture>
```

### Code Example — Modern Image Format
```html
<picture>
    <source srcset="images/photo.avif" type="image/avif">
    <source srcset="images/photo.webp" type="image/webp">

    <img
        src="images/photo.jpg"
        alt="A beautiful natural scene"
        width="800"
        height="500"
    >
</picture>
```

### Important Concepts
- `<picture>` is a container for alternative image sources.
- `<source>` defines image candidates and conditions.
- `<img>` provides the fallback and carries the `alt` text.
- The browser selects a suitable supported source.

### Real-life Use Cases
- Mobile-specific banners
- WebP or AVIF image delivery
- Different crops for desktop and mobile
- Performance optimization

---

## 10. Image Loading

### English Explanation
The `loading` attribute controls when the browser should load an image.

Common values:

| Value | Meaning |
| :--- | :--- |
| `eager` | Load the image immediately |
| `lazy` | Delay loading until the image is near the viewport |

### সহজ বাংলা Explanation
একটি webpage-তে অনেক image থাকলে সব image একসাথে load করার প্রয়োজন নাও হতে পারে। `loading="lazy"` ব্যবহার করলে screen-এর কাছাকাছি না আসা পর্যন্ত browser image load পিছিয়ে দিতে পারে।

### Code Example — Lazy Loading
```html
<img
    src="images/gallery-1.jpg"
    alt="Mountain view"
    loading="lazy"
    width="600"
    height="400"
>
```

### Code Example — Eager Loading
```html
<img
    src="images/hero-banner.jpg"
    alt="Main website banner"
    loading="eager"
    width="1200"
    height="500"
>
```

### Best Practices
- Use `loading="lazy"` for images below the initial viewport.
- Avoid lazy-loading the main hero image when it is immediately visible.
- Keep `width` and `height` dimensions to reduce layout shifts.
- Use optimized image formats and file sizes.

### Real-life Use Cases
- Long blog pages
- Product listing pages
- Image galleries
- News websites

> **Important:** Lazy loading is a loading optimization, not an image compression technique.

---

## 11. SVG in HTML

### English Explanation
SVG stands for **Scalable Vector Graphics**. SVG is an XML-based vector image format. Unlike raster images such as JPG and PNG, SVG graphics can scale without losing sharpness.

SVG can be used for:
- Icons
- Logos
- Charts
- Illustrations
- Simple diagrams

### সহজ বাংলা Explanation
SVG হলো vector-based graphics format। JPG বা PNG বড় করলে অনেক সময় image pixelated হয়ে যায়। কিন্তু SVG সাধারণত বড় বা ছোট করলেও sharp থাকে।

### Method 1 — Using SVG as an Image
```html
<img src="images/logo.svg" alt="Company logo" width="150" height="150">
```

### Method 2 — Inline SVG
```html
<svg
    width="150"
    height="150"
    viewBox="0 0 150 150"
    xmlns="[http://www.w3.org/2000/svg](http://www.w3.org/2000/svg)"
    role="img"
    aria-labelledby="circle-title"
>
    <title id="circle-title">Blue circle</title>

    <circle
        cx="75"
        cy="75"
        r="60"
        fill="blue"
    />
</svg>
```

### Understanding SVG Attributes

| Attribute | Meaning |
| :--- | :--- |
| `width` | SVG display width |
| `height` | SVG display height |
| `viewBox` | Defines the SVG coordinate system |
| `circle` | Draws a circle |
| `cx` | Circle center X position |
| `cy` | Circle center Y position |
| `r` | Circle radius |
| `fill` | Defines the fill color |

### Method 3 — SVG as a Link
```html
<a href="index.html">
    <img src="images/home-icon.svg" alt="Home">
</a>
```

### Real-life Use Cases
- Website logos
- Navigation icons
- Scalable illustrations
- Simple data visualizations
