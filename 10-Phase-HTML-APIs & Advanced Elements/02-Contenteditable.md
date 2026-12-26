# ✏️ HTML Contenteditable Attribute

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `02-Contenteditable.md`

---

## Table of Contents

1. [What is Contenteditable?](#1-what-is-contenteditable)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Syntax](#3-syntax)
4. [Example](#4-example)
5. [JavaScript Example](#5-javascript-example)
6. [Important Notes](#6-important-notes)
7. [Real-Life Use Cases](#7-real-life-use-cases)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What is Contenteditable?

- **English:** The `contenteditable` attribute makes the content of an HTML element editable directly inside the browser.
- **বাংলা:** `contenteditable` ব্যবহার করলে ওয়েবপেজের কোনো element-এর text সরাসরি browser থেকে edit করা যায়।

---

## 2. Why Do We Use It?

- Create editable text areas.
- Build simple text editors.
- Allow users to modify content.
- Create interactive interfaces.

---

## 3. Syntax

```html
<p contenteditable="true">
  You can edit this text.
</p>
```

### Values

| Value | Meaning |
| :--- | :--- |
| `true` | Content is editable |
| `false` | Content is not editable |
| `plaintext-only` | Allows plain-text editing without rich formatting |

---

## 4. Example

```html
<h2 contenteditable="true">
  My Profile
</h2>

<p contenteditable="true">
  I am learning HTML.
</p>
```

### Expected Output
The heading and paragraph can be edited directly in the browser.

---

## 5. JavaScript Example

```html
<p id="editableText" contenteditable="true">
  Original Text
</p>

<button id="saveBtn">Show Updated Text</button>

<script>
  const text = document.getElementById("editableText");
  const button = document.getElementById("saveBtn");

  button.addEventListener("click", () => {
    console.log(text.textContent);
  });
</script>
```

### Explanation
- `contenteditable` allows editing.
- `textContent` reads the updated text.
- Clicking the button displays the current text in the console.

---

## 6. Important Notes

- `contenteditable` does not automatically save content.
- JavaScript is needed to store or process changes.
- Editable content may accept rich formatting depending on the mode.
- Never trust user-edited HTML as safe input.

---

## 7. Real-Life Use Cases

- Online text editors.
- Editable profile descriptions.
- Simple note-taking interfaces.
- Content management interfaces.

---

## 8. Common Mistakes

- Assuming changes are automatically saved.
- Using `innerHTML` with untrusted user input.
- Forgetting to provide clear editing instructions.
- Ignoring keyboard accessibility.

---

## 9. Interview Questions

1. What is `contenteditable`?
2. What are its possible values?
3. Does it automatically save content?
4. What is the difference between `contenteditable` and `<textarea>`?
5. How can JavaScript read edited content?

---

## 10. Practice Problems

1. Make a heading editable.
2. Make a paragraph editable.
3. Add a button to display edited text.
4. Build a simple editable profile card.
5. Create a basic note editor.
