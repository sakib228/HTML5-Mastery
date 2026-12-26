# 11 — Linking JavaScript

- **Level:** Beginner

## 1. What is JavaScript?

### English Explanation
JavaScript is a programming language used to add logic, behavior, and interactivity to webpages. It can:
- Handle button clicks.
- Validate forms.
- Update webpage content.
- Fetch data from APIs.
- Create interactive interfaces.

### সহজ বাংলা Explanation
JavaScript হলো programming language। এটি webpage-এ functionality এবং interactivity যোগ করে। যেমন:
- Button click করলে কিছু ঘটানো।
- Form validation করা।
- HTML content পরিবর্তন করা।
- API থেকে data আনা।

---

## 2. Three Ways to Add JavaScript

### 1. Inline JavaScript
```html
<button onclick="alert('Hello!')">Click Me</button>
```
Useful for small demonstrations, but generally avoid inline event handlers in larger projects.

### 2. Internal JavaScript
JavaScript is written inside the `<script>` element.

```html
<script>
    console.log("Hello JavaScript!");
</script>
```

### 3. External JavaScript
JavaScript is written in a separate `.js` file. This is generally the recommended approach for reusable code.

---

## 3. Linking External JavaScript

```html
<script src="script.js"></script>
```

---

## 4. Complete Example

### `index.html`
```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>JavaScript Example</title>

</head>

<body>

    <h1>Hello JavaScript</h1>

    <button id="myButton">Click Me</button>

    <p id="message">Original Message</p>

    <script src="js/script.js"></script>

</body>

</html>
```

### `js/script.js`
```javascript
const button = document.querySelector("#myButton");

const message = document.querySelector("#message");

button.addEventListener("click", function () {

    message.textContent = "JavaScript is working!";

});
```

---

## 5. What is the Script Tag?

The `<script>` element is used to embed or reference JavaScript code.

```html
<script src="script.js"></script>
```

---

## 6. What is the `defer` Attribute?

The `defer` attribute tells the browser to download an external classic script while HTML is being parsed and execute it after HTML parsing is complete.

```html
<script src="script.js" defer></script>
```

---

## 7. Without `defer` vs With `defer`

### Without `defer` in `<head>`
```html
<head>
    <script src="script.js"></script>
</head>
```
For a classic script, the browser generally pauses HTML parsing while the script is fetched and executed. This can cause problems if the script tries to access HTML elements that have not yet been parsed.

### With `defer`
```html
<head>
    <script src="script.js" defer></script>
</head>
```
The browser downloads the script while parsing HTML and executes it after parsing is complete. This is useful when the script needs to access DOM elements.

---

## 8. `async` vs `defer`

| `defer` | `async` |
| :--- | :--- |
| Downloads while HTML parsing continues | Downloads while HTML parsing continues |
| Executes after HTML parsing | Executes as soon as available |
| Deferred scripts preserve document order | Execution order is not guaranteed |
| Useful for DOM-dependent scripts | Useful for independent scripts |

> **Note:** `async` and `defer` are primarily relevant to external classic scripts. Module scripts have their own loading behavior.

---

## 9. Recommended File Structure

```text
my-website/
│
├── index.html
│
├── css/
│   └── style.css
│
└── js/
    └── script.js
```

---

## 10. Common Mistakes

- Incorrect JavaScript file path.
- Wrong filename extension.
- Selecting an element before it exists in the DOM.
- Forgetting the `src` attribute.
- Using `async` when execution order is important.
- Assuming `defer` works the same way for inline scripts.

---

## 11. Interview Questions

**Q1. What does JavaScript do?**  
It adds logic and interactivity to webpages.

**Q2. How do we connect an external JavaScript file?**  
Using the `<script>` element with the `src` attribute.

**Q3. What is the `defer` attribute?**  
It downloads an external classic script during HTML parsing and executes it after parsing is complete.

**Q4. What is the difference between `async` and `defer`?**  
Deferred scripts execute after parsing in document order; `async` scripts execute as soon as they are ready, without guaranteed order.

**Q5. Where should we place the `<script>` tag?**  
It can be placed in the `<head>` with `defer`, or near the end of the `<body>`.

---

## 12. Practice Problems

1. Create an external JavaScript file.
2. Connect it to HTML.
3. Display a message in the browser console.
4. Select an HTML element using JavaScript.
5. Change paragraph text when a button is clicked.
6. Test the script with and without `defer`.
7. Explain `async` vs `defer`.
