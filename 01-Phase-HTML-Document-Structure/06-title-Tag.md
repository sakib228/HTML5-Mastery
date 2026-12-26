# 06 — Title Tag

- **Level:** Beginner

## 1. What is the Title Tag?

### English Explanation
The `<title>` element defines the title of an HTML document. It is usually displayed in:
- Browser tab
- Browser bookmarks
- Search engine result titles (when selected by the search engine)

### সহজ বাংলা Explanation
`<title>` tag দিয়ে webpage-এর title নির্ধারণ করা হয়। Browser tab-এ সাধারণত এই title দেখা যায়।

---

## 2. Syntax

```html
<title>My Website</title>
```

---

## 3. Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
    <title>My Portfolio Website</title>
</head>

<body>

    <h1>Welcome to My Portfolio</h1>

</body>

</html>
```

---

## 4. Important Points

- The `<title>` belongs inside `<head>`.
- A page should have a meaningful title.
- Each page should have a title that describes its content.
- The `<title>` is not the same as an `<h1>` heading.

---

## 5. Title vs H1

| `<title>` | `<h1>` |
| :--- | :--- |
| Written inside `<head>` | Written inside `<body>` |
| Defines document title | Defines a page heading |
| Usually appears in browser tab | Appears in webpage content |

---

## 6. Common Mistakes

- Writing `<title>` inside `<body>`.
- Leaving the `<title>` empty.
- Using the same unclear title for every page.
- Confusing `<title>` with a page heading (`<h1>`).

---

## 7. Interview Questions

**Q1. What is the purpose of `<title>`?**  
It defines the document title.

**Q2. Where should `<title>` be written?**  
Inside the `<head>` element.

**Q3. What is the difference between `<title>` and `<h1>`?**  
`<title>` describes the document (shown in the browser tab); `<h1>` is a visible heading in the page content.

---

## 8. Practice Problems

1. Create a webpage titled **My Portfolio**.
2. Create another page titled **About Me**.
3. Explain `<title>` vs `<h1>`.
