# 01. Anchor Tag (`<a>`)

## 📑 Table of Contents

1. What is an Anchor Tag?
2. Why do we use Anchor Tags?
3. How does an Anchor Tag work?
4. Syntax
5. Basic Example
6. Real-world Example
7. Expected Output
8. Important Attributes
9. Common Mistakes
10. Interview Questions
11. Practice Problems

---

## 01. What is an Anchor Tag?

### English Explanation

The HTML anchor (`<a>`) element creates a hyperlink that connects one webpage or resource to another.

It allows users to navigate between pages, websites, files, email addresses, and specific sections of a webpage.

### সহজ বাংলা Explanation

HTML-এর `<a>` tag ব্যবহার করে hyperlink তৈরি করা হয়।

এর মাধ্যমে একটি webpage থেকে অন্য webpage, website, file অথবা একই page-এর নির্দিষ্ট section-এ যাওয়া যায়।

---

## 02. Why do we use Anchor Tags?

We use anchor tags to:

- Navigate between webpages.
- Open external websites.
- Link downloadable files.
- Create email links.
- Create phone links.
- Navigate to specific page sections.

---

## 03. How does an Anchor Tag work?

When a user clicks an anchor link, the browser follows the destination specified in the `href` attribute.

Example:

```html
<a href="https://www.google.com">Visit Google</a>
```

Here:

- `<a>` creates a hyperlink.
- `href` specifies the destination.
- `Visit Google` is the clickable text.

---

## 04. Syntax

```html
<a href="URL">Link Text</a>
```

---

## 05. Basic Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Anchor Tag Example</title>
</head>
<body>

    <h1>HTML Anchor Tag</h1>

    <a href="https://www.google.com">
        Visit Google
    </a>

</body>
</html>
```

---

## 06. Expected Output

HTML Anchor Tag

Visit Google

Clicking the link opens Google.

---

## 07. Real-world Example

```html
<nav>
    <a href="index.html">Home</a>
    <a href="about.html">About</a>
    <a href="projects.html">Projects</a>
    <a href="contact.html">Contact</a>
</nav>
```

This creates a basic website navigation menu.

---

## 08. Important Attributes

| Attribute | Purpose |
|---|---|
| href | Specifies destination |
| target | Specifies where to open the link |
| download | Downloads a resource |
| rel | Defines relationship with destination |
| title | Provides additional information |

---

## 09. Common Mistakes

1. Forgetting the `href` attribute.
2. Using an incorrect URL.
3. Forgetting closing `</a>` tag.
4. Using meaningless link text like "Click here" everywhere.
5. Opening external links without considering security.

---

## 10. Interview Questions

**Q1. What is an anchor tag?**

Answer: The `<a>` element creates hyperlinks in HTML.

**Q2. Which attribute defines the destination of an anchor tag?**

Answer: The `href` attribute.

**Q3. Can an anchor tag link to another webpage?**

Answer: Yes.

**Q4. Can an anchor tag link to a specific section?**

Answer: Yes, by using an element ID with `href="#id"`.

**Q5. Is the anchor tag an inline element?**

Answer: Yes, by default it is inline.

---

## 11. Practice Problems

1. Create a link to Google.
2. Create a link to YouTube.
3. Create a navigation menu with four links.
4. Create a link to another HTML page.
5. Create a link to a specific section of a webpage.

---

**Next Topic:** [02 — Href Attribute](./02-Href-Attribute.md)
