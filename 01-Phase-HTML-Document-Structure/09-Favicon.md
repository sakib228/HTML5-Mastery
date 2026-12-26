# 09 — Favicon

- **Level:** Beginner

## 1. What is a Favicon?

### English Explanation
A favicon is a small icon associated with a website. It is commonly displayed in:
- Browser tabs
- Bookmarks
- Browser history
- Some browser interface locations

### সহজ বাংলা Explanation
Favicon হলো website-এর ছোট icon বা logo। Browser tab-এ website title-এর পাশে সাধারণত এটি দেখা যায়।

---

## 2. Syntax

```html
<link rel="icon" href="favicon.ico">
```

---

## 3. Common Favicon Formats

- `.ico`
- `.png`
- `.svg`

---

## 4. PNG Favicon Example

```html
<link rel="icon" type="image/png" href="images/favicon.png">
```

---

## 5. SVG Favicon Example

```html
<link rel="icon" type="image/svg+xml" href="images/favicon.svg">
```

---

## 6. Complete Example

```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>My Website</title>

    <link
        rel="icon"
        type="image/png"
        href="images/favicon.png"
    >

</head>

<body>

    <h1>Welcome to My Website</h1>

</body>

</html>
```

---

## 7. Recommended File Structure

```text
my-website/
│
├── index.html
│
└── images/
    └── favicon.png
```

---

## 8. Common Mistakes

- Incorrect favicon path.
- Missing image file.
- Using an unsupported or unsuitable image.
- Forgetting to refresh the browser cache when testing changes.

---

## 9. Interview Questions

**Q1. What is a favicon?**  
A small icon associated with a website.

**Q2. How do we add a favicon?**  
Using the `<link>` element with `rel="icon"`.

**Q3. Where is a favicon displayed?**  
Commonly in browser tabs and bookmarks.

---

## 10. Practice Problems

1. Create a favicon for your website.
2. Add a PNG favicon.
3. Try using an SVG favicon.
