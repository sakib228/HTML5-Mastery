# Phase 04 — HTML Lists

- **Level:** Beginner to Intermediate
- **Technology:** HTML5
- **Phase:** 04

HTML Lists are used to display related items in an organized and structured way.

## 📚 Table of Contents

1. [What are HTML Lists?](#1-what-are-html-lists)
2. [Types of HTML Lists](#2-types-of-html-lists)
3. [Unordered List](#3-unordered-list)
4. [Ordered List](#4-ordered-list)
5. [Description List](#5-description-list)
6. [Nested Lists](#6-nested-lists)
7. [List Attributes](#7-list-attributes)
8. [Customizing Lists with CSS](#8-customizing-lists-with-css)
9. [Real-Life Use Cases](#9-real-life-use-cases)
10. [Common Mistakes](#10-common-mistakes)
11. [Interview Questions](#11-interview-questions)
12. [Practice Problems](#12-practice-problems)
13. [Final Practice Project](#13-final-practice-project)

---

## 1. What are HTML Lists?

### English Explanation
HTML Lists are used to group related items together in a structured format. Lists make information easier to read, understand, and organize.

### সহজ বাংলা Explanation
HTML List ব্যবহার করা হয় একাধিক related item-কে সুন্দরভাবে সাজিয়ে দেখানোর জন্য। যেমন:
- Shopping List
- Student Names
- Course Topics
- Website Navigation Menu

### Example
```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

### Expected Output
```text
- HTML
- CSS
- JavaScript
```

---

## 2. Types of HTML Lists

HTML provides three main types of lists:

| List Type | HTML Tag | Purpose |
| :--- | :--- | :--- |
| **Unordered List** | `<ul>` | Items without a specific order |
| **Ordered List** | `<ol>` | Items in a specific order |
| **Description List** | `<dl>` | Terms and their descriptions |

---

## 3. Unordered List

### What is an Unordered List?
An Unordered List displays items using bullet points.

### Why do we use it?
- Display shopping lists
- Show website menu items
- List skills and technologies
- Display items without a specific sequence

### Syntax
```html
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>
```

### Example
```html
<h2>My Skills</h2>

<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>React</li>
</ul>
```

### Expected Output
```text
My Skills
- HTML
- CSS
- JavaScript
- React
```
## 4. Ordered List

### What is an Ordered List?
An Ordered List displays items in a specific sequence, usually with numbers or letters.

### Why do we use it?
- Display step-by-step instructions
- Show rankings
- Create numbered tutorials
- Present ordered information

### Syntax
```html
<ol>
    <li>First Item</li>
    <li>Second Item</li>
    <li>Third Item</li>
</ol>
```

### Example
```html
<h2>How to Become a Web Developer</h2>

<ol>
    <li>Learn HTML</li>
    <li>Learn CSS</li>
    <li>Learn JavaScript</li>
    <li>Learn React</li>
</ol>
```

### Expected Output
```text
1. Learn HTML
2. Learn CSS
3. Learn JavaScript
4. Learn React
```

### Ordered List Attributes

#### 1. `type` Attribute
Changes the numbering style.

```html
<ol type="1">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<ol type="A">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<ol type="a">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<ol type="I">
    <li>HTML</li>
    <li>CSS</li>
</ol>

<ol type="i">
    <li>HTML</li>
    <li>CSS</li>
</ol>
```

| Type | Output Style |
| :--- | :--- |
| `1` | `1, 2, 3` |
| `A` | `A, B, C` |
| `a` | `a, b, c` |
| `I` | `I, II, III` |
| `i` | `i, ii, iii` |

#### 2. `start` Attribute
Defines the starting number.

```html
<ol start="5">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

**Output:**
```text
5. HTML
6. CSS
7. JavaScript
```

### Important Tags
- `<ul>`: Defines an unordered list.
- `<li>`: Defines a list item.

---
