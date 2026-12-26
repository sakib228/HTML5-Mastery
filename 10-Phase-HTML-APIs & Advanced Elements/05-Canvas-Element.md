# 🎨 HTML Canvas Element

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `05-Canvas-Element.md`

---

## Table of Contents

1. [What is Canvas?](#1-what-is-canvas)
2. [Why Do We Use Canvas?](#2-why-do-we-use-canvas)
3. [Syntax](#3-syntax)
4. [Canvas with JavaScript](#4-canvas-with-javascript)
5. [Important Canvas Methods](#5-important-canvas-methods)
6. [Drawing a Circle](#6-drawing-a-circle)
7. [Canvas vs SVG](#7-canvas-vs-svg)
8. [Important Notes](#8-important-notes)
9. [Real-Life Use Cases](#9-real-life-use-cases)
10. [Common Mistakes](#10-common-mistakes)
11. [Interview Questions](#11-interview-questions)
12. [Practice Problems](#12-practice-problems)

---

## 1. What is Canvas?

- **English:** The `<canvas>` element provides a drawable area for rendering graphics using JavaScript.
- **বাংলা:** `<canvas>` হলো HTML-এর একটি drawing area, যেখানে JavaScript ব্যবহার করে shape, image, animation এবং graphics তৈরি করা যায়।

---

## 2. Why Do We Use Canvas?

- Draw shapes.
- Create charts.
- Build games.
- Create animations.
- Manipulate pixels and images.

---

## 3. Syntax

```html
<canvas id="myCanvas" width="400" height="200">
  Your browser does not support canvas.
</canvas>
```

---

## 4. Canvas with JavaScript

```html
<canvas id="myCanvas" width="300" height="150"></canvas>

<script>
  const canvas = document.getElementById("myCanvas");
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = "blue";
  ctx.fillRect(20, 20, 150, 80);
</script>
```

### Expected Output
A blue rectangle appears inside the canvas.

---

## 5. Important Canvas Methods

| Method | Purpose |
| :--- | :--- |
| `getContext("2d")` | Gets the 2D drawing context |
| `fillRect()` | Draws a filled rectangle |
| `strokeRect()` | Draws a rectangle outline |
| `clearRect()` | Clears a rectangular area |
| `beginPath()` | Starts a new path |
| `arc()` | Creates an arc or circle path |
| `fill()` | Fills a path |
| `stroke()` | Draws a path outline |
| `fillText()` | Draws filled text |
| `drawImage()` | Draws an image |

---

## 6. Drawing a Circle

```html
<canvas id="circleCanvas" width="200" height="150"></canvas>

<script>
  const canvas = document.getElementById("circleCanvas");
  const ctx = canvas.getContext("2d");

  ctx.beginPath();
  ctx.arc(100, 75, 40, 0, Math.PI * 2);
  ctx.fillStyle = "orange";
  ctx.fill();
</script>
```

### Expected Output
An orange circle appears.

---

## 7. Canvas vs SVG

| Canvas | SVG |
| :--- | :--- |
| Pixel-based drawing surface | Vector-based graphics |
| Drawn using JavaScript | Can be written directly in HTML |
| Suitable for many dynamic pixels | Suitable for scalable shapes |
| Individual shapes are not separate DOM elements | SVG shapes are DOM elements |
| Resolution-dependent | Scales without losing vector quality |

---

## 8. Important Notes

- Canvas is initially blank.
- JavaScript is needed for drawing.
- CSS controls the canvas display size, while HTML attributes define its drawing dimensions.
- CSS resizing without matching drawing dimensions can distort graphics.
- Provide fallback content inside `<canvas>`.

---

## 9. Real-Life Use Cases

- Browser games.
- Drawing applications.
- Data visualization.
- Image editing tools.
- Animated graphics.

---

## 10. Common Mistakes

- Forgetting `getContext("2d")`.
- Using incorrect canvas dimensions.
- Confusing CSS size with drawing resolution.
- Forgetting `beginPath()` when creating separate paths.
- Not providing fallback content.

---

## 11. Interview Questions

1. What is the Canvas element?
2. Why is JavaScript required for Canvas drawing?
3. What does `getContext("2d")` return?
4. What is the purpose of `fillRect()`?
5. What is the difference between Canvas and SVG?

---

## 12. Practice Problems

1. Draw a rectangle.
2. Draw a circle.
3. Draw a triangle.
4. Display text inside Canvas.
5. Create a simple drawing application.
