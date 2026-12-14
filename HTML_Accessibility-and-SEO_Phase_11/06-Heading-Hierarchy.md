# 06. Heading Hierarchy in HTML

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Learn how to organize webpage content using a logical heading structure.

## 📚 Table of Contents

- [1. What is Heading Hierarchy?](#1-what-is-heading-hierarchy)
- [2. HTML Heading Elements](#2-html-heading-elements)
- [3. Understanding Heading Levels](#3-understanding-heading-levels)
- [4. Why Heading Hierarchy Matters](#4-why-heading-hierarchy-matters)
- [5. Correct Heading Structure](#5-correct-heading-structure)
- [6. Incorrect Heading Structure](#6-incorrect-heading-structure)
- [7. Headings and Accessibility](#7-headings-and-accessibility)
- [8. Headings and SEO](#8-headings-and-seo)
- [9. Common Mistakes](#9-common-mistakes)
- [10. Best Practices](#10-best-practices)
- [11. Interview Questions](#11-interview-questions)
- [12. Practice Tasks](#12-practice-tasks)
- [✅ Final Checklist](#-final-checklist)

---

## 1. What is Heading Hierarchy?

Heading hierarchy means arranging headings in a logical order to organize webpage content.

HTML provides six heading elements:

- `<h1>`
- `<h2>`
- `<h3>`
- `<h4>`
- `<h5>`
- `<h6>`

They represent different levels of headings, from the highest level (`h1`) to the lowest (`h6`).

---

## 2. HTML Heading Elements

### Syntax

```html
<h1>Main Heading</h1>
<h2>Section Heading</h2>
<h3>Subsection Heading</h3>
<h4>Lower-Level Heading</h4>
<h5>Smaller-Level Heading</h5>
<h6>Lowest-Level Heading</h6>
```

---

## 3. Understanding Heading Levels

| Element | Purpose |
| :--- | :--- |
| `<h1>` | Main page heading |
| `<h2>` | Major section |
| `<h3>` | Subsection under `h2` |
| `<h4>` | Subsection under `h3` |
| `<h5>` | Subsection under `h4` |
| `<h6>` | Subsection under `h5` |

---

## 4. Why Heading Hierarchy Matters

A logical heading structure helps:

- Screen-reader users navigate page sections.
- Users understand the organization of content.
- Search engines interpret page structure.
- Developers maintain readable HTML.
- Visitors find information quickly.

---

## 5. Correct Heading Structure

```html
<main>
  <h1>JavaScript Learning Guide</h1>

  <section>
    <h2>JavaScript Fundamentals</h2>

    <h3>Variables</h3>
    <p>Learn about let, const, and var.</p>

    <h3>Data Types</h3>
    <p>Understand primitive and non-primitive types.</p>
  </section>

  <section>
    <h2>JavaScript Functions</h2>

    <h3>Function Declaration</h3>
    <p>Learn how to declare functions.</p>

    <h3>Arrow Functions</h3>
    <p>Learn modern function syntax.</p>
  </section>
</main>
```

The structure is logical:

- `h1` identifies the page.
- `h2` identifies major sections.
- `h3` identifies subsections within each section.

---

## 6. Incorrect Heading Structure

Avoid choosing heading levels only because of their default visual size.

```html
<h1>HTML Tutorial</h1>

<h4>Introduction</h4>

<h2>HTML Elements</h2>

<h5>Paragraphs</h5>
```

> This structure does not communicate a clear hierarchy. A heading level should reflect the content structure, not the font size you want.

---

## 7. Headings and Accessibility

Screen readers often provide ways to navigate a page by headings.

A meaningful heading structure allows users to:

- Jump between sections.
- Understand content organization.
- Find specific information.
- Navigate long pages efficiently.

> Do not use headings simply to make text look large or bold. For visual styling, use CSS.

---

## 8. Headings and SEO

Headings help search engines understand the organization and topics of a webpage.

Good heading practices include:

- Writing descriptive headings.
- Keeping headings relevant to the content.
- Using a logical structure.
- Avoiding keyword stuffing.
- Making the page's main topic clear.

> Heading elements alone do not guarantee higher search rankings.

---

## 9. Common Mistakes

| Mistake | Better Approach |
| :--- | :--- |
| Using headings only for font size | Use CSS for visual styling |
| Random heading levels | Follow logical hierarchy |
| Multiple unrelated main headings | Organize the page around its main topic |
| Empty headings | Write meaningful heading text |
| Keyword stuffing | Use natural descriptions |
| Skipping levels without reason | Maintain a meaningful structure |

---

## 10. Best Practices

1. Use headings to organize content.
2. Give the page a clear main heading.
3. Use `h2` for major sections.
4. Use lower levels for nested subsections.
5. Do not select headings based only on appearance.
6. Keep heading text descriptive.
7. Avoid empty headings.
8. Use CSS to control heading appearance.
9. Review the heading outline of long pages.

---

## 11. Interview Questions

**Q1. How many heading levels does HTML provide?**  
HTML provides six heading levels, from `h1` to `h6`.

**Q2. Which heading represents the highest level?**  
`<h1>`.

**Q3. Why is heading hierarchy important?**  
It improves content organization, accessibility, navigation, and helps search engines understand page structure.

**Q4. Should we use heading elements only to make text larger?**  
No. Use CSS for visual styling and heading elements for document structure.

**Q5. Is it always mandatory to have exactly one `h1`?**  
A clear main page heading is a strong practice. HTML does not impose a universal one-`h1` rule, but the page should have an understandable heading structure.

---

## 12. Practice Tasks

1. Create a webpage with one main heading.
2. Add three major sections using `h2`.
3. Add at least two subsections under each major section using `h3`.
4. Build a blog article with a logical heading structure.
5. Review an existing website's heading hierarchy.
6. Fix headings that are used only for visual styling.

---

## ✅ Final Checklist

- [ ] Understand heading hierarchy.
- [ ] Know all six heading elements.
- [ ] Understand the purpose of each heading level.
- [ ] Create a logical heading structure.
- [ ] Understand headings and accessibility.
- [ ] Understand headings and SEO.
- [ ] Identify common heading mistakes.
- [ ] Complete practice tasks.

**Next Topic:** Keyboard Navigation
