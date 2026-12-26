<h1 align="center">Phase 04 — HTML Lists</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-04-blue?style=for-the-badge" alt="Phase 04">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
  <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner </b><br>
<b> Category : HTML Fundamentals</b>
</p>

![HTML Tables Overview](./assets/html-lists.jpg)

## 📚 Overview

HTML Lists are used to display related items in an organized, clean, and structured way. Whether you are building a simple shopping list, step-by-step instructions, a multi-level navigation menu, or a technical glossary, HTML lists provide semantic structure and readability to web content.

In this phase, you will learn how to create unordered, ordered, and description lists, build nested list structures, apply list attributes, and customize list appearances using CSS.

---

## 🎯 Learning Objectives

After completing this phase, you will be able to:

- Understand the purpose and structure of HTML lists.
- Differentiate between `<ul>`, `<ol>`, and `<dl>` elements.
- Create bulleted (unordered) and numbered (ordered) lists.
- Use `<ol>` attributes such as `type`, `start`, and `reversed`.
- Build term-and-definition structures using description lists (`<dl>`, `<dt>`, `<dd>`).
- Construct multi-level nested lists properly.
- Customize list styles and remove default bullets using CSS.
- Avoid common structural mistakes in HTML lists.

---

## 📑 Table of Contents

1. [What are HTML Lists?](#1-what-are-html-lists)
2. [Types of HTML Lists](#2-types-of-html-lists)
3. [Unordered List (`<ul>`)](#3-unordered-list-ul)
4. [Ordered List (`<ol>`)](#4-ordered-list-ol)
5. [Description List (`<dl>`)](#5-description-list-dl)
6. [Nested Lists](#6-nested-lists)
7. [List Attributes](#7-list-attributes)
8. [Customizing Lists with CSS](#8-customizing-lists-with-css)
9. [Real-Life Use Cases](#9-real-life-use-cases)
10. [Practice Projects](#10-practice-projects)
11. [Phase Completion Checklist](#11-phase-completion-checklist)

---

## 📂 Folder Structure

```text
Phase-04-HTML-Lists/
│
├── README.md
├── 01-unordered-list.md
├── 02-ordered-list.md
├── 03-description-list.md
├── 04-nested-lists.md
├── 05-list-attributes.md
├── 06-customizing-lists-with-css.md
└── projects/
    └── personal-learning-roadmap.html
```

---

## 1. What are HTML Lists?

HTML Lists group related items together in a structured format, making content easier to scan, read, and organize for both users and search engines.

---

## 2. Types of HTML Lists

| List Type | HTML Tag | Purpose |
| :--- | :--- | :--- |
| **Unordered List** | `<ul>` | Displays items without a specific order (bullet points) |
| **Ordered List** | `<ol>` | Displays items in a specific sequence (numbers/letters) |
| **Description List** | `<dl>` | Displays terms (`<dt>`) and their descriptions (`<dd>`) |

---

## 3. Unordered List (`<ul>`)

Used when the order of items does not matter (e.g., skills, shopping lists, navigation menus).

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

---

## 4. Ordered List (`<ol>`)

Used when sequence or ranking matters (e.g., tutorials, step-by-step guides).

```html
<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
</ol>
```

---

## 5. Description List (`<dl>`)

Used for glossaries, FAQs, or key-value style metadata.

```html
<dl>
    <dt>HTML</dt>
    <dd>HTML is used to structure web pages.</dd>
</dl>
```

---

## 6. Nested Lists

A list placed inside an `<li>` of another list to create hierarchical structures (e.g., roadmaps, dropdown menus).

```html
<ul>
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
        </ul>
    </li>
</ul>
```

---

## 7. List Attributes

| Attribute | Tag | Description |
| :--- | :--- | :--- |
| `type` | `<ol>` | Sets numbering style (`1`, `A`, `a`, `I`, `i`) |
| `start` | `<ol>` | Sets the starting number of the list |
| `reversed` | `<ol>` | Reverses the list numbering order |
| `value` | `<li>` | Overrides the number of a specific list item |

---

## 8. Customizing Lists with CSS

```css
ul {
    list-style-type: square; /* Options: disc, circle, square, none */
    padding-left: 20px;
}
```

---

## 9. Real-Life Use Cases

- **Navigation Bars:** `<ul>` + `<a>` styled with CSS.
- **Course Syllabus / Roadmaps:** Multi-level Nested Lists.
- **Recipes & Installation Guides:** Ordered Lists (`<ol>`).
- **Product Specifications / Glossaries:** Description Lists (`<dl>`).

---

## 10. Practice Projects

- **Personal Learning Roadmap** (Combines `<ul>`, `<ol>`, nested lists, and `<dl>`)
- **Restaurant Category Menu** (Multi-level nested lists)
- **Website Navigation Bar** (Unordered list with internal links)
- **Technical Glossary Page** (Description list for web terms)

---

## 11. Phase Completion Checklist

- [ ] Understand Unordered Lists (`<ul>`)
- [ ] Understand Ordered Lists (`<ol>`)
- [ ] Master Ordered List Attributes (`type`, `start`, `reversed`, `value`)
- [ ] Create Description Lists (`<dl>`, `<dt>`, `<dd>`)
- [ ] Build Valid Nested Lists
- [ ] Customize List Markers with CSS (`list-style-type`, `list-style: none`)
- [ ] Complete the Final Practice Project (`Personal Learning Roadmap`)

---

**Previous Phase:** `Phase 03 — Links & Navigation`  
**Next Phase:** `Phase 05 — Tables`

---

HTML5 Mastery | Learn • Practice • Build
