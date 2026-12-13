# 📂 HTML Details and Summary Elements (`<details>` & `<summary>`)

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `13-Details-and-Summary.md`

---

## Table of Contents

1. [What are Details and Summary?](#1-what-are-details-and-summary)
2. [Why Do We Use Them?](#2-why-do-we-use-them)
3. [Syntax](#3-syntax)
4. [Open Attribute](#4-open-attribute)
5. [Multiple Details Example](#5-multiple-details-example)
6. [Important Notes](#6-important-notes)
7. [Real-Life Use Cases](#7-real-life-use-cases)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What are Details and Summary?

- **English:** `<details>` creates an expandable disclosure widget, while `<summary>` provides its visible heading.
- **বাংলা:** `<details>` ব্যবহার করে expandable content তৈরি করা যায়। আর `<summary>` সেই content-এর visible heading বা title হিসেবে কাজ করে।

---

## 2. Why Do We Use Them?

- Create FAQ sections.
- Hide and show additional information.
- Build expandable menus.
- Reduce unnecessary content on a page.

---

## 3. Syntax

```html
<details>
  <summary>What is HTML?</summary>

  <p>
    HTML stands for HyperText Markup Language.
  </p>
</details>
```

### Expected Behavior
Clicking the summary opens or closes the additional content.

---

## 4. Open Attribute

```html
<details open>
  <summary>About JavaScript</summary>

  <p>JavaScript adds behavior to webpages.</p>
</details>
```

The `open` attribute makes the content expanded initially.

---

## 5. Multiple Details Example

```html
<h2>Frequently Asked Questions</h2>

<details>
  <summary>What is HTML?</summary>
  <p>HTML creates webpage structure.</p>
</details>

<details>
  <summary>What is CSS?</summary>
  <p>CSS styles webpages.</p>
</details>

<details>
  <summary>What is JavaScript?</summary>
  <p>JavaScript adds webpage behavior.</p>
</details>
```

---

## 6. Important Notes

- `<summary>` should be the first child of `<details>`.
- The `open` attribute controls the initial expanded state.
- Basic expand/collapse behavior works without JavaScript.
- JavaScript can be used for more advanced interactions.

---

## 7. Real-Life Use Cases

- FAQ sections.
- Product descriptions.
- Documentation pages.
- Expandable settings.
- Help sections.

---

## 8. Common Mistakes

- Forgetting `<summary>`.
- Placing the summary in the wrong position.
- Using `<details>` when a modal dialog is required.
- Assuming JavaScript is necessary for basic toggling.

---

## 9. Interview Questions

1. What is the `<details>` element?
2. What is the purpose of `<summary>`?
3. What does the `open` attribute do?
4. Does `<details>` require JavaScript?
5. What is the difference between `<details>` and `<dialog>`?

---

## 10. Practice Problems

1. Create a simple FAQ.
2. Create three expandable sections.
3. Build a product information panel.
4. Create an expandable documentation section.
5. Build a complete FAQ webpage.
