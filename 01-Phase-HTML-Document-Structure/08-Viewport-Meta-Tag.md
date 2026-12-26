# 08 — Viewport Meta Tag

- **Level:** Beginner

## 1. What is Viewport?

### English Explanation
The viewport is the visible area of a webpage within the browser window. The viewport meta tag helps browsers determine how the page should be displayed on different device screens.

### সহজ বাংলা Explanation
Viewport হলো browser-এর মধ্যে webpage-এর যে অংশটি দেখা যায়। Mobile, tablet এবং desktop-এর screen size আলাদা। Viewport meta tag browser-কে device-এর screen অনুযায়ী webpage display করতে সাহায্য করে।

---

## 2. Syntax

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

---

## 3. Explanation

- **`width=device-width`**: Sets the layout viewport width to the device width.
- **`initial-scale=1.0`**: Sets the initial zoom level to `100%`.

---

## 4. Example

```html
<!DOCTYPE html>
<html lang="en">

<head>

    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <title>Responsive Website</title>

</head>

<body>

    <h1>Responsive Web Design</h1>

    <p>This webpage is ready for responsive styling.</p>

</body>

</html>
```

---

## 5. Why Is It Important?

- Helps mobile browsers display webpages correctly.
- Supports responsive design.
- Helps CSS media queries work with the intended viewport.
- Provides an appropriate initial scale.

---

## 6. Important Note

> The viewport meta tag alone does not make a website fully responsive. You also need responsive CSS, flexible layouts, and suitable images.

---

## 7. Common Mistakes

- Forgetting the viewport meta tag.
- Writing an incorrect `content` value.
- Thinking viewport automatically creates responsive layouts.
- Disabling zoom unnecessarily (which harms accessibility).

---

## 8. Interview Questions

**Q1. What is viewport?**  
The visible area of a webpage in a browser.

**Q2. What is the purpose of the viewport meta tag?**  
It helps control the layout viewport and initial scale on devices.

**Q3. Does the viewport tag alone make a website responsive?**  
No. Responsive CSS is also required.

---

## 9. Practice Problems

1. Add the viewport meta tag to an HTML document.
2. Explain `width=device-width`.
3. Explain `initial-scale=1.0`.
4. Test your page using browser responsive mode.
