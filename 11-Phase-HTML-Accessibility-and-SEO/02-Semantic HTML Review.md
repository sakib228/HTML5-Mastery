# 02. Semantic HTML Review

> **HTML5 Mastery — Phase 11: Accessibility & SEO**

## 📚 Table of Contents

- [01. What is Semantic HTML?](#01-what-is-semantic-html)
- [02. Semantic vs Non-Semantic HTML](#02-semantic-vs-non-semantic-html)
- [03. Important Semantic Elements](#03-important-semantic-elements)
- [04. Why Semantic HTML Matters](#04-why-semantic-html-matters)
- [05. Semantic HTML Page Structure](#05-semantic-html-page-structure)
- [06. Choosing the Correct Element](#06-choosing-the-correct-element)
- [07. Semantic HTML Best Practices](#07-semantic-html-best-practices)
- [08. Common Mistakes](#08-common-mistakes)
- [09. Interview Questions](#09-interview-questions)
- [10. Practice Problems](#10-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 01. What is Semantic HTML?

### English Explanation

Semantic HTML means using HTML elements that clearly describe the meaning and purpose of their content.

A semantic element tells browsers, developers, search engines, and assistive technologies what kind of content it represents.

Examples:

```html
<header>
  <h1>My Website</h1>
</header>

<nav>
  <a href="/">Home</a>
  <a href="/about.html">About</a>
</nav>

<main>
  <h2>Welcome</h2>
  <p>Learn HTML step by step.</p>
</main>

<footer>
  <p>Copyright 2026</p>
</footer>
```

Here:

- `<header>` represents introductory content.
- `<nav>` represents navigation links.
- `<main>` represents the main page content.
- `<footer>` represents footer content.

### সহজ বাংলা Explanation

Semantic HTML মানে এমন HTML element ব্যবহার করা, যেটার নাম দেখেই বোঝা যায় element-টি কী কাজ করছে।

যেমন:

- `<header>` = Header section
- `<nav>` = Navigation section
- `<main>` = Main content
- `<article>` = Independent content
- `<footer>` = Footer section

এতে code developer-এর কাছে সহজে বোঝা যায় এবং screen reader-ও webpage-এর structure বুঝতে পারে।

---

## 02. Semantic vs Non-Semantic HTML

HTML elements সাধারণভাবে semantic এবং non-semantic হিসেবে বোঝা যায়।

### Semantic Elements

Semantic elements তাদের content-এর purpose বোঝায়।

Examples:

```html
<header></header>

<nav></nav>

<main></main>

<section></section>

<article></article>

<aside></aside>

<footer></footer>
```

### Non-Semantic Elements

Non-semantic elements নিজেরা content-এর নির্দিষ্ট meaning প্রকাশ করে না।

Examples:

```html
<div></div>

<span></span>
```

এগুলো generic container হিসেবে ব্যবহৃত হয়।

### Comparison Table

| Semantic HTML | Non-Semantic HTML |
|---|---|
| `<header>` | `<div>` |
| `<nav>` | `<div>` |
| `<main>` | `<div>` |
| `<article>` | `<div>` |
| `<footer>` | `<div>` |
| `<section>` | `<div>` |

### Important Note

Non-semantic elements খারাপ নয়। যখন কোনো specific semantic element উপযুক্ত নয়, তখন `<div>` এবং `<span>` ব্যবহার করা যায়।

---

## 03. Important Semantic Elements

### 1. `<header>`

Represents introductory content for a page or section.

```html
<header>
  <h1>My Website</h1>
  <p>Welcome to my learning platform.</p>
</header>
```

### 2. `<nav>`

Represents a section containing major navigation links.

```html
<nav aria-label="Main navigation">
  <a href="/">Home</a>
  <a href="/about.html">About</a>
  <a href="/contact.html">Contact</a>
</nav>
```

### 3. `<main>`

Represents the primary content of the document.

```html
<main>
  <h1>HTML Learning</h1>
  <p>Start learning HTML today.</p>
</main>
```

A page should generally have one main landmark.

### 4. `<section>`

Represents a thematic grouping of content, usually with a heading.

```html
<section>
  <h2>HTML Topics</h2>
  <p>Learn HTML elements and attributes.</p>
</section>
```

### 5. `<article>`

Represents self-contained content that could make sense independently.

```html
<article>
  <h2>What is HTML?</h2>
  <p>HTML is the standard markup language for web pages.</p>
</article>
```

### 6. `<aside>`

Represents content that is indirectly related to the surrounding content.

```html
<aside>
  <h2>Related Resources</h2>
  <a href="/resources.html">Explore Resources</a>
</aside>
```

### 7. `<footer>`

Represents footer content for a page or section.

```html
<footer>
  <p>&copy; 2026 My Website</p>
</footer>
```

### Quick Comparison

| Element | Purpose |
|---|---|
| `<header>` | Introductory content |
| `<nav>` | Navigation links |
| `<main>` | Primary page content |
| `<section>` | Thematic grouping |
| `<article>` | Self-contained content |
| `<aside>` | Complementary content |
| `<footer>` | Footer information |

---

## 04. Why Semantic HTML Matters

Semantic HTML is important for several reasons.

### 1. Accessibility

Screen readers can understand the structure and meaning of semantic elements.

### 2. SEO

Semantic structure can help search engines interpret page content.

However, semantic HTML alone does not guarantee better search rankings.

### 3. Readability

Developers can understand code more easily.

### 4. Maintainability

Structured HTML is easier to update and maintain.

### 5. Consistency

Using elements according to their purpose makes the project more organized.

---

## 05. Semantic HTML Page Structure

### Complete Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <title>Semantic HTML Example</title>
</head>

<body>

  <!-- Website Header -->
  <header>
    <h1>Learning Hub</h1>

    <p>Learn Web Development Step by Step</p>
  </header>

  <!-- Main Navigation -->
  <nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/courses.html">Courses</a>
    <a href="/about.html">About</a>
    <a href="/contact.html">Contact</a>
  </nav>

  <!-- Main Content -->
  <main>

    <!-- HTML Section -->
    <section>
      <h2>HTML Learning</h2>

      <article>
        <h3>Introduction to HTML</h3>

        <p>
          HTML is the standard markup language
          for creating web pages.
        </p>
      </article>

      <article>
        <h3>HTML Elements</h3>

        <p>
          HTML elements define the structure
          and content of a webpage.
        </p>
      </article>
    </section>

    <!-- Complementary Content -->
    <aside>
      <h2>Related Resources</h2>

      <a href="/resources.html">
        Explore Learning Resources
      </a>
    </aside>

  </main>

  <!-- Website Footer -->
  <footer>
    <p>&copy; 2026 Learning Hub</p>
  </footer>

</body>
</html>
```

### Expected Output

A structured webpage containing:

1. Website header.
2. Navigation links.
3. Main learning content.
4. Two article sections.
5. Related resources area.
6. Footer information.

### Code Explanation

| Element | Explanation |
|---|---|
| `<header>` | Contains the website title and introduction |
| `<nav>` | Contains primary navigation links |
| `<main>` | Wraps the main content |
| `<section>` | Groups related HTML learning content |
| `<article>` | Contains independent learning topics |
| `<aside>` | Displays related resources |
| `<footer>` | Displays copyright information |

---

## 06. Choosing the Correct Element

Choosing the correct HTML element is an important part of semantic development.

### Link vs Button

Use `<a>` when the user needs to navigate to another location.

```html
<a href="/about.html">About Us</a>
```

Use `<button>` when the user needs to perform an action.

```html
<button type="button">
  Open Menu
</button>
```

### Section vs Article

| `<section>` | `<article>` |
|---|---|
| Groups related content | Represents self-contained content |
| Usually has a heading | Usually has a heading |
| Part of a larger page structure | Can make sense independently |
| Used for thematic grouping | Used for reusable or independent content |

### Div vs Section

Use `<div>` when you only need a generic container.

```html
<div class="card">
  <p>HTML Learning Card</p>
</div>
```

Use `<section>` when the content represents a thematic section.

```html
<section>
  <h2>HTML Fundamentals</h2>
  <p>Learn the basic concepts of HTML.</p>
</section>
```

---

## 07. Semantic HTML Best Practices

- Use `<header>` for introductory content.
- Use `<nav>` for major navigation areas.
- Use `<main>` for primary page content.
- Use `<article>` for self-contained content.
- Use `<section>` for thematic grouping.
- Use `<aside>` for complementary content.
- Use `<footer>` for footer information.
- Give navigation landmarks distinct labels when there are multiple navigation regions.
- Use headings to describe the content that follows.
- Use `<a>` for navigation.
- Use `<button>` for actions.
- Use `<div>` and `<span>` when generic containers are appropriate.

---

## 08. Common Mistakes

### Mistake 01 — Using Only Div Elements

Incorrect:

```html
<div class="header">
  <h1>My Website</h1>
</div>

<div class="navigation">
  <a href="/">Home</a>
</div>
```

Better:

```html
<header>
  <h1>My Website</h1>
</header>

<nav aria-label="Main navigation">
  <a href="/">Home</a>
</nav>
```

### Mistake 02 — Using Section Without a Heading

Not every section absolutely requires a heading, but a thematic section will usually be clearer with one.

```html
<section>
  <h2>Our Courses</h2>
  <p>Explore our web development courses.</p>
</section>
```

### Mistake 03 — Using Div as a Button

Incorrect:

```html
<div onclick="saveData()">
  Save
</div>
```

Better:

```html
<button type="button" onclick="saveData()">
  Save
</button>
```

### Mistake 04 — Using Heading Tags Only for Styling

Incorrect:

```html
<h2>Make This Text Big</h2>
```

If the content is not a heading, use an appropriate element and style it with CSS.

---

## 09. Interview Questions

### Basic Questions

**1. What is Semantic HTML?**

Semantic HTML means using elements that describe the meaning and purpose of their content.

**2. What are semantic elements?**

Elements such as `<header>`, `<nav>`, `<main>`, `<article>`, and `<footer>`.

**3. What are non-semantic elements?**

Elements such as `<div>` and `<span>` that do not describe a specific content role by themselves.

**4. What is the purpose of the `<main>` element?**

It identifies the primary content of a webpage.

**5. What is the purpose of the `<nav>` element?**

It identifies a section containing major navigation links.

### Advanced Questions

**6. What is the difference between `<article>` and `<section>`?**

`<article>` represents self-contained content, while `<section>` groups content by a common theme.

**7. Why is semantic HTML important for accessibility?**

It provides meaningful structure that assistive technologies can interpret.

**8. Does semantic HTML guarantee better SEO rankings?**

No. It helps search engines understand structure, but rankings depend on many factors.

**9. When should you use `<div>`?**

When a generic container is needed and no specific semantic element is appropriate.

**10. What is the difference between `<a>` and `<button>`?**

`<a>` is for navigation, while `<button>` is for actions.

---

## 10. Practice Problems

### Practice 01 — Semantic Page Layout

Create a webpage using:

- `<header>`
- `<nav>`
- `<main>`
- `<section>`
- `<article>`
- `<aside>`
- `<footer>`

### Practice 02 — Blog Article

Create a blog page with:

- Blog title.
- Author information.
- Article heading.
- Article paragraphs.
- Related content.
- Footer information.

Use appropriate semantic elements.

### Practice 03 — Navigation Menu

Create a navigation menu with:

- Home
- About
- Services
- Blog
- Contact

Use `<nav>` and meaningful anchor text.

### Practice 04 — Semantic vs Non-Semantic

Write five examples of semantic HTML and five examples of non-semantic HTML.

### Practice 05 — Fix Incorrect HTML

Find and fix semantic mistakes in one of your previous HTML projects.

---

## 🔁 Quick Revision

- Semantic HTML describes the meaning of content.
- `<header>` represents introductory content.
- `<nav>` represents navigation.
- `<main>` represents primary page content.
- `<section>` groups thematic content.
- `<article>` represents self-contained content.
- `<aside>` represents complementary content.
- `<footer>` represents footer content.
- `<div>` and `<span>` are generic containers.
- Use `<a>` for navigation and `<button>` for actions.

> **Remember:** Write HTML according to the meaning of the content, not only how you want it to look.
