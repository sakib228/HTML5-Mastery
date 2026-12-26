# 📊 HTML Progress Element

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `07-Progress-Element.md`

---

## Table of Contents

1. [What is the Progress Element?](#1-what-is-the-progress-element)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Syntax](#3-syntax)
4. [Important Attributes](#4-important-attributes)
5. [Indeterminate Progress](#5-indeterminate-progress)
6. [JavaScript Example](#6-javascript-example)
7. [Important Notes](#7-important-notes)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Progress Element?

- **English:** The `<progress>` element represents the completion progress of a task.
- **বাংলা:** কোনো কাজ কতটুকু সম্পন্ন হয়েছে তা দেখানোর জন্য `<progress>` ব্যবহার করা হয়।

---

## 2. Why Do We Use It?

- Show file upload progress.
- Display loading progress.
- Show task completion.
- Display installation progress.

---

## 3. Syntax

```html
<progress value="70" max="100"></progress>
```

### Expected Output
A progress bar showing 70% completion.

---

## 4. Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `value` | Current progress value |
| `max` | Maximum progress value |

---

## 5. Indeterminate Progress

```html
<progress></progress>
```

When the `value` attribute is omitted, the progress is indeterminate. It indicates activity without showing a specific completion percentage.

---

## 6. JavaScript Example

```html
<progress id="myProgress" value="0" max="100"></progress>

<button id="updateBtn">Update Progress</button>

<script>
  const progress = document.getElementById("myProgress");
  const button = document.getElementById("updateBtn");

  button.addEventListener("click", () => {
    progress.value = 70;
  });
</script>
```

### Expected Behavior
Clicking the button updates the progress bar to 70%.

---

## 7. Important Notes

- `value` should not exceed `max`.
- If `max` is omitted, its default value is `1`.
- `<progress>` is for task completion, not general measurements.
- Use a visible label so users understand what the progress represents.

---

## 8. Real-Life Use Cases

- File uploads.
- Download progress.
- Course completion.
- Form submission progress.

---

## 9. Common Mistakes

- Using `<progress>` for battery level or disk usage.
- Forgetting to update the value dynamically when needed.
- Not providing a label.
- Setting invalid progress values.

---

## 10. Interview Questions

1. What is the `<progress>` element?
2. What is the purpose of `value`?
3. What is the purpose of `max`?
4. What is indeterminate progress?
5. What is the difference between `<progress>` and `<meter>`?

---

## 11. Practice Problems

1. Create a 50% progress bar.
2. Create a download progress interface.
3. Update progress using JavaScript.
4. Create a course completion bar.
5. Display progress for multiple tasks.
