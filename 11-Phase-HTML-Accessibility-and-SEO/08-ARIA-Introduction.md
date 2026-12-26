# 08. ARIA Introduction

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn the basics of Accessible Rich Internet Applications (ARIA) and how ARIA improves accessibility for dynamic web interfaces.

## 📚 Table of Contents

- [1. What is ARIA?](#1-what-is-aria)
- [2. Why is ARIA Used?](#2-why-is-aria-used)
- [3. ARIA vs Semantic HTML](#3-aria-vs-semantic-html)
- [4. Three Main ARIA Categories](#4-three-main-aria-categories)
- [5. ARIA Roles](#5-aria-roles)
- [6. ARIA Properties](#6-aria-properties)
- [7. ARIA States](#7-aria-states)
- [8. Important ARIA Attributes](#8-important-aria-attributes)
- [9. Practical Examples](#9-practical-examples)
- [10. Common ARIA Mistakes](#10-common-aria-mistakes)
- [11. Best Practices](#11-best-practices)
- [12. Interview Questions](#12-interview-questions)
- [13. Practice Tasks](#13-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What is ARIA?

**ARIA** stands for **Accessible Rich Internet Applications**. It is a set of attributes that can provide accessibility information about HTML elements, especially when building dynamic interfaces and custom widgets.

ARIA helps assistive technologies understand:
- What an element is.
- What an element is called.
- What state an element is in.
- How an element relates to other content.

---

## 2. Why is ARIA Used?

Modern websites often contain interactive components such as:
- Dropdown menus.
- Tabs.
- Modals.
- Expandable sections.
- Dynamic notifications.
- Custom widgets.

> Sometimes native HTML does not provide all the accessibility information needed by a custom component. ARIA can help communicate additional semantics and states to assistive technologies.

---

## 3. ARIA vs Semantic HTML

Semantic HTML should be the first choice.

### Semantic HTML Example

```html
<button type="button">
  Open Menu
</button>
```

> The browser already understands that this is a button.

### ARIA Example

```html
<div role="button" tabindex="0">
  Open Menu
</div>
```

> This adds a button role and keyboard focusability, but it does not automatically provide native button keyboard behavior. A developer would still need to implement correct keyboard interaction.

> **Important Rule:** No ARIA is better than bad ARIA. Prefer native semantic HTML whenever it can provide the required behavior.

---

## 4. Three Main ARIA Categories

ARIA attributes are commonly grouped into three categories.

| Category | Purpose |
| :--- | :--- |
| **Roles** | Identify the type or purpose of an element |
| **Properties** | Provide additional information or relationships |
| **States** | Describe an element's current condition |

---

## 5. ARIA Roles

A **role** communicates what type of interface element an element represents.

### Example

```html
<div role="alert">
  Your form has been submitted.
</div>
```

> The `alert` role identifies important content that should be announced by assistive technologies.

### Common ARIA Roles

| Role | Purpose |
| :--- | :--- |
| `button` | Identifies a button-like control |
| `navigation` | Identifies a navigation region |
| `main` | Identifies the main content region |
| `alert` | Identifies an important message |
| `dialog` | Identifies a dialog interface |
| `tab` | Identifies a tab control |
| `tabpanel` | Identifies tab content |

> **Note:** Do not add roles unnecessarily when native HTML already provides the correct role.

---

## 6. ARIA Properties

**Properties** provide additional information about an element or describe its relationship with other elements.

Examples include:
- `aria-label`
- `aria-labelledby`
- `aria-describedby`
- `aria-controls`

### Example: `aria-label`

```html
<button type="button" aria-label="Close dialog">
  X
</button>
```

> The button receives the accessible name `"Close dialog"`.

### Example: `aria-labelledby`

```html
<h2 id="dialog-title">Account Settings</h2>

<div
  role="dialog"
  aria-labelledby="dialog-title">
  Dialog content
</div>
```

> The dialog uses the heading as its accessible name.

### Example: `aria-describedby`

```html
<label for="password">Password</label>

<input
  type="password"
  id="password"
  aria-describedby="password-help">

<p id="password-help">
  Use at least 8 characters.
</p>
```

> The input is associated with its additional instructions.

---

## 7. ARIA States

**States** communicate the current condition of an element.

Examples include:
- `aria-expanded`
- `aria-checked`
- `aria-selected`
- `aria-disabled`
- `aria-hidden`
- `aria-invalid`

### Example: `aria-expanded`

```html
<button
  type="button"
  aria-expanded="false"
  aria-controls="menu">
  Open Menu
</button>

<div id="menu" hidden>
  <a href="/home">Home</a>
  <a href="/about">About</a>
</div>
```

> When the menu opens, JavaScript should update the button's `aria-expanded` value to `"true"` and reveal the menu. ARIA state values should reflect the actual interface state.

---

## 8. Important ARIA Attributes

| Attribute | Purpose |
| :--- | :--- |
| `aria-label` | Provides an accessible name |
| `aria-labelledby` | Uses another element as the accessible name |
| `aria-describedby` | Connects additional descriptive information |
| `aria-hidden` | Hides content from the accessibility tree |
| `aria-expanded` | Communicates expanded or collapsed state |
| `aria-controls` | Identifies an element controlled by another element |
| `aria-live` | Identifies a region where updates may be announced |
| `aria-invalid` | Communicates invalid input |
| `aria-current` | Identifies the current item in a related set |

---

## 9. Practical Examples

### 9.1 Accessible Button

```html
<button type="button" aria-label="Close notification">
  X
</button>
```

### 9.2 Expandable Section

```html
<button
  type="button"
  aria-expanded="false"
  aria-controls="details">
  Show Details
</button>

<div id="details" hidden>
  <p>Additional information is available here.</p>
</div>
```

> For a working component, JavaScript must update both the visibility and `aria-expanded` state.

### 9.3 Live Region

```html
<div aria-live="polite" id="status-message">
</div>
```

> When JavaScript inserts a status message into this region, assistive technologies may announce the update.

### 9.4 Current Navigation Item

```html
<nav aria-label="Main navigation">
  <a href="/home" aria-current="page">Home</a>
  <a href="/about">About</a>
  <a href="/contact">Contact</a>
</nav>
```

> `aria-current="page"` identifies the current page in the navigation.

---

## 10. Common ARIA Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Using ARIA instead of native HTML unnecessarily | Prefer semantic HTML |
| Adding a button role to a `div` without keyboard behavior | Use a native button |
| Incorrect `aria-expanded` value | Keep the state synchronized |
| Using `aria-label` everywhere | Use visible labels when appropriate |
| Hiding focusable content with `aria-hidden="true"` | Keep interactive content available |
| Adding unnecessary roles | Use only required ARIA |
| Using invalid ARIA attribute values | Follow valid ARIA specifications |

> **Important:** Do not apply `aria-hidden="true"` to an element that contains keyboard-focusable content unless that content is also made unavailable to keyboard users. Otherwise, keyboard and screen-reader experiences can conflict.

---

## 11. Best Practices

1. Prefer semantic HTML over unnecessary ARIA.
2. Use ARIA when additional accessibility information is needed.
3. Keep ARIA states synchronized with the actual interface.
4. Provide meaningful accessible names.
5. Use `aria-describedby` for additional instructions.
6. Do not hide focusable content from assistive technologies.
7. Test interactive components using a keyboard.
8. Test with screen readers when possible.
9. Follow the WAI-ARIA Authoring Practices for complex widgets.

---

## 12. Interview Questions

**Q1. What is ARIA?**  
ARIA stands for Accessible Rich Internet Applications. It provides attributes that help assistive technologies understand web interface elements.

**Q2. Why do we use ARIA?**  
We use ARIA to provide additional accessibility information, especially for custom and dynamic components.

**Q3. What are the three main categories of ARIA?**  
Roles, properties, and states.

**Q4. What is `aria-label`?**  
It provides an accessible name for an element.

**Q5. What is `aria-labelledby`?**  
It identifies another element whose text provides the accessible name.

**Q6. What is `aria-describedby`?**  
It connects an element to additional descriptive content.

**Q7. What is `aria-expanded`?**  
It communicates whether an expandable element or controlled region is expanded or collapsed.

**Q8. Should ARIA replace semantic HTML?**  
No. Native semantic HTML should be preferred whenever it provides the required semantics and behavior.

---

## 13. Practice Tasks

1. Create a button with an accessible name using `aria-label`.
2. Connect a dialog to its heading using `aria-labelledby`.
3. Connect a form field to its instructions using `aria-describedby`.
4. Create an expandable section using `aria-expanded`.
5. Create a live region for status messages.
6. Identify unnecessary ARIA attributes in an existing webpage.
7. Test your components with a keyboard and screen reader.

---

## ✅ Final Checklist

- [ ] Understand ARIA.
- [ ] Know why ARIA is used.
- [ ] Understand ARIA roles.
- [ ] Understand ARIA properties.
- [ ] Understand ARIA states.
- [ ] Know important ARIA attributes.
- [ ] Understand semantic HTML vs ARIA.
- [ ] Avoid common ARIA mistakes.
- [ ] Complete all practice tasks.

**Next Topic:** Landmark Elements
