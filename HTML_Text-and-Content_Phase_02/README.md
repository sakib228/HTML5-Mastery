# Phase 01 — HTML Document Structure

> **Level:** Beginner  
> **Category:** HTML Fundamentals  
> **Goal:** Understand how every valid, accessible, and responsive HTML webpage is structured.

---

## Overview

HTML Document Structure is one of the most important concepts in web development. Every HTML webpage follows a specific document structure. Understanding this structure helps developers create valid, accessible, and responsive webpages.

---

## Folder Contents & Table of Contents

| # | Topic | Focus Area |
| :- | :--- | :--- |
| 01 | **DOCTYPE Declaration** | Standards mode vs. quirks mode (`<!DOCTYPE html>`) |
| 02 | **HTML Element** | Document root element & `lang` attribute |
| 03 | **Head Element** | Metadata, stylesheets, and external resources |
| 04 | **Body Element** | Main visible webpage content |
| 05 | **Meta Tag** | Description, author, theme color, and document metadata |
| 06 | **Title Tag** | Browser tab title vs. `<h1>` heading |
| 07 | **Character Encoding** | `UTF-8` support for English, Bangla, and international text |
| 08 | **Viewport Meta Tag** | Mobile screen scaling (`width=device-width, initial-scale=1.0`) |
| 09 | **Favicon** | Adding `.ico`, `.png`, and `.svg` browser tab icons |
| 10 | **Linking CSS** | Inline, internal, and external stylesheets (`<link>`) |
| 11 | **Linking JavaScript** | `<script>` placement, `defer`, and `async` behavior |

*(নোট: আপনার ফোল্ডারে থাকা `.md` ফাইলগুলোর নাম অনুযায়ী ওপরের টপিকগুলোতে লিংক যুক্ত করে নিতে পারেন, যেমন: `[DOCTYPE Declaration](./01-doctype.md)`।)*

---

## Learning Objectives

After completing this phase, you will understand:

- What `<!DOCTYPE html>` is and why it matters.
- What the `<html>` root element does.
- The difference between `<head>` and `<body>`.
- The purpose of the `<meta>` tag.
- Character encoding and `UTF-8`.
- How the viewport meta tag supports responsive layouts.
- How to define an HTML document title (`<title>`).
- How to add a favicon.
- How to connect external CSS.
- How to connect external JavaScript.
- How the `defer` attribute works.

---

## Basic HTML5 Boilerplate

Every HTML project should start with a proper document structure:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
</head>
<body>

    <h1>Hello World!</h1>

</body>
</html>
```

---

## Important Concepts

| Element / Declaration | Purpose |
| :--- | :--- |
| `<!DOCTYPE html>` | Declares HTML document type |
| `<html>` | Root element of the document |
| `lang` | Defines the primary document language |
| `<head>` | Contains metadata and resource links |
| `<body>` | Contains visible webpage content |
| `<meta>` | Provides document metadata |
| `<title>` | Defines the document title shown in browser tabs |
| `<link>` | Connects external resources (CSS, favicon) |
| `<script>` | Embeds or connects JavaScript |
| `defer` | Defers script execution until HTML parsing is complete |

---

## Practice Tasks

1. Create a basic HTML5 document.
2. Change the document language to Bangla (`lang="bn"`).
3. Add your own webpage title.
4. Add UTF-8 character encoding (`<meta charset="UTF-8">`).
5. Add the viewport meta tag (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`).
6. Create a favicon for your webpage.
7. Connect an external CSS file.
8. Connect an external JavaScript file.
9. Experiment with JavaScript with and without `defer`.

---

## Completion Checklist

- [ ] I understand `<!DOCTYPE html>`.
- [ ] I understand the `<html>` root element.
- [ ] I understand `<head>` and `<body>`.
- [ ] I understand `<meta>` tags.
- [ ] I understand `UTF-8`.
- [ ] I understand viewport.
- [ ] I can create a favicon.
- [ ] I can connect external CSS.
- [ ] I can connect external JavaScript.
- [ ] I understand the `defer` attribute.

---

**Next Phase:** Text Formatting & Content.
