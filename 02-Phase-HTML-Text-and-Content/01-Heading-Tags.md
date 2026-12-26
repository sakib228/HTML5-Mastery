# 01 — Heading Tags

- **Level:** Beginner

## 1. What are Heading Tags?

### English Explanation
HTML provides six heading elements, from `<h1>` to `<h6>`. They represent different levels of headings in a document. `<h1>` represents the highest-level heading, while `<h6>` represents the lowest-level heading.

### সহজ বাংলা Explanation
Heading tag দিয়ে webpage-এর title এবং section heading তৈরি করা হয়। HTML-এ মোট ছয়টি heading level আছে।
- `<h1>` সবচেয়ে গুরুত্বপূর্ণ level।
- `<h6>` সবচেয়ে নিচের level।

---

## 2. Syntax

```html
<h1>Main Heading</h1>

<h2>Subheading</h2>

<h3>Section Heading</h3>
```

---

## 3. All Six Heading Tags

```html
<h1>Heading 1</h1>

<h2>Heading 2</h2>

<h3>Heading 3</h2>

<h4>Heading 4</h4>

<h5>Heading 5</h5>

<h6>Heading 6</h6>
```

---

## 4. Example

```html
<h1>HTML Mastery</h1>

<h2>Introduction to HTML</h2>

<h3>What is HTML?</h3>

<h4>HTML Definition</h4>

<h5>Important Notes</h5>

<h6>Extra Information</h6>
```

---

## 5. Why Use Heading Tags?

- Organize webpage content.
- Improve document structure.
- Help users scan content.
- Support accessibility.
- Help search engines understand page structure.

---

## 6. Proper Heading Hierarchy

**Recommended:**
```html
<h1>Web Development</h1>

<h2>Frontend Development</h2>

<h3>HTML</h3>

<h3>CSS</h3>

<h3>JavaScript</h3>

<h2>Backend Development</h2>

<h3>Node.js</h3>
```

> Avoid choosing heading levels only because of their visual size. CSS should control visual appearance.

---

## 7. Important Notes

- Use headings in a meaningful hierarchy.
- Do not use headings only to make text large.
- A page generally benefits from one clear main heading.
- Multiple `<h1>` elements are permitted by HTML, but a clear and logical hierarchy is important.

---

## 8. Common Mistakes

**Incorrect:**
```html
<h1>Main Heading</h1>

<h5>Subheading</h5>
```

**Better:**
```html
<h1>Main Heading</h1>

<h2>Subheading</h2>
```

---

## 9. Interview Questions

**Q1. How many heading levels are available in HTML?**  
Six.

**Q2. Which is the highest-level heading?**  
`<h1>`.

**Q3. Which is the lowest-level heading?**  
`<h6>`.

**Q4. Why are headings important?**  
They organize content and improve readability and accessibility.

---

## 10. Practice Problems

1. Create a webpage with all six headings.
2. Create an article using proper heading hierarchy.
3. Create an educational webpage with multiple sections.
4. Explain why heading hierarchy matters.
