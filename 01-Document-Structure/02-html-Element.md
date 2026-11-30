# 02 — HTML Element

- **Level:** Beginner

## 1. What is the HTML Element?

### English Explanation
The `<html>` element is the **root element** of an HTML document. All other HTML elements, except the `<!DOCTYPE html>` declaration, are contained inside the `<html>` element.

### সহজ বাংলা Explanation
`<html>` হলো সম্পূর্ণ HTML document-এর **root element**। একটি HTML webpage-এর প্রায় সব element এই `<html>` element-এর ভেতরে থাকে।

---

## 2. Syntax

```html
<html>
    <!-- HTML content -->
</html>
```

---

## 3. `lang` Attribute

The `lang` attribute specifies the primary language of the document.

**English:**
```html
<html lang="en">
```

**Bangla:**
```html
<html lang="bn">
```

---

## 4. Why Use the `lang` Attribute?

- Helps screen readers identify the language for proper pronunciation.
- Helps search engines understand the page language for better indexing.
- Improves overall web accessibility.
- Helps browsers process language-specific content (e.g., spellcheck, translation prompts).

---

## 5. Complete Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <title>HTML Element</title>
</head>

<body>

    <h1>Welcome to HTML</h1>

    <p>This is an HTML document.</p>

</body>

</html>
```

---

## 6. Important Points

- `<html>` is the root element.
- It directly contains `<head>` and `<body>`.
- `lang` defines the primary language of the document.
- Every valid HTML document should have a single `<html>` root element.

---

## 7. Common Mistakes

**Incorrect:**
```html
<html language="en">
```

**Correct:**
```html
<html lang="en">
```

---

## 8. Interview Questions

**Q1. What is the HTML element?**  
The root element of an HTML document that wraps all other elements (except `<!DOCTYPE html>`).

**Q2. What is the purpose of the `lang` attribute?**  
It specifies the primary language of the document for accessibility tools, browsers, and search engines.

**Q3. Can an HTML document have multiple root HTML elements?**  
No. A valid HTML document has only one root `<html>` element.

---

## 9. Practice Problems

1. Create an HTML document using `<html>`.
2. Set the document language to English (`lang="en"`).
3. Change the document language to Bangla (`lang="bn"`).
4. Explain why the `lang` attribute is important.
