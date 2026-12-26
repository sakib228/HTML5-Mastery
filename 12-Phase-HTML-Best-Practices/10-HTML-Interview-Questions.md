# 🎤 HTML Interview Questions & Answers

> **HTML5 Mastery — Phase 12: HTML Best Practices**  
> Prepare for frontend and HTML interviews with clear answers, code examples, bilingual notes, and structured revision questions.

## 📚 Table of Contents

- [1. HTML Fundamentals](#1-html-fundamentals)
- [2. HTML Structure](#2-html-structure)
- [3. Semantic HTML](#3-semantic-html)
- [4. HTML Attributes](#4-html-attributes)
- [5. Performance](#5-performance)
- [6. SEO](#6-seo)
- [7. Accessibility](#7-accessibility)
- [8. Validation and Best Practices](#8-validation-and-best-practices)
- [9. Practical Coding Questions](#9-practical-coding-questions)
- [10. Final Preparation](#10-final-preparation)
- [🔁 Quick Revision](#-quick-revision)

---

## 1. HTML Fundamentals

### Q1. What is HTML?
**Answer:**  
HTML stands for **HyperText Markup Language**. It is the standard markup language used to structure content on webpages.

**বাংলা:** HTML দিয়ে webpage-এর heading, paragraph, image, link, form ইত্যাদির structure তৈরি করা হয়।

### Q2. Is HTML a programming language?
**Answer:**  
No. HTML is a **markup language**, not a programming language. It describes the structure and meaning of web content.

### Q3. What is HTML5?
**Answer:**  
HTML5 commonly refers to the modern generation of HTML features and markup. HTML is now maintained as a **Living Standard** rather than as a fixed numbered version.

### Q4. What is the purpose of `<!DOCTYPE html>`?
**Answer:**  
It tells the browser to use **standards mode** for the document.

### Q5. What is the difference between an HTML element and an HTML tag?
**Answer:**  
A **tag** is the markup such as `<p>` or `</p>`. An **element** generally consists of its start tag, content, and end tag, or is a void element.

### Q6. What are void elements?
**Answer:**  
Void elements cannot contain child content and do not have closing tags.

**Examples:** `<img>`, `<br>`, `<hr>`, `<input>`, and `<meta>`.

---

## 2. HTML Structure

### Q7. What is proper HTML nesting?
**Answer:**  
Proper nesting means placing elements inside permitted parent elements and closing nested elements in the correct order.

### Q8. What is the difference between parent and child elements?
**Answer:**  
A **parent** contains another element. A **child** is directly nested inside its parent.

### Q9. What is the purpose of the `<head>` element?
**Answer:**  
It contains document metadata, title, linked resources, and other information that is not the main visible page content.

### Q10. What is the purpose of the `<body>` element?
**Answer:**  
It contains the document's main visible content and interactive elements.

### Q11. Why is the `lang` attribute important?
**Answer:**  
It identifies the language of the document or element content and helps assistive technologies and other tools interpret it correctly.

```html
<html lang="en">
```

### Q12. Why should we use proper indentation?
**Answer:**  
Indentation improves readability and helps developers understand element relationships and nesting.

---

## 3. Semantic HTML

### Q13. What is semantic HTML?
**Answer:**  
Semantic HTML means using elements that describe the meaning and purpose of their content.

### Q14. What is the difference between `<div>` and `<section>`?
**Answer:**  
`<div>` is a generic container without built-in semantic meaning. `<section>` represents a thematic grouping of content.

### Q15. What is the difference between `<article>` and `<section>`?
**Answer:**  
`<article>` represents self-contained content. `<section>` groups content around a common theme.

### Q16. What is the purpose of `<main>`?
**Answer:**  
It identifies the primary content of the document.

### Q17. Can a webpage have multiple `<header>` elements?
**Answer:**  
Yes. A page can have a document header and headers inside sections or articles. The context determines their purpose.

### Q18. Why is semantic HTML important?
**Answer:**  
It makes content structure more meaningful for developers, browsers, search engines, and assistive technologies.

---

## 4. HTML Attributes

### Q19. What is the purpose of the `alt` attribute?
**Answer:**  
It provides alternative text for an image when the image cannot be perceived or displayed. The text should reflect the image's purpose in context.

### Q20. What is the difference between `id` and `class`?
**Answer:**  
An `id` identifies a unique element within a document. A `class` can be shared by multiple elements.

### Q21. Why should IDs be unique?
**Answer:**  
Unique IDs help ensure predictable element targeting, labels, fragment links, and scripting behavior.

### Q22. What is the purpose of the `loading` attribute?
**Answer:**  
It provides a loading hint for resources such as images and iframes. Common values include `lazy`, `eager`, and `auto`.

---

## 5. Performance

### Q23. What is HTML performance optimization?
**Answer:**  
It means structuring the document and managing its resources efficiently so the page can load and render effectively.

### Q24. What is lazy loading?
**Answer:**  
Lazy loading delays loading a resource until it is closer to being needed.

### Q25. What is the difference between `async` and `defer`?
**Answer:**  
Both download external classic scripts without blocking HTML parsing during the download.
- **`async`:** Executes as soon as the script is ready; execution order is not guaranteed.
- **`defer`:** Executes after HTML parsing finishes, before `DOMContentLoaded`, in document order for deferred classic scripts.

### Q26. Why should image dimensions be specified?
**Answer:**  
They help the browser reserve layout space and reduce unexpected layout shifts.

### Q27. Should every image use lazy loading?
**Answer:**  
No. Important above-the-fold images, especially the likely LCP image, should generally not be lazy-loaded.

---

## 6. SEO

### Q28. What is SEO?
**Answer:**  
SEO stands for **Search Engine Optimization**. It involves improving a website so search engines can discover and understand its content.

### Q29. What is the purpose of the `<title>` element?
**Answer:**  
It defines the document title, which can appear in browser tabs and may be used in search result titles.

### Q30. What is a meta description?
**Answer:**  
It is a short summary of a webpage that search engines may use as a search-result snippet.

### Q31. Does semantic HTML guarantee better ranking?
**Answer:**  
No. Semantic HTML helps describe content structure, but search ranking depends on many factors.

### Q32. What is structured data?
**Answer:**  
Structured data is machine-readable information that describes page content. **JSON-LD** is one common format.

---

## 7. Accessibility

### Q33. What is web accessibility?
**Answer:**  
Web accessibility means designing websites so people with different abilities can perceive, understand, navigate, and interact with them.

### Q34. What does POUR stand for?
**Answer:**  
- **P**erceivable
- **O**perable
- **U**nderstandable
- **R**obust

### Q35. What is ARIA?
**Answer:**  
ARIA stands for **Accessible Rich Internet Applications**. It provides accessibility semantics for interfaces when native HTML alone is not sufficient.

### Q36. Why should native HTML be preferred over unnecessary ARIA?
**Answer:**  
Native elements already provide built-in semantics and interaction behavior. ARIA does not automatically add keyboard behavior.

### Q37. Why are form labels important?
**Answer:**  
Labels provide accessible names and help users understand what information a form control requires.

### Q38. What is keyboard accessibility?
**Answer:**  
It means users can navigate and operate the interface using a keyboard without being forced to use a mouse.

---

## 8. Validation and Best Practices

### Q39. What is valid HTML?
**Answer:**  
Valid HTML follows the HTML standard's syntax and content-model requirements.

### Q40. What is HTML validation?
**Answer:**  
HTML validation checks markup against HTML standards and reports detected errors and warnings.

### Q41. Which tool can validate HTML?
**Answer:**  
The **W3C Nu HTML Checker** is a commonly used HTML validation tool.

**Website:** **[https://validator.w3.org/nu/](https://validator.w3.org/nu/)**

### Q42. Does valid HTML guarantee accessibility?
**Answer:**  
No. Validity and accessibility are different quality checks. A valid page can still have accessibility problems.

### Q43. What are deprecated HTML elements?
**Answer:**  
These are outdated elements that modern web development should generally avoid. Developers should use current HTML elements and CSS alternatives.

### Q44. What is maintainable HTML?
**Answer:**  
Maintainable HTML is organized, readable, consistent, and easy to update or extend.

---

## 9. Practical Coding Questions

### Q45. Create a basic semantic HTML page.
**Answer:**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
  </head>

  <body>
    <header>
      <h1>My Website</h1>
    </header>

    <main>
      <section>
        <h2>About</h2>
        <p>Welcome to my website.</p>
      </section>
    </main>

    <footer>
      <p>&copy; 2026 My Website</p>
    </footer>
  </body>
</html>
```

### Q46. Create an accessible image.
**Answer:**

```html
<img
  src="student.jpg"
  alt="A student studying HTML on a laptop"
  width="600"
  height="400"
>
```

### Q47. Create a labeled email input.
**Answer:**

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
  required
>
```

### Q48. Create a lazy-loaded image.
**Answer:**

```html
<img
  src="gallery.webp"
  alt="A green forest landscape"
  width="800"
  height="600"
  loading="lazy"
>
```

### Q49. Add a meta description.
**Answer:**

```html
<meta
  name="description"
  content="Learn professional HTML with practical examples and exercises."
>
```

### Q50. Create a meaningful navigation link.
**Answer:**

```html
<a href="/html-guide.html">Read the HTML learning guide</a>
```

---

## 10. Final Preparation

### Beginner-Level Questions
- What is HTML?
- What is an HTML element?
- What is an attribute?
- What is a void element?
- What is the purpose of `DOCTYPE`?
- What is proper nesting?

### Intermediate-Level Questions
- What is semantic HTML?
- What is the difference between `<section>` and `<article>`?
- What is lazy loading?
- What is the difference between `async` and `defer`?
- What is a meta description?
- What is HTML validation?

### Professional-Level Questions
- How do you improve HTML performance?
- How do you make a form accessible?
- How do you review HTML quality?
- What are the POUR principles?
- When should you use ARIA?
- How do you identify and fix invalid HTML?
- How do you make an HTML page SEO-friendly?

---

## 🔁 Quick Revision

- Learn concepts, not only definitions.
- Practice writing code without copying.
- Explain why you choose an element.
- Validate your practical projects.
- Test keyboard and accessibility behavior.
- Review performance and SEO separately.
