# 01 — DOCTYPE Declaration

- **Level:** Beginner

## 1. What is DOCTYPE?

### English Explanation
`<!DOCTYPE html>` is a document type declaration that tells the browser to interpret the document using modern HTML standards. It helps the browser render the webpage in **standards mode**.

### সহজ বাংলা Explanation
`DOCTYPE` হলো HTML document-এর শুরুতে ব্যবহৃত একটি declaration। এটি browser-কে জানায় যে document-টি HTML standard অনুযায়ী তৈরি করা হয়েছে। এটি browser-কে **Standards Mode**-এ webpage render করতে সাহায্য করে।

---

## 2. Syntax

```html
<!DOCTYPE html>
```

---

## 3. Important Information

- `DOCTYPE` is **not** an HTML tag.
- It is a declaration.
- It is written at the very beginning of an HTML document.
- HTML5 uses a simple, case-insensitive `DOCTYPE` declaration.
- It helps avoid **Quirks Mode**.

---

## 4. What is Standards Mode?

**Standards Mode** means the browser follows modern web standards (W3C/WHATWG specifications) when rendering a document.

---

## 5. What is Quirks Mode?

**Quirks Mode** is a compatibility mode that browsers use to reproduce older, non-standard webpage rendering behaviors (used for legacy websites built before web standards were widely adopted).

---

## 6. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>DOCTYPE Example</title>
</head>
<body>

    <h1>Hello World</h1>

    <p>This is my first webpage.</p>

</body>
</html>
```

---

## 7. Common Mistakes

**Incorrect:**
```html
<DOCTYPE html>
```

**Correct:**
```html
<!DOCTYPE html>
```

> **Remember:** `DOCTYPE` starts with an exclamation mark (`!`) and is not written as a normal HTML element.

---

## 8. Interview Questions

**Q1. What is DOCTYPE?**  
`DOCTYPE` is a declaration that tells the browser which document type and HTML version to expect.

**Q2. Is DOCTYPE an HTML tag?**  
No. It is a document type declaration.

**Q3. Where should DOCTYPE be written?**  
At the very beginning of the HTML document, before the `<html>` tag.

**Q4. What is the HTML5 DOCTYPE?**  
```html
<!DOCTYPE html>
```

---

## 9. Practice Problems

1. Write the HTML5 `DOCTYPE` declaration.
2. Create a complete HTML page using `DOCTYPE`.
3. Explain why `DOCTYPE` is important.
4. Explain the difference between Standards Mode and Quirks Mode.
