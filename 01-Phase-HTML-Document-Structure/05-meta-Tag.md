# 05 — Meta Tag

- **Level:** Beginner

## 1. What is a Meta Tag?

### English Explanation
The `<meta>` element provides metadata about an HTML document. Metadata is information about the webpage rather than the main visible content.

### সহজ বাংলা Explanation
`<meta>` tag দিয়ে webpage সম্পর্কে অতিরিক্ত information দেওয়া হয়। যেমন:
- Character encoding
- Page description
- Viewport settings
- Author information

---

## 2. Syntax

```html
<meta name="description" content="Page description">
```

Meta elements are **void elements**. They do not have closing tags.

---

## 3. Common Meta Tags

### Character Encoding
```html
<meta charset="UTF-8">
```

### Viewport
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### Description
```html
<meta name="description" content="Learn HTML step by step.">
```

### Author
```html
<meta name="author" content="Md. Sakib Hossain">
```

### Theme Color
```html
<meta name="theme-color" content="#0f172a">
```

Browser support and visual behavior for `theme-color` can vary.

---

## 4. Complete Example

```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <meta
        name="description"
        content="A beginner-friendly HTML learning website."
    >

    <meta name="author" content="HTML Mastery">

    <title>HTML Learning</title>

</head>

<body>

    <h1>Learn HTML</h1>

</body>

</html>
```

---

## 5. Why Are Meta Tags Important?

- Help browsers understand document information.
- Support responsive layouts.
- Define character encoding.
- Provide information used by search engines and other services.

---

## 6. Common Mistakes

- Forgetting quotation marks around attribute values.
- Writing `<meta>` tags inside `<body>`.
- Using duplicate `charset` declarations unnecessarily.
- Assuming a `meta description` guarantees a specific search ranking.

---

## 7. Interview Questions

**Q1. What is metadata?**  
Information that describes other information.

**Q2. What is the purpose of meta tags?**  
To provide information about an HTML document.

**Q3. Is `<meta>` a void element?**  
Yes.

---

## 8. Practice Problems

1. Add a `description` meta tag.
2. Add an `author` meta tag.
3. Add a `theme-color` meta tag.
4. Explain the difference between metadata and visible webpage content.
