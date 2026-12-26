# 09 — Subscript and Superscript

- **Level:** Beginner

## 1. Introduction

HTML provides two elements:
- `<sub>`
- `<sup>`

They display text below or above the normal text baseline.

---

## 2. Subscript Element

### English Explanation
The `<sub>` element represents subscript text.

### বাংলা Explanation
`<sub>` tag দিয়ে কোনো text-কে baseline-এর নিচে দেখানো হয়।  
**Example:** Chemical formulas.

---

## 3. Syntax

```html
H<sub>2</sub>O
```

---

## 4. Superscript Element

### English Explanation
The `<sup>` element represents superscript text.

### বাংলা Explanation
`<sup>` tag দিয়ে কোনো text-কে baseline-এর উপরে দেখানো হয়।  
**Example:** Mathematical powers.

---

## 5. Syntax

```html
x<sup>2</sup>
```

---

## 6. Complete Example

```html
<h2>Chemistry</h2>

<p>Water Formula: H<sub>2</sub>O</p>

<p>Carbon Dioxide: CO<sub>2</sub></p>

<h2>Mathematics</h2>

<p>x<sup>2</sup> + y<sup>2</sup></p>

<p>10<sup>3</sup> = 1000</p>
```

---

## 7. Difference

| `<sub>` | `<sup>` |
| :--- | :--- |
| Below baseline | Above baseline |
| Chemical formulas | Mathematical powers |
| Subscript | Superscript |

---

## 8. Common Mistakes

- Using `<sub>` instead of `<sup>`.
- Using `<sup>` instead of `<sub>`.
- Using these elements only for decorative positioning.

---

## 9. Interview Questions

**Q1. What is subscript?**  
Text displayed below the baseline.

**Q2. What is superscript?**  
Text displayed above the baseline.

**Q3. Which tag is used for chemical formulas?**  
`<sub>` is commonly used.

---

## 10. Practice Problems

1. Write `H2O` using subscript.
2. Write `CO2` using subscript.
3. Write `x²` using superscript.
4. Write `2³` using superscript.
