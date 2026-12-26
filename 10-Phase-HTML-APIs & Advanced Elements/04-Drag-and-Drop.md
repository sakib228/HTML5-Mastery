# 📦 HTML Drag and Drop API

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `04-Drag-and-Drop.md`

---

## Table of Contents

1. [What is Drag and Drop?](#1-what-is-drag-and-drop)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Main Drag and Drop Events](#3-main-drag-and-drop-events)
4. [Important DataTransfer Object](#4-important-datatransfer-object)
5. [Complete Example](#5-complete-example)
6. [Why preventDefault()?](#6-why-preventdefault)
7. [Real-Life Use Cases](#7-real-life-use-cases)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What is Drag and Drop?

- **English:** Drag and Drop is a browser feature that allows users to move data or elements from one location to another using dragging and dropping.
- **বাংলা:** Mouse দিয়ে কোনো item ধরে এক জায়গা থেকে অন্য জায়গায় নিয়ে ছেড়ে দেওয়ার interaction-কে Drag and Drop বলে।

---

## 2. Why Do We Use It?

- Move task cards.
- Upload files.
- Rearrange items.
- Build interactive interfaces.

---

## 3. Main Drag and Drop Events

| Event | Purpose |
| :--- | :--- |
| `dragstart` | Starts dragging |
| `drag` | Fires while dragging |
| `dragend` | Ends dragging |
| `dragenter` | Enters a drop target |
| `dragover` | Moves over a drop target |
| `dragleave` | Leaves a drop target |
| `drop` | Drops the item |

---

## 4. Important DataTransfer Object

The `dataTransfer` object transfers data during a drag operation.

### Important Methods

| Method | Purpose |
| :--- | :--- |
| `setData()` | Stores drag data |
| `getData()` | Retrieves drag data |
| `clearData()` | Removes stored drag data |

---

## 5. Complete Example

```html
<div
  id="dragItem"
  draggable="true"
>
  Drag This Item
</div>

<div id="dropZone">
  Drop Here
</div>

<script>
  const item = document.getElementById("dragItem");
  const zone = document.getElementById("dropZone");

  item.addEventListener("dragstart", (event) => {
    event.dataTransfer.setData("text/plain", "Hello HTML");
  });

  zone.addEventListener("dragover", (event) => {
    event.preventDefault();
  });

  zone.addEventListener("drop", (event) => {
    event.preventDefault();

    const data = event.dataTransfer.getData("text/plain");

    zone.textContent = data;
  });
</script>
```

### Expected Behavior
1. Drag the item.
2. Move it over the drop zone.
3. Release the mouse.
4. The drop zone displays `Hello HTML`.

---

## 6. Why `preventDefault()`?

By default, browsers may not allow an element to act as a drop target. Calling `event.preventDefault()` inside `dragover` allows the drop operation.

---

## 7. Real-Life Use Cases

- Kanban task boards.
- File upload interfaces.
- Image arrangement tools.
- Dashboard customization.

---

## 8. Common Mistakes

- Forgetting `draggable="true"`.
- Not calling `preventDefault()` in `dragover`.
- Forgetting to transfer data.
- Reading data before it is available.
- Ignoring accessibility alternatives.

---

## 9. Interview Questions

1. What is the Drag and Drop API?
2. What is `dataTransfer`?
3. What does `setData()` do?
4. What does `getData()` do?
5. Why is `preventDefault()` used in `dragover`?
6. What is the difference between `dragenter` and `dragleave`?

---

## 10. Practice Problems

1. Create a draggable card.
2. Create a drop zone.
3. Transfer text using `setData()`.
4. Retrieve text using `getData()`.
5. Build a simple task board with multiple drop zones.
