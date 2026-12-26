# 🧩 Web Components Introduction

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `11-Web-Components-Introduction.md`

---

## Table of Contents

1. [What are Web Components?](#1-what-are-web-components)
2. [Why Do We Use Web Components?](#2-why-do-we-use-web-components)
3. [Core Technologies of Web Components](#3-core-technologies-of-web-components)
4. [Custom Elements Example](#4-custom-elements-example)
5. [Important Rules](#5-important-rules)
6. [Shadow DOM Example](#6-shadow-dom-example)
7. [Important Lifecycle Callbacks](#7-important-lifecycle-callbacks)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What are Web Components?

- **English:** **Web Components** are a set of standard browser APIs that allow you to create reusable, encapsulated custom HTML elements that work across web pages and frameworks.
- **বাংলা:** **Web Components** হলো browser-এর native web API-এর একটি সেট, যার মাধ্যমে নিজস্ব reusable এবং encapsulated custom HTML element তৈরি করা যায়।

---

## 2. Why Do We Use Web Components?

- Build reusable UI components without relying on a specific framework.
- Encapsulate markup and styles so they do not leak or conflict with the rest of the page.
- Maintain consistent design-system elements across projects.
- Compose clean, modular interfaces.

---

## 3. Core Technologies of Web Components

| Technology | Purpose |
| :--- | :--- |
| **Custom Elements** | Create custom HTML elements |
| **Shadow DOM** | Encapsulate component structure and styles |
| **HTML Templates** | Store reusable HTML structures |

Slots (`<slot>`) are also commonly used to insert external content into components.

---

## 4. Custom Elements Example

```html
<my-message></my-message>

<script>
  class MyMessage extends HTMLElement {
    connectedCallback() {
      this.textContent = "Hello from Web Components!";
    }
  }

  customElements.define("my-message", MyMessage);
</script>
```

### Expected Output
```text
Hello from Web Components!
```

---

## 5. Important Rules

- Custom element names must contain a hyphen (`-`).
- Define a custom element using `customElements.define()`.
- Custom elements extend `HTMLElement` in this example.
- A custom element name can only be registered once.

---

## 6. Shadow DOM Example

```html
<my-card></my-card>

<script>
  class MyCard extends HTMLElement {
    constructor() {
      super();

      const shadow = this.attachShadow({ mode: "open" });

      shadow.innerHTML = `
        <style>
          p {
            color: blue;
          }
        </style>

        <p>Inside Shadow DOM</p>
      `;
    }
  }

  customElements.define("my-card", MyCard);
</script>
```

### Explanation
- `attachShadow()` creates a Shadow DOM.
- `mode: "open"` allows JavaScript access through `shadowRoot`.
- The component's internal styles are scoped to its Shadow DOM.

---

## 7. Important Lifecycle Callbacks

| Callback | Purpose |
| :--- | :--- |
| `connectedCallback()` | Called when the element is connected to the document |
| `disconnectedCallback()` | Called when the element is disconnected |
| `adoptedCallback()` | Called when the element moves to a new document |
| `attributeChangedCallback()` | Called when an observed attribute changes |

---

## 8. Real-Life Use Cases

- Reusable UI components.
- Custom buttons and cards.
- Design systems.
- Component-based interfaces.
- Independent widgets.

---

## 9. Common Mistakes

- Creating custom element names without a hyphen.
- Defining the same element multiple times.
- Forgetting `super()` in a custom element constructor.
- Confusing Shadow DOM with the regular DOM.
- Assuming Web Components are the same as a JavaScript framework.

---

## 10. Interview Questions

1. What are Web Components?
2. What are Custom Elements?
3. What is Shadow DOM?
4. What is the purpose of `customElements.define()`?
5. What is `connectedCallback()`?
6. What are HTML templates?
7. What is the role of slots?

---

## 11. Practice Problems

1. Create a custom greeting element.
2. Create a custom profile card.
3. Add Shadow DOM to your component.
4. Create a component with a reusable template.
5. Build a profile card component using named slots.
