# 📐 HTML SVG Basics

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `06-SVG-Basics.md`

---

## Table of Contents

1. [What is SVG?](#1-what-is-svg)
2. [Why Do We Use SVG?](#2-why-do-we-use-svg)
3. [Syntax & Basic Circle Example](#3-syntax--basic-circle-example)
4. [Common SVG Elements](#4-common-svg-elements)
5. [SVG Rectangle](#5-svg-rectangle)
6. [SVG Line](#6-svg-line)
7. [SVG with CSS](#7-svg-with-css)
8. [SVG vs Canvas](#8-svg-vs-canvas)
9. [Real-Life Use Cases](#9-real-life-use-cases)
10. [Common Mistakes](#10-common-mistakes)
11. [Interview Questions](#11-interview-questions)
12. [Practice Problems](#12-practice-problems)

---

## 1. What is SVG?

- **English:** **SVG** stands for **Scalable Vector Graphics**. It is an XML-based format for defining two-dimensional vector graphics directly in HTML.
- **বাংলা:** **SVG** হলো **Scalable Vector Graphics**, যা XML-ভিত্তিক vector graphics তৈরি করতে ব্যবহৃত হয় এবং যেকোনো screen size-এ quality না হারিয়ে scale করতে পারে।

---

## 2. Why Do We Use SVG?

- Crisp and sharp rendering on high-DPI displays.
- Scales cleanly without pixelation.
- Elements exist directly in the DOM and can be styled with CSS or controlled via JavaScript.
- Ideal for icons, logos, illustrations, and simple vector graphics.

---

## 3. Syntax & Basic Circle Example

```html
<svg width="200" height="120">
  <circle
    cx="100"
    cy="60"
    r="40"
    fill="orange"
  />
</svg>
```

### Expected Output
An orange circle appears.

---

## 4. Common SVG Elements

| Element | Purpose |
| :--- | :--- |
| `<svg>` | SVG container |
| `<circle>` | Creates a circle |
| `<rect>` | Creates a rectangle |
| `<line>` | Creates a line |
| `<ellipse>` | Creates an ellipse |
| `<polygon>` | Creates a polygon |
| `<polyline>` | Creates connected lines |
| `<path>` | Creates complex shapes |
| `<text>` | Displays text |

---

## 5. SVG Rectangle

```html
<svg width="250" height="150">
  <rect
    x="20"
    y="20"
    width="150"
    height="80"
    fill="blue"
  />
</svg>
```

---

## 6. SVG Line

```html
<svg width="200" height="100">
  <line
    x1="10"
    y1="10"
    x2="180"
    y2="80"
    stroke="red"
    stroke-width="4"
  />
</svg>
```

---

## 7. SVG with CSS

```html
<svg width="150" height="150">
  <circle class="myCircle" cx="75" cy="75" r="50" />
</svg>

<style>
  .myCircle {
    fill: purple;
    stroke: black;
    stroke-width: 3;
  }
</style>
```

---

## 8. SVG vs Canvas

- SVG uses vector graphics.
- Canvas uses a drawable bitmap surface.
- SVG shapes can be selected and styled as DOM elements.
- Canvas drawing is generally performed through JavaScript.

---

## 9. Real-Life Use Cases

- Website logos.
- Navigation icons.
- Charts and diagrams.
- Illustrations.
- Scalable UI graphics.

---

## 10. Common Mistakes

- Forgetting the SVG namespace when using standalone SVG files.
- Using incorrect coordinates.
- Ignoring `viewBox` when building scalable SVG graphics.
- Using complex SVG when a simple HTML/CSS solution is enough.

---

## 11. Interview Questions

1. What does SVG stand for?
2. Is SVG vector-based or pixel-based?
3. What is the purpose of the `viewBox` attribute?
4. What is the difference between SVG and Canvas?
5. Can SVG be styled using CSS?

---

## 12. Practice Problems

1. Create a circle using SVG.
2. Create a rectangle.
3. Draw a line.
4. Create a simple house using SVG shapes.
5. Build a basic logo using SVG.
