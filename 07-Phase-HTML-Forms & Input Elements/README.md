<h1 align="center">Phase 07 — Forms & Input Elements</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-07-blue?style=for-the-badge" alt="Phase 07">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
  <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner to Advanced</b><br>
<b> Category : HTML Fundamentals</b><br>
<b>goal : Learn how to collect user information, create different input fields, validate form data, and build accessible HTML forms.</b>   
</p>

## 📚 Overview

HTML Forms are the primary way websites collect input, interact with users, and send data to servers. From simple search bars and login screens to multi-section university registration portals and accessible checkout flows, mastering form controls is essential for every frontend and full-stack developer.

In this phase, you will learn how to structure forms with `<form>`, handle submissions using `action` and `method` (`GET` vs. `POST`), utilize 20+ `<input>` types, build dropdowns (`<select>`), multi-line fields (`<textarea>`), autocomplete suggestions (`<datalist>`), calculation outputs (`<output>`), enforce client-side validation (`required`, `pattern`, `min`/`max`), and follow WCAG accessibility best practices.

---

## 🎯 Learning Objectives

After completing this phase, you will be able to:

- Structure user input containers using `<form>`, `action`, `method` (`GET` & `POST`), and `enctype`.
- Understand the difference between `id` (DOM targeting) and `name` (form payload keys).
- Implement all standard HTML5 `<input>` types (`text`, `email`, `password`, `number`, `date`, `file`, `checkbox`, `radio`, `range`, `color`, etc.).
- Apply control attributes (`required`, `readonly`, `disabled`, `min`, `max`, `minlength`, `maxlength`, `step`, `pattern`, `accept`).
- Pair every form field with semantic `<label>` elements (`for` + `id`) rather than relying solely on `placeholder`.
- Build multi-line text inputs (`<textarea>`), dropdown menus (`<select>` & `<option>`), and suggestion lists (`<datalist>`).
- Group related inputs semantically with `<fieldset>` and `<legend>`.
- Display live calculation results with `<output>`.
- Enforce built-in HTML5 form validation and understand why server-side validation is still mandatory.
- Design keyboard-friendly, screen-reader-accessible forms.

---

## 📑 Table of Contents

1. [Form Structure & Submission (`GET` vs `POST`)](#1-form-structure--submission-get-vs-post)
2. [Core Form Controls & Input Types](#2-core-form-controls--input-types)
3. [Labels, Grouping & Accessibility](#3-labels-grouping--accessibility)
4. [HTML5 Built-in Form Validation](#4-html5-built-in-form-validation)
5. [Module Topics & File Map](#5-module-topics--file-map)
6. [Final Project — Complete Accessible Registration Form](#6-final-project--complete-accessible-registration-form)
7. [Phase Completion Checklist](#7-phase-completion-checklist)

---

## 1. Form Structure & Submission (`GET` vs `POST`)

```html
<form action="/register" method="post">
    <label for="username">Username:</label>
    <input type="text" id="username" name="username" required>
    <button type="submit">Register</button>
</form>
```

| Feature | `GET` Method | `POST` Method |
| :--- | :--- | :--- |
| **Data Location** | Appended to URL query string (`?q=html`) | Sent inside HTTP request body |
| **Best Use Case** | Search bars, filters, bookmarkable queries | Login, registration, sensitive data, file uploads |
| **Security** | Exposed in browser history & logs | Hidden from URL (must still use **HTTPS**) |

---

## 2. Core Form Controls & Input Types

| Element / Type | Purpose |
| :--- | :--- |
| `<input type="text \| email \| password">` | Single-line text, email format, and masked password fields |
| `<input type="number \| range \| date">` | Numeric steppers, sliders, and native date/time pickers |
| `<input type="checkbox">` | Independent multi-select options |
| `<input type="radio">` | Single selection within a shared `name` group |
| `<input type="file">` | File picker (supports `multiple` and `accept`) |
| `<textarea>` | Multi-line text area (`rows`, `cols`) |
| `<select>` & `<option>` | Fixed dropdown selection list |
| `<datalist>` | Autocomplete suggestions paired with `<input list="...">` |
| `<output>` | Displays live calculation or script results |
| `<button>` | Interactive action triggers (`type="submit \| reset \| button"`) |

---

## 3. Labels, Grouping & Accessibility

- **Always connect `<label>` and `<input>`:** Match `<label for="user-email">` with `<input id="user-email">`.
- **Never replace labels with `placeholder`:** Placeholders disappear on typing and are not reliable for screen readers.
- **Group related sections:** Wrap logical sections inside `<fieldset>` with a descriptive `<legend>`.
- **Provide helper instructions:** Link hints using `aria-describedby` and avoid conveying validation errors by color alone.

---

## 4. HTML5 Built-in Form Validation

| Attribute | Purpose | Example |
| :--- | :--- | :--- |
| `required` | Prevents submission if field is empty | `<input type="text" required>` |
| `min` / `max` | Enforces numeric or date boundaries | `<input type="number" min="18" max="60">` |
| `minlength` / `maxlength` | Enforces character count limits | `<input type="password" minlength="8">` |
| `pattern` | Validates input against a Regular Expression | `<input pattern="[A-Z]{3}[0-9]{3}" title="e.g., CSE123">` |

> **Security Note:** Client-side HTML validation improves UX, not security. Always validate and sanitize inputs on the backend server.

---

## 5. Module Topics & File Map

```text
07-Forms/
│
├── README.md
├── 01-Introduction-to-Forms.md
├── 02-Form-Tag.md
├── 03-Action-and-Method.md
├── 04-Input-Element.md
├── 05-Input-Types.md
├── 06-Input-Attributes.md
├── 07-Label-and-Placeholder.md
├── 08-Textarea.md
├── 09-Select-and-Option.md
├── 10-Checkbox.md
├── 11-Radio-Button.md
├── 12-Button-Element.md
├── 13-Fieldset-and-Legend.md
├── 14-Datalist.md
├── 15-Output-Element.md
├── 16-HTML-Form-Validation.md
├── 17-Required-and-Pattern.md
├── 18-Form-Accessibility.md
└── projects/
    └── student-registration-form.html
```

---

## 6. Final Project — Complete Accessible Registration Form

### Project: University Student Registration & Portal Form
Build a complete, accessible HTML5 registration form containing:
1. **Personal Information (`<fieldset>` + `<legend>`):** Full Name, Date of Birth, Gender (`radio`), Profile Photo (`file` with `accept="image/*"`).
2. **Academic Details (`<fieldset>` + `<legend>`):** Student ID (`pattern="[A-Z]{3}[0-9]{3}"`), Department (`<select>`), Preferred Campus (`<datalist>`), and Technical Skills (`checkbox`).
3. **Account & Contact (`<fieldset>` + `<legend>`):** Email, Password (`minlength="8"` with `aria-describedby` helper text), and Bio/Address (`<textarea>`).
4. **Controls & Accessibility:** Connected `<label>` elements on every input, proper `name` attributes, `required` validation, and explicit `submit` + `reset` `<button>` elements.

---

## 7. Phase Completion Checklist

- [ ] Configure `<form>` with `action` and `method` (`GET` vs. `POST`)
- [ ] Use `id` and `name` attributes properly across all form controls
- [ ] Practice common `<input>` types (`text`, `email`, `password`, `number`, `date`, `file`, `range`, `color`)
- [ ] Apply control states (`required`, `readonly`, `disabled`, `checked`, `autofocus`)
- [ ] Connect `<label>` elements with `for` + `id` and use `placeholder` appropriately
- [ ] Build multi-line inputs (`<textarea>`), dropdowns (`<select>`), and suggestions (`<datalist>`)
- [ ] Differentiate between `checkbox` (multi-select) and `radio` (single-select group)
- [ ] Group form sections semantically using `<fieldset>` and `<legend>`
- [ ] Display dynamic results using `<output>`
- [ ] Apply regex validation with `pattern` and `title`
- [ ] Complete the Final Project (`University Student Registration Form`)

---

**Previous Phase:** `Phase 06 — Semantic HTML / Multimedia`  
**Next Phase:** `Phase 08 — HTML Best Practices & Capstone Project`

---

HTML5 Mastery | Learn • Practice • Build
