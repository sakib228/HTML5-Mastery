# 10 — Linking CSS

- **Level:** Beginner

## 1. What is CSS?

### English Explanation
CSS stands for **Cascading Style Sheets**. It is used to control the presentation and layout of HTML documents. CSS can define:
- Colors
- Fonts
- Spacing
- Borders
- Layouts
- Animations
- Responsive designs

### সহজ বাংলা Explanation
CSS দিয়ে HTML webpage-এর design করা হয়। HTML structure তৈরি করে, আর CSS সেই structure-কে সুন্দরভাবে সাজায়।

---

## 2. Three Ways to Add CSS

### 1. Inline CSS
CSS is written directly inside an HTML element using the `style` attribute.

```html
<h1 style="color: blue;">Hello World</h1>
```

### 2. Internal CSS
CSS is written inside the `<style>` element.

```html
<!DOCTYPE html>
<html>
<head>

    <style>
        h1 {
            color: blue;
        }
    </style>

</head>
<body>

    <h1>Hello World</h1>

</body>
</html>
```

### 3. External CSS
CSS is written in a separate `.css` file. This is generally the recommended approach for reusable styles.

---

## 3. Linking External CSS

**HTML:**
```html
<link rel="stylesheet" href="style.css">
```

**CSS file:**
```css
h1 {
    color: blue;
}

p {
    font-size: 18px;
}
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

    <title>External CSS Example</title>

    <link rel="stylesheet" href="css/style.css">

</head>

<body>

    <h1>Welcome to CSS</h1>

    <p>I am learning external CSS.</p>

</body>

</html>
```

### `css/style.css`
```css
body {
    background-color: #f1f5f9;
    font-family: Arial, sans-serif;
}

h1 {
    color: royalblue;
}

p {
    font-size: 18px;
    color: #333;
}
```

---

## 5. File Structure

```text
my-website/
│
├── index.html
│
└── css/
    └── style.css
```

---

## 6. Explanation of Link Attributes

```html
<link rel="stylesheet" href="css/style.css">
```

- `link` connects an external resource.
- `rel="stylesheet"` identifies the resource as a stylesheet.
- `href` specifies the file path.

---

## 7. Inline vs Internal vs External CSS

| Type | Location | Recommended Use |
| :--- | :--- | :--- |
| **Inline** | Inside HTML element | Small special cases |
| **Internal** | Inside `<style>` | Single-page examples |
| **External** | Separate CSS file | Most real projects |

---

## 8. Common Mistakes

- Incorrect CSS file path.
- Forgetting `rel="stylesheet"`.
- Incorrect filename.
- Saving CSS with `.html` extension.
- Placing the CSS file in a different folder without updating the path.

---

## 9. Interview Questions

**Q1. What does CSS stand for?**  
Cascading Style Sheets.

**Q2. How do we connect external CSS?**  
Using the `<link>` element.

**Q3. What does `rel="stylesheet"` mean?**  
It identifies the linked resource as a stylesheet.

**Q4. What is the recommended way to organize CSS in larger projects?**  
Using external stylesheets.

---

## 10. Practice Problems

1. Create a `style.css` file.
2. Connect it to `index.html`.
3. Change the background color.
4. Change heading and paragraph styles.
5. Create a separate CSS folder.
