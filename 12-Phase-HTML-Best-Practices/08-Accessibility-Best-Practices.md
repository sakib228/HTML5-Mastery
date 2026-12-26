# ♿ HTML Accessibility Best Practices

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Learn how to build accessible HTML interfaces using semantic elements, alternative text, labeled forms, keyboard support, and appropriate ARIA attributes.

## 📚 Table of Contents

- [1. What Is Accessibility?](#1-what-is-accessibility)
- [2. Why Accessibility Matters](#2-why-accessibility-matters)
- [3. POUR Principles](#3-pour-principles)
- [4. Semantic HTML](#4-semantic-html)
- [5. Accessible Images](#5-accessible-images)
- [6. Accessible Links](#6-accessible-links)
- [7. Accessible Forms](#7-accessible-forms)
- [8. Keyboard Accessibility](#8-keyboard-accessibility)
- [9. ARIA Basics](#9-aria-basics)
- [10. Code Examples](#10-code-examples)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Interview Questions](#12-interview-questions)
- [13. Practice Problems](#13-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. What Is Accessibility?

### English Explanation
**Web accessibility** means designing and developing websites so that people with different abilities can perceive, understand, navigate, and interact with them.

### সহজ বাংলা Explanation
সব ধরনের user যেন website দেখতে, বুঝতে, navigate করতে এবং ব্যবহার করতে পারে—এমনভাবে website তৈরি করাকে **Web Accessibility** বলে।

এখানে keyboard user, screen reader user, low-vision user এবং বিভিন্ন ধরনের disability থাকা user-দের প্রয়োজন বিবেচনা করা হয়।

---

## 2. Why Accessibility Matters

- Makes websites usable by more people.
- Supports users who rely on assistive technology.
- Improves navigation and interaction.
- Encourages better semantic structure.
- Improves overall user experience.
- Helps meet accessibility standards and requirements.

---

## 3. POUR Principles

WCAG-এর চারটি মূল accessibility principle হলো **POUR**.

| Principle | Meaning | Example |
| :--- | :--- | :--- |
| **Perceivable** | Information must be perceivable | Provide text alternatives for meaningful images |
| **Operable** | Interface must be operable | Support keyboard navigation |
| **Understandable** | Content and behavior should be understandable | Use clear instructions |
| **Robust** | Content should work with different user agents and assistive technologies | Use valid semantic HTML |

---

## 4. Semantic HTML

Prefer native HTML elements because browsers and assistive technologies already understand their built-in semantics.

### Example

```html
<button type="button">Save</button>
```

**This is better than:**

```html
<div onclick="saveData()">Save</div>
```

> A native button already provides keyboard interaction and button semantics. A clickable `<div>` does not automatically provide these behaviors.

---

## 5. Accessible Images

### Informative Image

```html
<img
  src="team-photo.jpg"
  alt="Five students working together on a web development project"
>
```

### Decorative Image

```html
<img src="decoration.svg" alt="">
```

> Use empty `alt` text (`alt=""`) when the image is purely decorative and does not add information.

### Functional Image

If an image is the only content of a link or button, its alternative text should describe the action or destination.

---

## 6. Accessible Links

Use meaningful link text.

❌ **Poor**

```html
<a href="/guide.html">Click here</a>
```

✅ **Better**

```html
<a href="/guide.html">Read the HTML accessibility guide</a>
```

> A user should be able to understand the purpose of a link from its accessible name and context.

---

## 7. Accessible Forms

Every form control should have an accessible name. A visible `<label>` is usually the best choice.

```html
<form>
  <label for="email">Email Address</label>

  <input
    type="email"
    id="email"
    name="email"
    autocomplete="email"
    required
  >

  <button type="submit">Subscribe</button>
</form>
```

### Related Form Controls

Use `<fieldset>` and `<legend>` to group related controls.

```html
<fieldset>
  <legend>Select your preferred learning format</legend>

  <label>
    <input type="radio" name="format" value="video">
    Video
  </label>

  <label>
    <input type="radio" name="format" value="text">
    Text
  </label>
</fieldset>
```

---

## 8. Keyboard Accessibility

Users should be able to navigate and operate interactive content using a keyboard.

### Common Keyboard Controls

| Key | Common Purpose |
| :--- | :--- |
| `Tab` | Move to the next focusable element |
| `Shift + Tab` | Move to the previous focusable element |
| `Enter` | Activate links and many controls |
| `Space` | Activate buttons and toggle controls |
| `Arrow keys` | Navigate within some composite widgets |
| `Escape` | Close many dialogs and popups |

### Best Practices
- Keep interactive elements keyboard accessible.
- Provide visible focus indicators.
- Avoid keyboard traps.
- Use native buttons and links.
- Do not remove focus outlines without providing a clear replacement.

---

## 9. ARIA Basics

**ARIA** stands for **Accessible Rich Internet Applications**.

ARIA adds accessibility information to elements when native HTML semantics are not enough.

### Common Attributes

| Attribute | Purpose |
| :--- | :--- |
| `aria-label` | Provides an accessible name |
| `aria-labelledby` | References another element as the accessible name |
| `aria-describedby` | References descriptive information |
| `aria-expanded` | Indicates expanded or collapsed state |
| `aria-hidden` | Hides content from the accessibility tree |
| `aria-live` | Announces certain dynamic content changes |

### Example

```html
<button
  type="button"
  aria-expanded="false"
  aria-controls="menu"
>
  Menu
</button>

<nav id="menu" aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about.html">About</a>
</nav>
```

### Important ARIA Rules
- Prefer native HTML semantics whenever possible.
- ARIA does not automatically add keyboard behavior.
- Do not add unnecessary ARIA roles to native elements.
- Do not use `aria-hidden="true"` on focusable content or an ancestor containing focusable elements.
- Keep ARIA states synchronized with the actual interface state.

---

## 10. Code Examples

### Example — Accessible Contact Form

```html
<form>
  <h2>Contact Us</h2>

  <div>
    <label for="name">Full Name</label>

    <input
      type="text"
      id="name"
      name="name"
      autocomplete="name"
      required
    >
  </div>

  <div>
    <label for="email">Email Address</label>

    <input
      type="email"
      id="email"
      name="email"
      autocomplete="email"
      required
    >
  </div>

  <div>
    <label for="message">Your Message</label>

    <textarea
      id="message"
      name="message"
      rows="5"
      required
    ></textarea>
  </div>

  <button type="submit">Send Message</button>
</form>
```

### Expected Output

A contact form containing:
- Full Name field.
- Email Address field.
- Message textarea.
- Submit button.
- Programmatically associated labels.

---

## 11. Common Mistakes

- Using clickable `<div>` elements instead of buttons.
- Missing labels on form controls.
- Writing vague link text.
- Forgetting `alt` text for informative images.
- Giving decorative images unnecessary descriptions.
- Removing keyboard focus indicators.
- Creating keyboard traps.
- Using ARIA when native HTML already provides the required semantics.
- Hiding focusable elements with `aria-hidden="true"`.
- Assuming accessibility is only about screen readers.

---

## 12. Interview Questions

1. What is web accessibility?
2. What does POUR stand for?
3. Why is semantic HTML important for accessibility?
4. What is alternative text?
5. When should we use `alt=""`?
6. How do we create an accessible form?
7. What is keyboard accessibility?
8. What is a visible focus indicator?
9. What is ARIA?
10. What is the difference between `aria-label` and `aria-labelledby`?
11. What does `aria-expanded` mean?
12. Why should native HTML be preferred over unnecessary ARIA?
13. What is a keyboard trap?

---

## 13. Practice Problems

1. Create an accessible navigation menu.
2. Add proper labels to a registration form.
3. Write useful `alt` text for five informative images.
4. Mark decorative images with empty `alt` text (`alt=""`).
5. Navigate your webpage using only the keyboard.
6. Check whether every interactive element has a visible focus indicator.
7. Add suitable ARIA labels to a navigation region when needed.

---

## 🔁 Quick Revision

- Accessibility means making websites usable by everyone.
- Remember POUR.
- Prefer semantic HTML.
- Provide meaningful image alternatives.
- Label form controls.
- Support keyboard navigation.
- Use ARIA only when necessary.
