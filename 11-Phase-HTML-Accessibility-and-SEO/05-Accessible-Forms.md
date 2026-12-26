# 05. Accessible Forms in HTML

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how to build user-friendly and accessible HTML forms using labels, fieldsets, instructions, and clear error messages.

## 📚 Table of Contents

- [1. What are Accessible Forms?](#1-what-are-accessible-forms)
- [2. Why is Form Accessibility Important?](#2-why-is-form-accessibility-important)
- [3. The Label Element](#3-the-label-element)
- [4. Connecting Label and Input](#4-connecting-label-and-input)
- [5. Placeholder vs Label](#5-placeholder-vs-label)
- [6. Fieldset and Legend](#6-fieldset-and-legend)
- [7. Required Fields](#7-required-fields)
- [8. Form Instructions](#8-form-instructions)
- [9. Accessible Error Messages](#9-accessible-error-messages)
- [10. Complete Accessible Form](#10-complete-accessible-form)
- [11. Common Mistakes](#11-common-mistakes)
- [12. Best Practices](#12-best-practices)
- [13. Interview Questions](#13-interview-questions)
- [14. Practice Tasks](#14-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What are Accessible Forms?

Accessible forms are forms that everyone can understand and use, including people with visual, motor, cognitive, or other disabilities.

An accessible form provides:
- Clear labels.
- Understandable instructions.
- Keyboard-friendly controls.
- Meaningful validation messages.
- Proper relationships between labels and fields.

---

## 2. Why is Form Accessibility Important?

Form accessibility helps users:
- Understand what information is required.
- Identify each input field.
- Complete forms using a keyboard.
- Recognize and correct errors.
- Use assistive technologies effectively.

---

## 3. The Label Element

The HTML `<label>` element provides a descriptive name for a form control.

### Syntax

```html
<label for="username">Username</label>
<input type="text" id="username">
```

> The `for` attribute connects the label to an input element with the matching `id`.

---

## 4. Connecting Label and Input

A label should be programmatically associated with its form control.

### Method 1: Using `for` and `id`

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email">
```

### Method 2: Wrapping the Input

```html
<label>
  Full Name

  <input
    type="text"
    name="fullName">
</label>
```

> Both methods provide a label association.

---

## 5. Placeholder vs Label

A placeholder provides a hint inside an input field. A label identifies the purpose of the field.

### Example

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
  placeholder="example@email.com">
```

| Label | Placeholder |
| :--- | :--- |
| Identifies the field | Gives an example or hint |
| Remains visible | Usually disappears when users type |
| Important for accessibility | Does not replace a label |

> **Remember:** Never use a placeholder as the only label for an input.

---

## 6. Fieldset and Legend

`<fieldset>` groups related form controls. `<legend>` provides a title for that group.

### Example

```html
<fieldset>
  <legend>Select your gender</legend>

  <label>
    <input type="radio" name="gender" value="male">
    Male
  </label>

  <label>
    <input type="radio" name="gender" value="female">
    Female
  </label>

  <label>
    <input type="radio" name="gender" value="other">
    Other
  </label>
</fieldset>
```

> This makes related radio buttons easier to understand.

---

## 7. Required Fields

The `required` attribute indicates that a field must be completed before the form can be submitted.

```html
<label for="username">Username (required)</label>

<input
  type="text"
  id="username"
  name="username"
  required>
```

> Do not communicate required status using color alone.

---

## 8. Form Instructions

Provide clear instructions when users need additional information.

```html
<label for="password">Password</label>

<input
  type="password"
  id="password"
  name="password"
  aria-describedby="password-help">

<p id="password-help">
  Use at least 8 characters.
</p>
```

> `aria-describedby` connects the input to its additional descriptive text.

---

## 9. Accessible Error Messages

Error messages should clearly explain:
- Which field has an error.
- What went wrong.
- How the user can fix it.

### Example

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
  aria-invalid="true"
  aria-describedby="email-error">

<p id="email-error">
  Please enter a valid email address.
</p>
```

**Important:**
- `aria-invalid="true"` indicates that the field currently contains an invalid value.
- `aria-describedby` connects the field to its error message.
- Do not show `aria-invalid="true"` on a field that is not invalid.
- In a real form, validation should identify errors clearly and make them available to assistive technology.

---

## 10. Complete Accessible Form

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Accessible Registration Form</title>
</head>
<body>

  <main>
    <h1>Registration Form</h1>

    <form action="#" method="post">

      <div>
        <label for="fullName">Full Name</label>

        <input
          type="text"
          id="fullName"
          name="fullName"
          autocomplete="name"
          required>
      </div>

      <br>

      <div>
        <label for="email">Email Address</label>

        <input
          type="email"
          id="email"
          name="email"
          autocomplete="email"
          required>
      </div>

      <br>

      <div>
        <label for="password">Password</label>

        <input
          type="password"
          id="password"
          name="password"
          autocomplete="new-password"
          aria-describedby="password-help"
          required>

        <p id="password-help">
          Password must contain at least 8 characters.
        </p>
      </div>

      <br>

      <fieldset>
        <legend>Select your account type</legend>

        <label>
          <input
            type="radio"
            name="accountType"
            value="student"
            required>
          Student
        </label>

        <label>
          <input
            type="radio"
            name="accountType"
            value="professional">
          Professional
        </label>
      </fieldset>

      <br>

      <div>
        <label for="message">Additional Message</label>

        <textarea
          id="message"
          name="message"
          rows="4"
          cols="30">
        </textarea>
      </div>

      <br>

      <button type="submit">Create Account</button>

    </form>
  </main>

</body>
</html>
```

### Code Explanation

| HTML | Purpose |
| :--- | :--- |
| `<form>` | Creates the form |
| `<label>` | Identifies each field |
| `<input>` | Collects user information |
| `<fieldset>` | Groups related controls |
| `<legend>` | Names a control group |
| `required` | Makes a field mandatory |
| `autocomplete` | Helps browsers identify common information |
| `aria-describedby` | Connects additional instructions |
| `<textarea>` | Collects longer text |
| `<button>` | Submits the form |

---

## 11. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Missing labels | Add associated labels |
| Using placeholder as a label | Provide a real label |
| Missing `for` and `id` association | Match the values correctly |
| Unclear error messages | Explain how to fix the error |
| Using color only for errors | Include descriptive text |
| Missing group labels | Use `fieldset` and `legend` |
| No keyboard testing | Test the complete form using a keyboard |

---

## 12. Best Practices

1. Give every form control an accessible name.
2. Associate labels with their controls.
3. Use meaningful input types such as `email`, `tel`, and `password`.
4. Use `fieldset` and `legend` for related controls.
5. Explain required fields clearly.
6. Provide instructions when necessary.
7. Display understandable error messages.
8. Make all controls keyboard accessible.
9. Do not rely only on color to communicate errors.
10. Test forms with a screen reader when possible.

---

## 13. Interview Questions

**Q1. What is an accessible form?**  
An accessible form is a form that people with different abilities can understand and operate.

**Q2. Why is the `label` element important?**  
It provides an accessible name for a form control and helps users understand its purpose.

**Q3. What is the difference between `label` and `placeholder`?**  
A label identifies a field, while a placeholder provides an additional hint.

**Q4. What is the purpose of `fieldset`?**  
It groups related form controls.

**Q5. What is the purpose of `legend`?**  
It provides a caption or title for a fieldset.

**Q6. What does the `required` attribute do?**  
It indicates that a field must be completed before submission.

**Q7. What is `aria-describedby`?**  
It connects an element to other content that provides additional description or instructions.

---

## 14. Practice Tasks

1. Create an accessible login form.
2. Add properly associated labels to every input.
3. Create a registration form with name, email, and password fields.
4. Add a radio-button group using `fieldset` and `legend`.
5. Add instructions using `aria-describedby`.
6. Add an understandable validation error message.
7. Test the form using only a keyboard.
8. Check whether every form control has an accessible name.

---

## ✅ Final Checklist

- [ ] Understand accessible forms.
- [ ] Know the purpose of `<label>`.
- [ ] Connect labels using `for` and `id`.
- [ ] Understand `placeholder` vs `label`.
- [ ] Use `fieldset` and `legend` correctly.
- [ ] Understand required fields.
- [ ] Add helpful form instructions.
- [ ] Understand accessible error messages.
- [ ] Build and test a complete accessible form.

**Next Topic:** Heading Hierarchy
