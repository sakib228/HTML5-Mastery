# 07. Keyboard Navigation in HTML

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how users navigate and interact with websites using only a keyboard.

## 📚 Table of Contents

- [1. What is Keyboard Navigation?](#1-what-is-keyboard-navigation)
- [2. Why is Keyboard Accessibility Important?](#2-why-is-keyboard-accessibility-important)
- [3. Common Keyboard Keys](#3-common-keyboard-keys)
- [4. Focus and Focus Order](#4-focus-and-focus-order)
- [5. The tabindex Attribute](#5-the-tabindex-attribute)
- [6. Visible Focus Indicator](#6-visible-focus-indicator)
- [7. Native HTML Controls](#7-native-html-controls)
- [8. Avoid Keyboard Traps](#8-avoid-keyboard-traps)
- [9. Accessible Navigation Example](#9-accessible-navigation-example)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Best Practices](#11-best-practices)
- [12. Interview Questions](#12-interview-questions)
- [13. Practice Tasks](#13-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What is Keyboard Navigation?

**Keyboard navigation** allows users to access and interact with website elements without using a mouse.

Users may navigate with:
- `Tab`
- `Shift + Tab`
- `Enter`
- `Space`
- Arrow keys
- `Escape`

> Keyboard accessibility is important for users who cannot use a mouse or prefer keyboard-based interaction.

---

## 2. Why is Keyboard Accessibility Important?

It helps:
- Users with motor disabilities.
- Users who rely on assistive technologies.
- People who prefer keyboard shortcuts.
- Users who cannot operate a mouse.
- Users who need predictable navigation.

> A website should provide access to its important functionality through a keyboard.

---

## 3. Common Keyboard Keys

| Key | Common Purpose |
| :--- | :--- |
| `Tab` | Move to the next focusable element |
| `Shift + Tab` | Move to the previous focusable element |
| `Enter` | Activate links and buttons |
| `Space` | Activate buttons and toggle controls |
| Arrow Keys | Navigate within certain controls |
| `Escape` | Close dialogs or dismiss certain interfaces |

> Exact keyboard behavior depends on the HTML element and the interface.

---

## 4. Focus and Focus Order

**Focus** indicates which interactive element is currently selected for keyboard interaction.

### Example

```html
<a href="index.html">Home</a>
<a href="about.html">About</a>
<button type="button">Open Menu</button>
```

> Users can generally move through these controls using `Tab`.

### Focus Order

Focus order should follow a logical sequence. For example:

1. Logo or home link.
2. Main navigation links.
3. Main page controls.
4. Form fields.
5. Footer links.

> The order should make sense when users navigate through the page.

---

## 5. The tabindex Attribute

The `tabindex` attribute controls whether an element can receive keyboard focus and how it participates in sequential keyboard navigation.

### `tabindex="0"`

Makes an otherwise non-focusable element keyboard-focusable and places it in the normal tab order.

```html
<div tabindex="0">
  This element can receive keyboard focus.
</div>
```

> Use this carefully. Prefer native interactive elements when possible.

### `tabindex="-1"`

Allows an element to receive programmatic focus but removes it from normal sequential `Tab` navigation.

```html
<h2 id="section-title" tabindex="-1">
  Section Title
</h2>
```

> JavaScript can move focus to this heading when appropriate.

### Positive `tabindex`

```html
<button tabindex="2">Second</button>
<button tabindex="1">First</button>
```

> Positive `tabindex` values create a custom focus order and can make navigation confusing. Avoid positive `tabindex` values in normal website development.

---

## 6. Visible Focus Indicator

Users should be able to see which element currently has keyboard focus. CSS provides the `:focus-visible` pseudo-class.

```html
<a href="about.html">About</a>

<button type="button">Submit</button>
```

```css
:focus-visible {
  outline: 3px solid blue;
  outline-offset: 3px;
}
```

> Do not remove focus indicators without providing a clear alternative.

---

## 7. Native HTML Controls

Native HTML elements provide built-in keyboard behavior.

### Examples

```html
<a href="home.html">Home</a>

<button type="button">Open Menu</button>

<input type="text" aria-label="Search">

<select aria-label="Choose a country">
  <option>Bangladesh</option>
  <option>India</option>
</select>
```

> Prefer native elements instead of creating custom controls with generic `<div>` elements. A custom control may require additional keyboard behavior, focus management, and accessibility semantics.

---

## 8. Avoid Keyboard Traps

A **keyboard trap** occurs when a keyboard user cannot move focus away from a component using the expected keyboard interactions.

Avoid creating interfaces that prevent users from continuing navigation.

Dialogs and modal windows need careful focus management:
- Move focus into the dialog when it opens.
- Keep focus within a modal dialog while it is active.
- Provide a clear way to close it.
- Return focus to the triggering control when it closes.

> A correctly implemented modal may intentionally contain focus while open; this should not prevent users from leaving the component through its supported interaction.

---

## 9. Accessible Navigation Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Keyboard Navigation Example</title>

  <style>
    :focus-visible {
      outline: 3px solid blue;
      outline-offset: 3px;
    }
  </style>
</head>
<body>

  <header>
    <h1>My Website</h1>

    <nav aria-label="Main navigation">
      <a href="#home">Home</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <main>
    <section id="home">
      <h2>Home Section</h2>
      <p>Welcome to my website.</p>
    </section>

    <section id="about">
      <h2>About Section</h2>
      <p>Learn more about this website.</p>
    </section>

    <section id="contact">
      <h2>Contact Section</h2>

      <form>
        <label for="name">Your Name</label>
        <input type="text" id="name" name="name">

        <button type="submit">Submit</button>
      </form>
    </section>
  </main>

</body>
</html>
```

---

## 10. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Removing focus outlines | Keep a visible focus indicator |
| Using positive `tabindex` everywhere | Prefer natural document order |
| Making clickable `<div>`s | Use native buttons or links |
| Creating keyboard traps | Allow expected keyboard navigation |
| Incorrect focus order | Follow logical content order |
| Testing only with a mouse | Test with a keyboard |

---

## 11. Best Practices

1. Make interactive functionality keyboard accessible.
2. Preserve visible focus indicators.
3. Use native HTML controls.
4. Keep focus order logical.
5. Avoid positive `tabindex` values.
6. Do not create keyboard traps.
7. Manage focus correctly in dialogs.
8. Test the entire page without a mouse.
9. Make sure keyboard users can access all important actions.

---

## 12. Interview Questions

**Q1. What is keyboard navigation?**  
It is the ability to navigate and interact with a website using a keyboard.

**Q2. What does the `Tab` key do?**  
It generally moves focus to the next focusable element.

**Q3. What is focus?**  
Focus identifies the element that is currently ready to receive keyboard interaction.

**Q4. What is `tabindex`?**  
It is an HTML global attribute that controls an element's keyboard focus behavior.

**Q5. What does `tabindex="-1"` mean?**  
It removes an element from sequential `Tab` navigation while allowing it to receive programmatic focus.

**Q6. What is a keyboard trap?**  
It is a situation where keyboard users cannot move focus away from a component using the expected interaction.

---

## 13. Practice Tasks

1. Create a webpage with navigation links.
2. Navigate through the page using only `Tab`.
3. Test reverse navigation using `Shift + Tab`.
4. Add a visible focus indicator using CSS.
5. Create a form and test every control using a keyboard.
6. Identify elements that cannot be accessed using a keyboard.
7. Review the use of `tabindex` in your page.

---

## ✅ Final Checklist

- [ ] Understand keyboard navigation.
- [ ] Know common keyboard keys.
- [ ] Understand focus and focus order.
- [ ] Understand `tabindex`.
- [ ] Create visible focus indicators.
- [ ] Avoid keyboard traps.
- [ ] Use native HTML controls.
- [ ] Test a complete website using only a keyboard.

**Next Topic:** ARIA Introduction
