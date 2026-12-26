# 13. HTML Validation

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how to validate HTML documents, identify markup errors, and improve code quality.

## 📚 Table of Contents

- [1. What is HTML Validation?](#1-what-is-html-validation)
- [2. Why is HTML Validation Important?](#2-why-is-html-validation-important)
- [3. What is W3C?](#3-what-is-w3c)
- [4. W3C HTML Validator](#4-w3c-html-validator)
- [5. Common HTML Validation Errors](#5-common-html-validation-errors)
- [6. How to Validate HTML](#6-how-to-validate-html)
- [7. Example of Invalid HTML](#7-example-of-invalid-html)
- [8. Corrected HTML Example](#8-corrected-html-example)
- [9. Validation vs Accessibility Testing](#9-validation-vs-accessibility-testing)
- [10. Common Mistakes](#10-common-mistakes)
- [11. Best Practices](#11-best-practices)
- [12. Interview Questions](#12-interview-questions)
- [13. Practice Tasks](#13-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What is HTML Validation?

**HTML validation** is the process of checking an HTML document against HTML standards to identify markup errors and potential problems.

It helps developers write correct and standards-conforming HTML.

---

## 2. Why is HTML Validation Important?

HTML validation helps:

- Identify markup errors.
- Find incorrectly nested elements.
- Detect invalid attributes.
- Improve code quality.
- Reduce unexpected browser behavior.
- Maintain standards-based HTML.

> Valid HTML does not automatically guarantee accessibility, security, SEO, or perfect browser behavior.

---

## 3. What is W3C?

**W3C** stands for **World Wide Web Consortium**.

It is an international organization that develops web standards and guidelines. W3C has played an important role in the development of HTML, CSS, and other web technologies.

---

## 4. W3C HTML Validator

The **Nu Html Checker** is a tool for checking HTML documents.

Official validator: **[https://validator.w3.org/nu/](https://validator.w3.org/nu/)**

It can help identify:

- HTML syntax errors.
- Invalid element usage.
- Incorrect attribute usage.
- Structural problems.
- Other markup conformance issues.

---

## 5. Common HTML Validation Errors

### 5.1 Missing Required Document Structure

❌ **Incorrect:**

```html
<head>
  <title>My Website</title>
</head>

<body>
  <h1>Hello</h1>
</body>
```

✅ **Better:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <title>My Website</title>
</head>
<body>
  <h1>Hello</h1>
</body>
</html>
```

### 5.2 Incorrect Nesting

❌ **Incorrect:**

```html
<p>
  This is a paragraph.
  <div>Content</div>
</p>
```

✅ **Better:**

```html
<p>This is a paragraph.</p>

<div>Content</div>
```

### 5.3 Duplicate IDs

❌ **Incorrect:**

```html
<h2 id="title">First Title</h2>

<p id="title">Second Content</p>
```

✅ **Better:**

```html
<h2 id="main-title">First Title</h2>

<p id="description">Second Content</p>
```

> An `id` should be unique within the document.

### 5.4 Missing Attribute Values

❌ **Incorrect:**

```html
<a href>Visit Website</a>
```

✅ **Better:**

```html
<a href="[https://example.com](https://example.com)">Visit Website</a>
```

### 5.5 Invalid Element Usage

Use HTML elements according to their intended semantics and permitted content.

For example, avoid placing block-level page sections inside elements that cannot contain them.

---

## 6. How to Validate HTML

### Method 1: Validate by URL

1. Open the Nu Html Checker.
2. Select the URL validation option.
3. Enter your webpage URL.
4. Run the validation.
5. Review errors and warnings.
6. Fix the problems.
7. Validate again.

### Method 2: Validate by File Upload

1. Open the validator.
2. Select file upload.
3. Choose your HTML file.
4. Submit the file.
5. Review the results.
6. Fix the reported issues.

### Method 3: Validate by Direct Input

1. Open the validator.
2. Select direct input.
3. Paste your HTML code.
4. Submit it.
5. Review errors and warnings.

---

## 7. Example of Invalid HTML

```html
<!DOCTYPE html>
<html>
<head>
  <title>Validation Example</title>
</head>

<body>

  <h1 id="heading">My Website</h1>

  <p>
    Welcome to my website.
    <div>This is a section.</div>
  </p>

  <h2 id="heading">About Us</h2>

  <img src="profile.jpg">

</body>
</html>
```

**Potential problems include:**

- Duplicate `id` values.
- Invalid paragraph nesting.
- Missing alternative text for the image.

---

## 8. Corrected HTML Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Validation Example</title>
</head>

<body>

  <header>
    <h1 id="main-heading">My Website</h1>
  </header>

  <main>
    <p>Welcome to my website.</p>

    <section>
      <h2 id="about-heading">About Us</h2>

      <img
        src="profile.jpg"
        alt="Profile portrait of the website owner">
    </section>
  </main>

</body>
</html>
```

---

## 9. Validation vs Accessibility Testing

These are related but different processes.

| HTML Validation | Accessibility Testing |
| :--- | :--- |
| Checks markup conformance | Checks whether people can use the interface |
| Finds HTML errors | Finds accessibility barriers |
| Checks elements and attributes | Checks names, roles, states, keyboard behavior, and more |
| Uses HTML validators | Uses accessibility tools and manual testing |

> A webpage can have valid HTML and still have serious accessibility problems.

---

## 10. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Ignoring validation errors | Review and fix meaningful errors |
| Duplicate IDs | Use unique IDs |
| Incorrect element nesting | Follow HTML content rules |
| Invalid attributes | Use valid attributes |
| Missing document language | Add the correct `lang` attribute |
| Assuming validation guarantees accessibility | Perform accessibility testing separately |
| Ignoring warnings | Review warnings and understand their impact |

---

## 11. Best Practices

1. Validate HTML regularly.
2. Use semantic HTML elements.
3. Maintain correct nesting.
4. Use unique IDs.
5. Use valid attributes.
6. Add the correct document language.
7. Review errors and warnings.
8. Revalidate after making corrections.
9. Perform separate accessibility testing.
10. Test the webpage in real browsers.

---

## 12. Interview Questions

**Q1. What is HTML validation?**  
It is the process of checking HTML markup against web standards.

**Q2. Why is HTML validation important?**  
It helps identify markup errors and improves code quality.

**Q3. What is W3C?**  
W3C stands for World Wide Web Consortium, an organization that develops web standards.

**Q4. What is the purpose of an HTML validator?**  
It checks HTML documents for markup conformance errors and warnings.

**Q5. Does valid HTML guarantee accessibility?**  
No. Accessibility requires additional testing and evaluation.

**Q6. What is a duplicate ID error?**  
It occurs when multiple elements in the same document use the same ID value.

---

## 13. Practice Tasks

1. Create a simple HTML page.
2. Validate it using the Nu Html Checker.
3. Create an example with duplicate IDs.
4. Create an example with incorrect nesting.
5. Fix all reported errors.
6. Validate the corrected document again.
7. Perform a separate keyboard accessibility test.

---

## ✅ Final Checklist

- [ ] Understand HTML validation.
- [ ] Understand W3C.
- [ ] Know how to use the HTML validator.
- [ ] Identify common validation errors.
- [ ] Fix incorrect nesting.
- [ ] Use unique IDs.
- [ ] Understand validation vs accessibility testing.
- [ ] Validate a complete HTML document.

**Next Topic:** Accessibility Checklist
