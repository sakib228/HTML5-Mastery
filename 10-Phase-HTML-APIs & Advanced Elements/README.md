<h1 align="center">🚀 Phase 10 — HTML5 APIs & Advanced Elements</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-10-blue?style=for-the-badge" alt="Phase 10">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
   <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner & Intermediate </b><br>
   <b>Category : HTML Fundamentals</b><br>
   <b>Goal : Understand semantic HTML elements and learn how to build meaningful, accessible, and well-structured webpages.</b>
</p>


## 📖 About This Phase

Welcome to **Phase 10 — HTML5 APIs & Advanced Elements** of **HTML5 Mastery**.  
In this phase, you will explore advanced HTML elements, custom data attributes, browser capabilities, interactive features, graphics, and Web Components.

HTML provides the structure for these features, while CSS and JavaScript help create their appearance, behavior, and interactions.

---

## 🎯 Learning Goals

By completing this phase, you will learn how to:

- Use custom `data-*` attributes.
- Make HTML elements editable using `contenteditable`.
- Understand draggable elements.
- Implement Drag and Drop interactions.
- Draw graphics using the Canvas API.
- Understand SVG graphics.
- Display task progress using `<progress>`.
- Represent measurements using `<meter>`.
- Understand the `<template>` element.
- Understand the `<slot>` element.
- Learn the fundamentals of Web Components.
- Create native modal dialogs using `<dialog>`.
- Build expandable sections using `<details>` and `<summary>`.
- Understand important HTML5 and browser APIs.

---

## 📚 Table of Contents

### 01. Custom Data & Editable Content
| No. | Topic | Note |
| :--- | :--- | :--- |
| 01 | Data Attributes | [📄 Read Note](./01-Data-Attributes.md) |
| 02 | Contenteditable | [📄 Read Note](./02-Contenteditable.md) |

### 02. Drag and Drop
| No. | Topic | Note |
| :--- | :--- | :--- |
| 03 | Draggable Attribute | [📄 Read Note](./03-Draggable-Attribute.md) |
| 04 | Drag and Drop | [📄 Read Note](./04-Drag-and-Drop.md) |

### 03. Graphics & Visual Elements
| No. | Topic | Note |
| :--- | :--- | :--- |
| 05 | Canvas Element | [📄 Read Note](./05-Canvas-Element.md) |
| 06 | SVG Basics | [📄 Read Note](./06-SVG-Basics.md) |

### 04. Status & Measurement Elements
| No. | Topic | Note |
| :--- | :--- | :--- |
| 07 | Progress Element | [📄 Read Note](./07-Progress-Element.md) |
| 08 | Meter Element | [📄 Read Note](./08-Meter-Element.md) |

### 05. Reusable Content & Web Components
| No. | Topic | Note |
| :--- | :--- | :--- |
| 09 | Template Element | [📄 Read Note](./09-Template-Element.md) |
| 10 | Slot Element | [📄 Read Note](./10-Slot-Element.md) |
| 11 | Web Components Introduction | [📄 Read Note](./11-Web-Components-Introduction.md) |

### 06. Interactive HTML Elements
| No. | Topic | Note |
| :--- | :--- | :--- |
| 12 | Dialog Element | [📄 Read Note](./12-Dialog-Element.md) |
| 13 | Details and Summary | [📄 Read Note](./13-Details-and-Summary.md) |

### 07. Browser APIs
| No. | Topic | Note |
| :--- | :--- | :--- |
| 14 | HTML APIs Overview | [📄 Read Note](./14-HTML-APIs-Overview.md) |

---

## 🧩 Important HTML Elements & Features

| Element / Feature | Main Purpose |
| :--- | :--- |
| `data-*` | Store custom data in HTML elements |
| `contenteditable` | Make element content editable |
| `draggable` | Make an element draggable |
| **Drag and Drop API** | Handle drag-and-drop interactions |
| `<canvas>` | Draw graphics using JavaScript |
| **SVG** | Create scalable vector graphics |
| `<progress>` | Display task completion progress |
| `<meter>` | Display a measurement within a known range |
| `<template>` | Store reusable HTML content |
| `<slot>` | Define content insertion points in Web Components |
| **Web Components** | Create reusable custom HTML elements |
| `<dialog>` | Create native dialog boxes |
| `<details>` | Create expandable content |
| `<summary>` | Provide a visible heading for `<details>` |

---

## ⚙️ HTML vs CSS vs JavaScript

Understanding the role of each technology is important in this phase.

| Technology | Responsibility | Example |
| :--- | :--- | :--- |
| **HTML** | Structure | `<canvas>`, `<dialog>`, `<progress>` |
| **CSS** | Styling | Canvas container, dialog design, SVG styling |
| **JavaScript** | Behavior | Drawing, dragging, opening dialogs, APIs |

### 💡 Important Notes
- HTML creates the structure.
- CSS controls the visual appearance.
- JavaScript handles dynamic behavior and interactions.
- Some HTML features work without JavaScript.
- Canvas drawing requires JavaScript.
- Drag and Drop interactions usually require JavaScript event handling.
- Web Components combine custom elements, Shadow DOM, and templates.

---

## 💻 Quick Code Examples

### 01. Data Attributes
```html
<button data-user-id="101" data-role="admin">
  View User
</button>
```

### 02. Contenteditable
```html
<p contenteditable="true">
  You can edit this text.
</p>
```

### 03. Draggable Element
```html
<div draggable="true">
  Drag Me
</div>
```

### 04. Canvas
```html
<canvas id="myCanvas" width="300" height="150"></canvas>

<script>
  const canvas = document.getElementById("myCanvas");
  const ctx = canvas.getContext("2d");

  ctx.fillStyle = "blue";
  ctx.fillRect(20, 20, 150, 80);
</script>
```

### 05. SVG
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

### 06. Progress
```html
<progress value="70" max="100"></progress>
```

### 07. Meter
```html
<meter value="75" min="0" max="100"></meter>
```

### 08. Template
```html
<template id="userTemplate">
  <article>
    <h2>User Name</h2>
    <p>User information goes here.</p>
  </article>
</template>
```

### 09. Dialog
```html
<button onclick="myDialog.showModal()">
  Open Dialog
</button>

<dialog id="myDialog">
  <h2>Hello!</h2>
  <p>This is a dialog box.</p>
  <button onclick="myDialog.close()">Close</button>
</dialog>
```

### 10. Details and Summary
```html
<details>
  <summary>What is HTML?</summary>
  <p>HTML stands for HyperText Markup Language.</p>
</details>
```

---

## 📁 Recommended Project Structure

```text
10-Advanced-HTML/
│
├── README.md
│
├── 01-Data-Attributes.md
├── 02-Contenteditable.md
├── 03-Draggable-Attribute.md
├── 04-Drag-and-Drop.md
├── 05-Canvas-Element.md
├── 06-SVG-Basics.md
├── 07-Progress-Element.md
├── 08-Meter-Element.md
├── 09-Template-Element.md
├── 10-Slot-Element.md
├── 11-Web-Components-Introduction.md
├── 12-Dialog-Element.md
├── 13-Details-and-Summary.md
└── 14-HTML-APIs-Overview.md
```

---

## 🚀 Practice Projects

### 🟢 Project 01 — Editable Profile Card
- **Level:** Beginner
- **Concepts:** Data Attributes, Contenteditable, JavaScript DOM
- **Requirements:**
  - Create a profile card.
  - Store user information using `data-*` attributes.
  - Make the username and description editable.
  - Add an edit button.
  - Display the user information.

### 🟡 Project 02 — Drag and Drop Task Board
- **Level:** Intermediate
- **Concepts:** Draggable Attribute, Drag and Drop API, JavaScript
- **Requirements:**
  - Create three columns: To Do, In Progress, Completed.
  - Create draggable task cards.
  - Allow users to move cards between columns.
  - Use Drag and Drop events.
  - Update the task board dynamically.

### 🔵 Project 03 — Canvas Drawing Application
- **Level:** Intermediate
- **Concepts:** Canvas, Canvas API, JavaScript Events
- **Requirements:**
  - Create a drawing canvas.
  - Draw using mouse movement.
  - Change drawing colors.
  - Add an eraser.
  - Add a clear canvas button.

### 🟣 Project 04 — Interactive Dashboard
- **Level:** Intermediate
- **Concepts:** Progress, Meter, SVG, Dialog, Details
- **Requirements:**
  - Display task completion using `<progress>`.
  - Display storage usage using `<meter>`.
  - Add expandable sections using `<details>`.
  - Create a dialog using `<dialog>`.
  - Use SVG for icons or simple graphics.

### 🔴 Project 05 — Web Components Profile Cards
- **Level:** Advanced
- **Concepts:** Template, Slot, Custom Elements, Shadow DOM
- **Requirements:**
  - Create a custom HTML element.
  - Use a template for reusable content.
  - Use slots for dynamic content.
  - Use Shadow DOM.
  - Display multiple reusable profile cards.

---

## 🧠 Interview Preparation

1. What are HTML data attributes?
2. What is the purpose of `dataset` in JavaScript?
3. What is the `contenteditable` attribute?
4. What is the difference between `contenteditable` and an `input` element?
5. What does the `draggable` attribute do?
6. What is the HTML Drag and Drop API?
7. What are the main Drag and Drop events?
8. What is the purpose of the `<canvas>` element?
9. What is the difference between Canvas and SVG?
10. What is SVG?
11. What is the difference between `<progress>` and `<meter>`?
12. What is the purpose of the `<template>` element?
13. What is the purpose of the `<slot>` element?
14. What are Web Components?
15. What is Shadow DOM?
16. What are Custom Elements?
17. What is the purpose of the `<dialog>` element?
18. What is the difference between `<details>` and `<dialog>`?
19. What are browser APIs?
20. Why is JavaScript important for advanced HTML features?

---

## ⚠️ Common Mistakes to Avoid

- Using incorrect `data-*` attribute names.
- Forgetting that `dataset` values are strings.
- Assuming `contenteditable` automatically saves changes.
- Forgetting to implement JavaScript for Drag and Drop interactions.
- Using Canvas without setting its dimensions.
- Confusing Canvas with SVG.
- Using `<meter>` for task completion progress.
- Using `<progress>` to represent a measurement within a range.
- Forgetting to clone template content before inserting it.
- Using `<slot>` outside the Web Components context without understanding its behavior.
- Forgetting to define a custom element before using its functionality.
- Using `<dialog>` without understanding `show()` and `showModal()`.
- Assuming every browser API works identically in every browser.

---

## ♿ Accessibility & Best Practices

- Use meaningful labels and accessible names.
- Provide keyboard alternatives for drag-and-drop interactions.
- Add fallback text inside `<canvas>`.
- Use SVG `<title>` and accessible descriptions where appropriate.
- Provide labels or text alongside progress and meter indicators.
- Use semantic HTML elements whenever possible.
- Ensure dialogs can be closed using appropriate controls.
- Make interactive elements keyboard accessible.
- Test advanced features across different browsers.

---

## ✅ Phase 10 — Completion Checklist

### Custom Data & Editable Content
- [ ] Understand `data-*` attributes.
- [ ] Understand the JavaScript `dataset` property.
- [ ] Learn `contenteditable`.
- [ ] Build an editable profile card.

### Drag and Drop
- [ ] Understand the `draggable` attribute.
- [ ] Learn Drag and Drop events.
- [ ] Understand `dataTransfer`.
- [ ] Build a Drag and Drop Task Board.

### Graphics
- [ ] Understand the Canvas element.
- [ ] Learn basic Canvas drawing.
- [ ] Understand SVG.
- [ ] Compare Canvas and SVG.

### Status Elements
- [ ] Understand `<progress>`.
- [ ] Understand `<meter>`.
- [ ] Learn their differences.

### Reusable Content & Web Components
- [ ] Understand `<template>`.
- [ ] Understand `<slot>`.
- [ ] Learn Custom Elements.
- [ ] Understand Shadow DOM.
- [ ] Learn Web Components fundamentals.

### Interactive Elements & APIs
- [ ] Understand `<dialog>`.
- [ ] Learn `<details>` and `<summary>`.
- [ ] Explore browser APIs.
- [ ] Build the Interactive Dashboard.

### Final Practice
- [ ] Complete the Editable Profile Card.
- [ ] Complete the Drag and Drop Task Board.
- [ ] Complete the Canvas Drawing Application.
- [ ] Complete the Interactive Dashboard.
- [ ] Complete the Web Components Profile Cards.
- [ ] Push all practice code to GitHub.

---

## 🏆 Final Learning Outcome

After completing **Phase 10**, you should be able to:

- Work with custom HTML data attributes.
- Create editable content.
- Understand drag-and-drop interactions.
- Draw graphics using Canvas.
- Create scalable graphics using SVG.
- Display progress and measurement information.
- Understand reusable HTML templates.
- Understand slots and Web Components.
- Create native dialog interfaces.
- Explore browser APIs and their capabilities.
- Combine HTML, CSS, and JavaScript to build advanced web interfaces.

> **Keep Learning. Keep Practicing. Keep Building.**

---

<p align="center">
  <b>HTML5 Mastery — Phase 10 Completed 🎉</b>
  <br>
  <i>Building Strong Foundations for Advanced Web Development.</i>
</p>
