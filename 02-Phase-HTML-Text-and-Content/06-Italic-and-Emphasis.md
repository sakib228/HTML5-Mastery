# 06 — Italic and Emphasis

- **Level:** Beginner

## 1. Introduction

HTML provides two commonly used elements for italic-like text:
- `<i>`
- `<em>`

They may look similar, but they have different meanings.

---

## 2. The `<i>` Element

### English Explanation
The `<i>` element represents text in an alternate voice or mood, or text that is otherwise set apart from normal prose.

### বাংলা Explanation
`<i>` tag দিয়ে এমন text বোঝানো হয় যা সাধারণ text থেকে আলাদা voice বা style-এ উপস্থাপন করা হয়।  
**Example:** A foreign phrase or a technical term.

---

## 3. Syntax

```html
<i>Italic Text</i>
```

---

## 4. The `<em>` Element

### English Explanation
The `<em>` element represents stress emphasis.

### বাংলা Explanation
`<em>` tag দিয়ে কোনো text-এর ওপর emphasis বা বিশেষ জোর দেওয়া হয়।

---

## 5. Syntax

```html
<em>Emphasized Text</em>
```

---

## 6. Example

```html
<p>
    This is <i>italic text</i>.
</p>

<p>
    You <em>must</em> complete this task.
</p>
```

---

## 7. `<i>` vs `<em>`

| `<i>` | `<em>` |
| :--- | :--- |
| Alternate voice or mood | Stress emphasis |
| Semantic distinction | Semantic emphasis |
| Often italic by default | Often italic by default |

---

## 8. Common Mistakes

- Thinking `<i>` and `<em>` have identical meaning.
- Using `<em>` only to make text italic.
- Using `<i>` for important instructions instead of `<strong>`.

---

## 9. Interview Questions

**Q1. What is the difference between `<i>` and `<em>`?**  
`<i>` represents alternate voice or mood; `<em>` represents stress emphasis.

**Q2. Which element should be used for emphasized text?**  
`<em>`.

---

## 10. Practice Problems

1. Create a sentence using `<i>`.
2. Emphasize an important word using `<em>`.
3. Explain their semantic differences.
