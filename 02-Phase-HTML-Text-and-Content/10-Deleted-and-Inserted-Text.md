# 10 — Deleted and Inserted Text

- **Level:** Beginner

## 1. Introduction

HTML provides two elements to represent changes in text:
- `<del>`
- `<ins>`

---

## 2. Deleted Text

### English Explanation
The `<del>` element represents text that has been deleted from a document.

### বাংলা Explanation
`<del>` tag দিয়ে এমন text বোঝানো হয় যা document থেকে delete বা remove করা হয়েছে।

---

## 3. Syntax

```html
<del>Deleted Text</del>
```

---

## 4. Inserted Text

### English Explanation
The `<ins>` element represents text that has been added to a document.

### বাংলা Explanation
`<ins>` tag দিয়ে document-এ নতুন যোগ করা text বোঝানো হয়।

---

## 5. Syntax

```html
<ins>Inserted Text</ins>
```

---

## 6. Example

```html
<p>
    Original Price:
    <del>$100</del>

    New Price:
    <ins>$80</ins>
</p>
```

---

## 7. Expected Output

Original price appears deleted, while the new price appears inserted. Browsers commonly display deleted text with a strikethrough and inserted text with an underline.

---

## 8. Real-life Use Cases

- Price updates
- Edited documents
- Revision history
- Updated information

---

## 9. Common Mistakes

- Confusing `<del>` with strikethrough-only styling.
- Using `<ins>` just to underline text.
- Forgetting that these elements describe document edits.

---

## 10. Interview Questions

**Q1. What is the purpose of `<del>`?**  
It represents deleted text.

**Q2. What is the purpose of `<ins>`?**  
It represents inserted text.

---

## 11. Practice Problems

1. Show an old and new product price.
2. Create an edited paragraph.
3. Explain the difference between `<del>` and `<ins>`.
