# 03. Alt Text in HTML

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how to write meaningful alternative text for images to improve accessibility and user experience.

---

## 📚 Table of Contents

- [1. What is Alt Text?](#1-what-is-alt-text)
- [2. Why is Alt Text Important?](#2-why-is-alt-text-important)
- [3. The HTML alt Attribute](#3-the-html-alt-attribute)
- [4. Types of Images](#4-types-of-images)
- [5. How to Write Good Alt Text](#5-how-to-write-good-alt-text)
- [6. Decorative Images](#6-decorative-images)
- [7. Functional Images](#7-functional-images)
- [8. Common Mistakes](#8-common-mistakes)
- [9. Best Practices](#9-best-practices)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Tasks](#11-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What is Alt Text?

**Alt Text** means **Alternative Text**. It is a text description added to an HTML image using the `alt` attribute.

It helps users understand the meaning or purpose of an image when they cannot see it. Screen readers can announce alternative text to visually impaired users.

---

## 2. Why is Alt Text Important?

Alt text is important because it:
- Makes images understandable to screen-reader users.
- Improves website accessibility.
- Provides information when an image cannot load.
- Helps search engines understand image content.
- Improves the overall user experience.

---

## 3. The HTML alt Attribute

### Syntax

```html
<img src="image.jpg" alt="Description of the image">
```

### Example

```html
<img
  src="developer.jpg"
  alt="A developer working on a laptop"
>
```

### Explanation
- `<img>` displays an image.
- `src` specifies the image location.
- `alt` provides alternative text.

---

## 4. Types of Images

Images generally fall into three accessibility categories.

### 4.1 Informative Images
These images communicate meaningful information.

```html
<img
  src="team-meeting.jpg"
  alt="Five team members discussing a project"
>
```

### 4.2 Decorative Images
These images are only used for visual decoration and do not communicate important information.

```html
<img src="decoration.png" alt="">
```

> An empty `alt` attribute tells screen readers to ignore the decorative image.

### 4.3 Functional Images
These images perform an action or work as a control.

```html
<a href="/home">
  <img src="home-icon.png" alt="Go to homepage">
</a>
```

> The alternative text should explain the action or destination.

---

## 5. How to Write Good Alt Text

Good alt text should be:
- Short and meaningful.
- Specific to the image's purpose.
- Written in simple language.
- Focused on relevant information.
- Free from unnecessary descriptions.

### Example

❌ **Bad:**
```html
<img src="dog.jpg" alt="Image">
```

✅ **Better:**
```html
<img src="dog.jpg" alt="A brown dog running in a park">
```

---

## 6. Decorative Images

If an image does not provide meaningful information, use an empty `alt` attribute.

```html
<img src="background-pattern.png" alt="">
```

> **Note:** Do not omit the `alt` attribute just because an image is decorative.

---

## 7. Functional Images

When an image acts as a button or link, describe its function.

```html
<a href="/search">
  <img src="search-icon.png" alt="Search">
</a>
```

> If the image is accompanied by visible text that already provides the same accessible name, the image may use `alt=""` to avoid repetition.

---

## 8. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Using `alt="image"` | Describe the meaningful content |
| Leaving informative images without `alt` | Provide useful alternative text |
| Adding long unnecessary descriptions | Keep descriptions concise |
| Repeating nearby text unnecessarily | Avoid duplicate announcements |
| Using alt text for decorative images | Use `alt=""` |
| Describing appearance instead of purpose | Focus on the image's context |

---

## 9. Best Practices

1. Always include an `alt` attribute on meaningful `<img>` elements.
2. Use `alt=""` for decorative images.
3. Describe the purpose of functional images.
4. Avoid keyword stuffing for SEO.
5. Do not start every description with `"Image of"` or `"Picture of"`.
6. Consider the surrounding content before writing alt text.
7. Do not use alt text as a replacement for captions or nearby explanations when more information is needed.

---

## 10. Interview Questions

**Q1. What is alt text?**  
Alt text is alternative text that describes an image for users who cannot see it.

**Q2. Which HTML attribute is used for alternative text?**  
The `alt` attribute.

**Q3. Why is alt text important?**  
It improves accessibility and helps screen-reader users understand meaningful images.

**Q4. What does `alt=""` mean?**  
It indicates that the image is decorative and should generally be ignored by screen readers.

**Q5. Should every image have descriptive alt text?**  
No. Informative and functional images need meaningful alternative text, while decorative images generally need an empty `alt` attribute.

---

## 11. Practice Tasks

1. Add an image with meaningful `alt` text.
2. Add a decorative image using `alt=""`.
3. Create a linked image with functional `alt` text.
4. Review an existing webpage and identify images with missing or poor `alt` text.
5. Write appropriate `alt` text for a product image, profile photo, and infographic.

---

## ✅ Final Checklist

- [ ] Understand the meaning of alt text.
- [ ] Know the purpose of the `alt` attribute.
- [ ] Understand informative images.
- [ ] Understand decorative images.
- [ ] Understand functional images.
- [ ] Write meaningful alternative text.
- [ ] Identify common alt-text mistakes.
- [ ] Complete all practice tasks.

**Next Topic:** Accessible Links
