# 🖱️ HTML Draggable Attribute

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `03-Draggable-Attribute.md`

---

## Table of Contents

1. [What is the Draggable Attribute?](#1-what-is-the-draggable-attribute)
2. [Values](#2-values)
3. [Syntax](#3-syntax)
4. [Example](#4-example)
5. [JavaScript Drag Event](#5-javascript-drag-event)
6. [Important Drag Events](#6-important-drag-events)
7. [Important Notes](#7-important-notes)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Draggable Attribute?

- **English:** The `draggable` attribute specifies whether an element can be dragged.
- **বাংলা:** কোনো HTML element-কে mouse দিয়ে drag করা যাবে কি না, সেটি `draggable` attribute দিয়ে নির্ধারণ করা হয়।

---

## 2. Values

| Value | Meaning |
| :--- | :--- |
| `true` | Element is draggable |
| `false` | Element is not draggable |
| `auto` | Browser default behavior |

---

## 3. Syntax

```html
<div draggable="true">
  Drag Me
</div>
```

---

## 4. Example

```html
<div draggable="true">
  HTML Card
</div>

<p draggable="false">
  This paragraph is not draggable.
</p>
```

---

## 5. JavaScript Drag Event

```html
<div id="box" draggable="true">
  Drag Me
</div>

<script>
  const box = document.getElementById("box");

  box.addEventListener("dragstart", () => {
    console.log("Dragging started!");
  });
</script>
```

### Expected Output
```text
Dragging started!
```
The message appears when dragging starts.

---

## 6. Important Drag Events

| Event | Purpose |
| :--- | :--- |
| `dragstart` | Dragging begins |
| `drag` | Element is being dragged |
| `dragend` | Dragging finishes |
| `dragenter` | Dragged item enters a target |
| `dragover` | Dragged item moves over a target |
| `dragleave` | Dragged item leaves a target |
| `drop` | Item is dropped |

---

## 7. Important Notes

- `draggable` is a global HTML attribute.
- Its value must be explicitly set to `true` or `false`.
- Making an element draggable does not automatically create a complete drop system.
- JavaScript is commonly used to control drag-and-drop behavior.

---

## 8. Real-Life Use Cases

- Moving task cards.
- Rearranging dashboard items.
- Dragging files into upload areas.
- Building visual editors.

---

## 9. Common Mistakes

- Forgetting `draggable="true"`.
- Assuming `draggable` automatically handles dropping.
- Forgetting JavaScript event handlers.
- Not providing a keyboard-accessible alternative.

---

## 10. Interview Questions

1. What is the `draggable` attribute?
2. What are its values?
3. What is the `dragstart` event?
4. What is the difference between `drag` and `dragend`?
5. Does `draggable` create a complete drag-and-drop system?

---

## 11. Practice Problems

1. Make a `div` draggable.
2. Make an `image` draggable.
3. Detect the `dragstart` event.
4. Detect the `dragend` event.
5. Create three draggable cards.
