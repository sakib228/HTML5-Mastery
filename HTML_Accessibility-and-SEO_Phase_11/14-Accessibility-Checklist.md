# 14. HTML Accessibility Checklist

> **HTML5 Mastery — Phase 11: Accessibility & SEO**  
> Use this checklist to review the accessibility of your HTML webpages before publishing them.

## 📚 Table of Contents

- [1. What is an Accessibility Checklist?](#1-what-is-an-accessibility-checklist)
- [2. Document Structure](#2-document-structure)
- [3. Semantic HTML](#3-semantic-html)
- [4. Images and Graphics](#4-images-and-graphics)
- [5. Links and Navigation](#5-links-and-navigation)
- [6. Forms and Inputs](#6-forms-and-inputs)
- [7. Headings and Content](#7-headings-and-content)
- [8. Keyboard Accessibility](#8-keyboard-accessibility)
- [9. ARIA and Screen Readers](#9-aria-and-screen-readers)
- [10. Color and Visual Accessibility](#10-color-and-visual-accessibility)
- [11. SEO and Metadata](#11-seo-and-metadata)
- [12. HTML Validation](#12-html-validation)
- [13. Manual Testing](#13-manual-testing)
- [14. Final Project](#14-final-project)
- [Phase 11 Completion Checklist](#phase-11-completion-checklist)
- [Phase 11 — Final Learning Outcome](#phase-11--final-learning-outcome)

---

## 1. What is an Accessibility Checklist?

An **accessibility checklist** is a collection of items used to review whether a webpage is accessible and usable for people with different abilities.

It helps developers identify potential accessibility problems before publishing a website.

---

## 2. Document Structure

- [ ] Use `<!DOCTYPE html>`.
- [ ] Add the correct `lang` attribute to `<html>`.
- [ ] Include a meaningful `<title>`.
- [ ] Add the viewport meta tag.
- [ ] Use a logical document structure.
- [ ] Ensure the page has a clear main content area.
- [ ] Use semantic HTML elements where appropriate.

### Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Accessible Website</title>
</head>
<body>
  <main>
    <h1>Welcome</h1>
  </main>
</body>
</html>
```

---

## 3. Semantic HTML

- [ ] Use `<header>` for introductory content.
- [ ] Use `<nav>` for major navigation.
- [ ] Use `<main>` for primary page content.
- [ ] Use `<section>` for thematic sections.
- [ ] Use `<article>` for self-contained content.
- [ ] Use `<aside>` for complementary content.
- [ ] Use `<footer>` for footer information.
- [ ] Use `<button>` for actions.
- [ ] Use `<a>` for navigation.

---

## 4. Images and Graphics

- [ ] Add an `alt` attribute to every `<img>`.
- [ ] Use meaningful `alt` text for informative images.
- [ ] Use `alt=""` for decorative images.
- [ ] Describe the purpose of functional images.
- [ ] Avoid unnecessary descriptions.
- [ ] Do not use `alt` text for keyword stuffing.
- [ ] Provide captions when additional image context is needed.

### Example

```html
<img
  src="developer.jpg"
  alt="Developer working on a laptop">
```

### Decorative Image

```html
<img src="decoration.png" alt="">
```

---

## 5. Links and Navigation

- [ ] Use descriptive link text.
- [ ] Avoid vague text such as `"Click here"`.
- [ ] Ensure links have valid destinations.
- [ ] Use `<a>` for navigation.
- [ ] Use `<button>` for actions.
- [ ] Ensure links are keyboard accessible.
- [ ] Identify unexpected new-tab behavior when appropriate.
- [ ] Provide meaningful names for image links.

### Example

```html
<a href="tutorial.html">
  Read the HTML tutorial
</a>
```

---

## 6. Forms and Inputs

- [ ] Provide an accessible name for every form control.
- [ ] Associate labels with inputs.
- [ ] Match `for` and `id` values correctly.
- [ ] Do not use placeholders as the only labels.
- [ ] Use appropriate input types.
- [ ] Identify required fields clearly.
- [ ] Use `<fieldset>` and `<legend>` for related controls.
- [ ] Provide clear instructions.
- [ ] Display understandable error messages.
- [ ] Associate additional instructions using `aria-describedby` when appropriate.

### Example

```html
<label for="email">Email Address</label>

<input
  type="email"
  id="email"
  name="email"
  required>
```

---

## 7. Headings and Content

- [ ] Use meaningful headings.
- [ ] Create a logical heading hierarchy.
- [ ] Use `<h1>` for the main page heading where appropriate.
- [ ] Use `<h2>` for major sections.
- [ ] Use lower heading levels for subsections.
- [ ] Do not use headings only for visual styling.
- [ ] Avoid empty headings.
- [ ] Write clear and understandable content.

---

## 8. Keyboard Accessibility

- [ ] Navigate the website using `Tab`.
- [ ] Test reverse navigation using `Shift + Tab`.
- [ ] Activate links using `Enter`.
- [ ] Test buttons using `Enter` and `Space` as appropriate.
- [ ] Ensure all important controls can receive focus.
- [ ] Keep focus order logical.
- [ ] Maintain visible focus indicators.
- [ ] Avoid keyboard traps.
- [ ] Manage focus correctly in dialogs and modals.
- [ ] Avoid unnecessary positive `tabindex` values.

---

## 9. ARIA and Screen Readers

- [ ] Prefer semantic HTML over unnecessary ARIA.
- [ ] Use meaningful accessible names.
- [ ] Use `aria-label` when a suitable visible label is unavailable.
- [ ] Use `aria-labelledby` when another element provides the name.
- [ ] Use `aria-describedby` for additional descriptions.
- [ ] Keep `aria-expanded` synchronized with the interface.
- [ ] Use `aria-live` for appropriate dynamic announcements.
- [ ] Do not hide focusable content with `aria-hidden="true"`.
- [ ] Test complex interactive components with assistive technology.

---

## 10. Color and Visual Accessibility

- [ ] Do not rely only on color to communicate information.
- [ ] Provide sufficient text contrast.
- [ ] Make interactive elements visually identifiable.
- [ ] Keep focus indicators visible.
- [ ] Avoid tiny text.
- [ ] Ensure content can be zoomed.
- [ ] Check the layout at different screen sizes.
- [ ] Avoid unnecessary flashing content.

---

## 11. SEO and Metadata

- [ ] Write a unique page title.
- [ ] Add a relevant meta description.
- [ ] Use logical headings.
- [ ] Use descriptive link text.
- [ ] Add meaningful image `alt` text.
- [ ] Use semantic HTML.
- [ ] Add canonical URLs when appropriate.
- [ ] Add Open Graph metadata when useful.
- [ ] Check indexing directives carefully.

---

## 12. HTML Validation

- [ ] Validate the HTML document.
- [ ] Fix important markup errors.
- [ ] Check element nesting.
- [ ] Use unique IDs.
- [ ] Use valid attributes.
- [ ] Review warnings.
- [ ] Validate the document again after corrections.

**Validator:** **[https://validator.w3.org/nu/](https://validator.w3.org/nu/)**

---

## 13. Manual Testing

Automated tools can identify many issues, but they cannot detect every accessibility problem.

Perform manual testing:
- [ ] Navigate the page using only a keyboard.
- [ ] Check visible focus.
- [ ] Test forms.
- [ ] Review link descriptions.
- [ ] Inspect image alternative text.
- [ ] Check heading hierarchy.
- [ ] Review landmark navigation.
- [ ] Test with a screen reader when possible.
- [ ] Check mobile and desktop layouts.
- [ ] Ask users with different accessibility needs for feedback when possible.

---

## 14. Final Project

### Project: Accessible Personal Portfolio Website
Build a personal portfolio website using accessible HTML.

### Required Sections
1. Header
2. Navigation
3. About Me
4. Skills
5. Projects
6. Education
7. Contact Form
8. Footer

### Requirements
- [ ] Use semantic HTML5 elements.
- [ ] Add a meaningful page title.
- [ ] Add a meta description.
- [ ] Use a logical heading hierarchy.
- [ ] Add appropriate image `alt` text.
- [ ] Create descriptive navigation links.
- [ ] Use accessible form labels.
- [ ] Add helpful form instructions.
- [ ] Make the website keyboard accessible.
- [ ] Maintain visible focus indicators.
- [ ] Use ARIA only when necessary.
- [ ] Add Open Graph metadata.
- [ ] Validate HTML.
- [ ] Test accessibility manually.

### Suggested Folder Structure

```text
accessible-portfolio/
│
├── index.html
│
├── assets/
│   └── images/
│       ├── profile.jpg
│       └── portfolio-preview.jpg
│
└── README.md
```

---

## Phase 11 Completion Checklist

### Accessibility Fundamentals
- [ ] Understand web accessibility.
- [ ] Understand POUR principles.
- [ ] Understand semantic HTML.
- [ ] Understand alt text.
- [ ] Create accessible links.
- [ ] Create accessible forms.

### Navigation and Structure
- [ ] Understand heading hierarchy.
- [ ] Implement keyboard navigation.
- [ ] Understand ARIA.
- [ ] Use landmark elements.

### SEO and Validation
- [ ] Understand SEO-friendly HTML.
- [ ] Add meta descriptions.
- [ ] Add Open Graph metadata.
- [ ] Validate HTML.

### Final Practice
- [ ] Complete the accessibility checklist.
- [ ] Build an accessible portfolio.
- [ ] Test using a keyboard.
- [ ] Perform manual accessibility testing.
- [ ] Publish the project on GitHub.

---

## Phase 11 — Final Learning Outcome

After completing this phase, you should be able to:
1. Understand the fundamentals of web accessibility.
2. Build semantic and accessible HTML structures.
3. Create accessible images, links, and forms.
4. Support keyboard navigation.
5. Understand and use basic ARIA attributes.
6. Organize webpage landmarks.
7. Write SEO-friendly HTML.
8. Add metadata for search and social sharing.
9. Validate HTML documents.
10. Review a webpage using an accessibility checklist.

> **Congratulations!** You have completed **HTML Mastery — Phase 11: Accessibility & SEO**.
