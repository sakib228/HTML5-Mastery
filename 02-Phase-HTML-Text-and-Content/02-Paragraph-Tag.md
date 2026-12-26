# 02 — Paragraph Tag

- **Level:** Beginner

## 1. What is a Paragraph Tag?

### English Explanation
The `<p>` element represents a paragraph of text. It is commonly used for descriptions, articles, explanations, and general written content.

### সহজ বাংলা Explanation
`<p>` tag দিয়ে webpage-এ paragraph বা text-এর অনুচ্ছেদ তৈরি করা হয়। যেমন:
- Introduction
- Description
- Blog content
- Article text

---

## 2. Syntax

```html
<p>This is a paragraph.</p>
```

---

## 3. Example

```html
<h1>About HTML</h1>

<p>
    HTML stands for HyperText Markup Language.
</p>

<p>
    HTML is used to structure webpage content.
</p>
```

---

## 4. Multiple Paragraphs

```html
<p>First paragraph.</p>

<p>Second paragraph.</p>

<p>Third paragraph.</p>
```

Browsers normally display separate paragraphs with spacing between them.

---

## 5. Important Notes

- `<p>` is a block-level element by default.
- Browsers normally add spacing around paragraphs.
- Browsers collapse repeated whitespace in normal HTML text.
- Paragraphs should contain phrasing content, not arbitrary block elements.

---

## 6. Common Mistakes

**Incorrect:**
```html
<p>
    First paragraph.

    <div>Another section</div>
</p>
```
A paragraph cannot contain a `<div>` element.

**Correct:**
```html
<p>First paragraph.</p>

<div>Another section</div>
```

---

## 7. Interview Questions

**Q1. What is the purpose of `<p>`?**  
It represents a paragraph.

**Q2. Is `<p>` a block-level element by default?**  
Yes.

**Q3. Can a paragraph contain another paragraph?**  
No.

---

## 8. Practice Problems

1. Write three paragraphs about yourself.
2. Create an introduction section.
3. Create a paragraph explaining HTML.
4. Write a short blog using multiple paragraphs.
