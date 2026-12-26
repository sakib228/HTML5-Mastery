<h1 align="center">Phase 06 — Images & Graphics</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-06-blue?style=for-the-badge" alt="Phase 06">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
  <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner </b><br>
   <b> Category : HTML Fundamentals</b> <br>
   <b>Folder : 🕸️ Images-and-Graphics/`</b>
</p>

## 📚 Overview

Images and graphics bring webpages to life, enhance visual communication, and improve user engagement. In HTML5, handling media effectively goes far beyond just placing an `<img>` tag—it requires understanding file paths, accessibility (`alt` text), layout stability (`width` & `height`), responsive sizing (`srcset`, `sizes`, `<picture>`), performance optimization (`loading="lazy"`), scalable vector graphics (`<svg>`), and interactive image maps.

This module covers everything you need to integrate, optimize, and manage images and vector graphics in modern web projects.

---

## 🎯 Learning Objectives

After completing this phase, you will be able to:

- Embed images properly using the `<img>` void element and `src` attribute.
- Write meaningful, accessible `alt` descriptions and handle decorative images (`alt=""`).
- Prevent layout shifts by defining image `width` and `height` dimensions.
- Navigate local directory structures using relative and root-relative paths.
- Group images with captions semantically using `<figure>` and `<figcaption>`.
- Make images fluid across devices using CSS (`max-width: 100%; height: auto;`).
- Serve resolution-appropriate images using `srcset`, `sizes`, and `<picture>` (art direction & modern formats like WebP/AVIF).
- Optimize page load performance with `loading="lazy"` and `loading="eager"`.
- Embed crisp, scalable vector graphics using external or inline `<svg>`.
- Create interactive clickable regions on images with `<map>` and `<area>`.

---

## 📑 Table of Contents

1. [Core Image Fundamentals](#1-core-image-fundamentals)
2. [Image Paths & Organization](#2-image-paths--organization)
3. [Semantic Captions (`<figure>` & `<figcaption>`)](#3-semantic-captions-figure--figcaption)
4. [Responsive Images & Art Direction](#4-responsive-images--art-direction)
5. [Performance Optimization (`loading`)](#5-performance-optimization-loading)
6. [Scalable Vector Graphics (`<svg>`)](#6-scalable-vector-graphics-svg)
7. [Interactive Image Maps](#7-interactive-image-maps)
8. [Module Topics & File Map](#8-module-topics--file-map)
9. [Practice Project](#9-practice-project)
10. [Phase Completion Checklist](#10-phase-completion-checklist)

---

## 1. Core Image Fundamentals

```html
<img
    src="images/nature.jpg"
    alt="A lush green forest landscape"
    width="600"
    height="400"
>
```

| Attribute | Purpose |
| :--- | :--- |
| `src` | Specifies the relative path or absolute URL of the image |
| `alt` | Provides descriptive fallback text for screen readers and broken links |
| `width` / `height` | Reserves layout space before load to prevent Cumulative Layout Shift (CLS) |

---

## 2. Image Paths & Organization

| Symbol | Meaning | Example |
| :--- | :--- | :--- |
| `./` | Current directory | `./images/logo.png` |
| `../` | Parent directory (one level up) | `../images/banner.jpg` |
| `/` | Root-relative path | `/assets/icons/home.svg` |
| `https://` | External absolute URL | `https://example.com/photo.jpg` |

---

## 3. Semantic Captions (`<figure>` & `<figcaption>`)

```html
<figure>
    <img src="images/forest.jpg" alt="Tall pine trees in morning fog" width="500" height="300">
    <figcaption>Figure 1: Morning fog inside a pine forest.</figcaption>
</figure>
```

---

## 4. Responsive Images & Art Direction

- **Fluid CSS Scaling:**
  ```css
  img {
      max-width: 100%;
      height: auto;
      display: block;
  }
  ```
- **Resolution Switching (`srcset` & `sizes`):** Lets the browser pick the optimal image width (`480w`, `800w`, `1200w`) based on viewport size.
- **Art Direction & Modern Formats (`<picture>`):** Delivers cropped mobile vs. desktop banners or modern `AVIF`/`WebP` formats with a standard `JPG` fallback.

---

## 5. Performance Optimization (`loading`)

| Value | Behavior | Best Used For |
| :--- | :--- | :--- |
| `eager` | Loads immediately on page load | Above-the-fold hero banners & logos |
| `lazy` | Defers loading until near the viewport | Below-the-fold galleries & long articles |

---

## 6. Scalable Vector Graphics (`<svg>`)

Unlike raster images (`JPG`, `PNG`), `SVG` graphics are XML-based vectors that scale infinitely without losing sharpness—ideal for logos, UI icons, and diagrams.

```html
<svg width="100" height="100" viewBox="0 0 100 100" role="img" aria-label="Blue circle">
    <circle cx="50" cy="50" r="40" fill="#2563eb" />
</svg>
```

---

## 7. Interactive Image Maps

Use `<map>` and `<area>` (`shape="rect"`, `circle`, `poly`) alongside the `usemap` attribute to turn specific coordinates of a single image into clickable links.

---

## 8. Module Topics & File Map

```text
05-Images-and-Graphics/
│
├── README.md
├── 01-Image-Tag.md
├── 02-Src-Attribute.md
├── 03-Alt-Attribute.md
├── 04-Width-and-Height.md
├── 05-Image-Paths.md
├── 06-Figure-and-Figcaption.md
├── 07-Responsive-Images.md
├── 08-Srcset-and-Sizes.md
├── 09-Picture-Element.md
├── 10-Image-Loading.md
├── 11-SVG-in-HTML.md
├── 12-Image-Map.md
└── projects/
    └── responsive-image-gallery.html
```

---

## 9. Practice Project

### Project: Responsive Image Gallery
Build a clean, accessible, and responsive image gallery page featuring:
- A main page heading and structured grid/flex layout.
- At least **6 high-quality images** wrapped in `<figure>` and `<figcaption>`.
- Descriptive `alt` text and explicit `width` / `height` attributes on every image.
- Fluid responsive styling (`max-width: 100%; height: auto;`).
- `loading="lazy"` applied to off-screen gallery items.

---

## 10. Phase Completion Checklist

- [ ] Understand the `<img>` void element and `src` attribute
- [ ] Write meaningful `alt` text and empty `alt=""` for decorative graphics
- [ ] Set `width` and `height` attributes to prevent layout shifts
- [ ] Master relative (`./`, `../`) and absolute image paths
- [ ] Group images and captions with `<figure>` and `<figcaption>`
- [ ] Make images responsive with CSS (`max-width: 100%; height: auto`)
- [ ] Implement `srcset` and `sizes` for resolution switching
- [ ] Use `<picture>` and `<source>` for art direction and WebP/AVIF formats
- [ ] Optimize loading speed using `loading="lazy"`
- [ ] Embed external and inline `<svg>` graphics
- [ ] Create clickable regions using `<map>` and `<area>`
- [ ] Complete the Final Project (`Responsive Image Gallery`)

---

**Previous Phase:** `Phase 04 — HTML Lists`  
**Next Phase:** `Phase 06 — HTML Forms`

---

HTML5 Mastery | Learn • Practice • Build
