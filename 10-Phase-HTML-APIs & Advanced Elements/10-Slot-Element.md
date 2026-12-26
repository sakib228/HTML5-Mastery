# 🎰 HTML Slot Element (`<slot>`)

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `10-Slot-Element.md`

---

## Table of Contents

1. [What is the Slot Element?](#1-what-is-the-slot-element)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Syntax](#3-syntax)
4. [Named Slots](#4-named-slots)
5. [Complete Example](#5-complete-example)
6. [Important Concepts](#6-important-concepts)
7. [Important Notes](#7-important-notes)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Slot Element?

- **English:** The `<slot>` element is a placeholder inside a Web Component with Shadow DOM where you can inject external markup ("light DOM").
- **বাংলা:** Shadow DOM যুক্ত Web Component-এর ভেতরে বাইরে থেকে (light DOM থেকে) custom content বা markup বসানোর স্থান নির্ধারণ করতে `<slot>` element ব্যবহার করা হয়।

---

## 2. Why Do We Use It?

- Make custom Web Components flexible and reusable.
- Insert custom headings, text, or elements into predefined layout positions.
- Provide fallback default content when no external content is supplied.
- Separate component structure from caller-provided content.

---

## 3. Syntax

### Default Slot
```html
<slot>Default fallback content</slot>
```

### Named Slot
```html
<slot name="title">Default Title</slot>
```

---

## 4. Named Slots

```html
<slot name="title"></slot>
<slot name="content"></slot>
```

Named slots allow specific content to be placed into specific positions.

---

## 5. Complete Example

```html
<user-card>
  <h2 slot="title">Sakib Hossain</h2>
  <p slot="description">Frontend Developer</p>
</user-card>

<script>
  class UserCard extends HTMLElement {
    constructor() {
      super();

      const shadow = this.attachShadow({ mode: "open" });

      shadow.innerHTML = `
        <article>
          <h2>
            <slot name="title">Default Name</slot>
          </h2>

          <p>
            <slot name="description">Default Description</slot>
          </p>
        </article>
      `;
    }
  }

  customElements.define("user-card", UserCard);
</script>
```

### Expected Output
A profile card displays:
```text
Sakib Hossain
Frontend Developer
```

---

## 6. Important Concepts

| Concept | Meaning |
| :--- | :--- |
| **Default Slot** | Slot without a name |
| **Named Slot** | Slot with a specific `name` |
| **`slot` attribute** | Assigns light DOM content to a named slot |
| **Shadow DOM** | Encapsulated component DOM |
| **`<slot>` element** | Defines a content insertion point |

---

## 7. Important Notes

- `<slot>` is primarily used with Shadow DOM.
- Named slots must match the corresponding `slot` attribute.
- A component can have multiple named slots.
- Slot content is provided from outside the component.

---

## 8. Real-Life Use Cases

- Reusable profile cards.
- Custom navigation components.
- Reusable page layouts.
- Custom dialog components.

---

## 9. Common Mistakes

- Using mismatched slot names.
- Forgetting to attach Shadow DOM.
- Confusing `<slot>` with the `<template>` element.
- Assuming `<slot>` alone creates a complete Web Component.

---

## 10. Interview Questions

1. What is the `<slot>` element?
2. What is a default slot?
3. What is a named slot?
4. What is Shadow DOM?
5. What is the difference between `slot` and `name`?
6. Why are slots useful in Web Components?

---

## 11. Practice Problems

1. Create a component with a default slot.
2. Create a component with a named `title` slot.
3. Add a `description` slot.
4. Build a reusable profile card.
5. Create a reusable product card with slots.
