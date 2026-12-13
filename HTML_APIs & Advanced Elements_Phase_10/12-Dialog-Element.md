# 💬 HTML Dialog Element (`<dialog>`)

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `12-Dialog-Element.md`

---

## Table of Contents

1. [What is the Dialog Element?](#1-what-is-the-dialog-element)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Syntax](#3-syntax)
4. [JavaScript Dialog Methods](#4-javascript-dialog-methods)
5. [Complete Example](#5-complete-example)
6. [Modal vs Non-Modal](#6-modal-vs-non-modal)
7. [Important Notes](#7-important-notes)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Dialog Element?

- **English:** The `<dialog>` element represents a dialog box or interactive window.
- **বাংলা:** ওয়েবপেজে modal বা non-modal dialog box তৈরি করতে `<dialog>` ব্যবহার করা হয়।

---

## 2. Why Do We Use It?

- Display confirmation messages.
- Create login dialogs.
- Show alerts.
- Display forms inside modal windows.
- Build interactive interfaces.

---

## 3. Syntax

```html
<dialog open>
  <h2>Hello!</h2>
  <p>This is a dialog box.</p>
</dialog>
```

The `open` attribute makes the dialog visible as a non-modal dialog.

---

## 4. JavaScript Dialog Methods

| Method | Purpose |
| :--- | :--- |
| `show()` | Opens a non-modal dialog |
| `showModal()` | Opens a modal dialog |
| `close()` | Closes the dialog |

---

## 5. Complete Example

```html
<button id="openBtn">Open Dialog</button>

<dialog id="myDialog">
  <h2>Welcome!</h2>
  <p>This is an HTML dialog.</p>

  <button id="closeBtn">Close</button>
</dialog>

<script>
  const dialog = document.getElementById("myDialog");

  document.getElementById("openBtn").addEventListener("click", () => {
    dialog.showModal();
  });

  document.getElementById("closeBtn").addEventListener("click", () => {
    dialog.close();
  });
</script>
```

### Expected Behavior
1. Click **Open Dialog**.
2. A modal dialog appears.
3. Click **Close**.
4. The dialog disappears.

---

## 6. Modal vs Non-Modal

| Modal Dialog | Non-Modal Dialog |
| :--- | :--- |
| Opened with `showModal()` | Opened with `show()` |
| Blocks interaction with the rest of the page | Allows interaction with the rest of the page |
| Appears in the modal dialog layer | Does not enter the modal dialog layer |

---

## 7. Important Notes

- `showModal()` opens a modal dialog.
- `show()` opens a non-modal dialog.
- `close()` closes the dialog.
- Modal dialogs can be closed with `Escape` under normal browser behavior.
- Use clear labels and accessible controls.

---

## 8. Real-Life Use Cases

- Login popups.
- Delete confirmation.
- Form submission confirmation.
- Settings windows.
- Information dialogs.

---

## 9. Common Mistakes

- Calling `showModal()` when the dialog is already open.
- Forgetting to provide a close button.
- Confusing `show()` with `showModal()`.
- Ignoring keyboard accessibility.

---

## 10. Interview Questions

1. What is the `<dialog>` element?
2. What is the difference between `show()` and `showModal()`?
3. What does `close()` do?
4. What is a modal dialog?
5. Can a dialog be controlled using JavaScript?

---

## 11. Practice Problems

1. Create a simple dialog.
2. Add an **Open** button.
3. Add a **Close** button.
4. Create a delete confirmation dialog.
5. Build a login dialog interface.
