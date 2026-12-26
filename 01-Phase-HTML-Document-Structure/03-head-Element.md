# 03 — Head Element

- **Level:** Beginner

## 1. What is the Head Element?

### English Explanation
The `<head>` element contains metadata and resource information about an HTML document. It can contain:
- Document title
- Meta information
- CSS links
- Favicon links
- Other resource references

Most content inside `<head>` is not displayed as normal webpage content.

### সহজ বাংলা Explanation
`<head>` হলো HTML document-এর একটি গুরুত্বপূর্ণ অংশ। এখানে webpage সম্পর্কে বিভিন্ন information রাখা হয়। যেমন:
- Website title
- Character encoding
- Responsive design information
- CSS file
- Favicon

---

## 2. Syntax

```html
<head>
    <!-- Metadata -->
</head>
```

---

## 3. Example

```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>

    <link rel="stylesheet" href="style.css">

</head>

<body>

    <h1>Hello World</h1>

</body>
</html>
```

---

## 4. Important Elements Inside Head

| Element | Purpose |
| :--- | :--- |
| `<title>` | Document title |
| `<meta>` | Metadata |
| `<link>` | External resources |
| `<style>` | Internal CSS |
| `<script>` | JavaScript |
| `<base>` | Base URL for relative URLs |

---

## 5. Head vs Body

| Head | Body |
| :--- | :--- |
| Contains metadata | Contains webpage content |
| Usually not visible | Visible content is rendered here |
| Contains title | Contains headings |
| Contains CSS links | Contains paragraphs |
| Contains meta tags | Contains images |

---

## 6. Common Mistakes

- Putting normal webpage content inside `<head>`.
- Forgetting the `<title>` element.
- Forgetting character encoding.
- Writing multiple unnecessary `<head>` sections.

---

## 7. Interview Questions

**Q1. What is the purpose of `<head>`?**  
It contains metadata and resource information.

**Q2. Is the head content visible on the webpage?**  
Most head content is not displayed as normal page content.

**Q3. Can we connect CSS inside `<head>`?**  
Yes. We commonly use `<link>` inside `<head>`.

---

## 8. Practice Problems

1. Create a `<head>` section.
2. Add a `<title>`.
3. Add UTF-8 encoding (`<meta charset="UTF-8">`).
4. Connect an external CSS file.
