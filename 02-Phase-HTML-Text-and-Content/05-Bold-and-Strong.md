# 05 — Bold and Strong

- **Level:** Beginner

## 1. What is Bold Text?

HTML provides two commonly used elements:
- `<b>`
- `<strong>`

They may look similar visually, but their meanings are different.

---

## 2. The `<b>` Element

### English Explanation
The `<b>` element draws attention to text without indicating that it has greater importance.

### বাংলা Explanation
`<b>` tag দিয়ে কোনো text-কে stylistically আলাদা বা bold হিসেবে দেখানো হয়।

---

## 3. Syntax

```html
<b>Bold Text</b>
```

---

## 4. The `<strong>` Element

### English Explanation
The `<strong>` element indicates that its content has strong importance, seriousness, or urgency.

### বাংলা Explanation
`<strong>` tag দিয়ে বোঝানো হয় যে text-টি গুরুত্বপূর্ণ।

---

## 5. Syntax

```html
<strong>Important Text</strong>
```

---

## 6. Example

```html
<p>
    This is <b>bold text</b>.
</p>

<p>
    This is <strong>important text</strong>.
</p>
```

Both are commonly displayed in bold by browsers.

---

## 7. `<b>` vs `<strong>`

| `<b>` | `<strong>` |
| :--- | :--- |
| Draws attention | Indicates strong importance |
| Stylistic meaning | Semantic meaning |
| Does not indicate importance by itself | Indicates importance |

---

## 8. Common Mistakes

- Using `<b>` for every important message.
- Thinking `<b>` and `<strong>` mean exactly the same thing.
- Using bold elements instead of CSS for purely visual styling.

---

## 9. Interview Questions

**Q1. What is the difference between `<b>` and `<strong>`?**  
`<b>` draws attention stylistically; `<strong>` indicates importance.

**Q2. Which element should be used for important information?**  
`<strong>`.

---

## 10. Practice Problems

1. Create a paragraph using `<b>`.
2. Highlight important instructions using `<strong>`.
3. Explain the semantic difference.
