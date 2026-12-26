# HTML5 Mastery — Phase 11: Accessibility & SEO
## 1. What is Web Accessibility?

---

## 📚 Table of Contents
- [01. What is Web Accessibility?](#01-what-is-web-accessibility)
- [02. Why is Accessibility Important?](#02-why-is-accessibility-important)
- [03. Who Benefits from Accessibility?](#03-who-benefits-from-accessibility)
- [04. The POUR Principles](#04-the-pour-principles)
- [05. Assistive Technologies](#05-assistive-technologies)
- [06. Accessibility in HTML](#06-accessibility-in-html)
- [07. Basic Code Example](#07-basic-code-example)
- [08. Common Mistakes](#08-common-mistakes)
- [09. Best Practices](#09-best-practices)
- [10. Interview Questions](#10-interview-questions)
- [11. Practice Problems](#11-practice-problems)
- [🔁 Quick Revision](#-quick-revision)

---

## 01. What is Web Accessibility?

### English Explanation
**Web Accessibility** is the practice of designing and developing websites so that people with different abilities can perceive, understand, navigate, and interact with web content.

It ensures that websites can be used by people with:
- Visual disabilities.
- Hearing disabilities.
- Motor disabilities.
- Cognitive disabilities.
- Temporary or situational limitations.

Accessibility is not just about adding special features. It is about building websites that work for as many people as possible.

### সহজ বাংলা Explanation
**Web Accessibility** মানে এমন website তৈরি করা, যেটা সব ধরনের মানুষ ব্যবহার করতে পারেন।

ধরো:
- কেউ দেখতে পান না, তাই screen reader ব্যবহার করেন।
- কেউ mouse ব্যবহার করতে পারেন না, তাই keyboard দিয়ে website চালান।
- কেউ video-এর sound শুনতে পারেন না, তাই captions প্রয়োজন হয়।
- কারও vision কম, তাই text zoom করার প্রয়োজন হয়।

তাই website এমনভাবে তৈরি করতে হবে, যেন বিভিন্ন ধরনের user সহজে content বুঝতে এবং website ব্যবহার করতে পারেন।

> **Definition:** Web Accessibility means making websites usable by people with different abilities and disabilities.

---

## 02. Why is Accessibility Important?

Accessibility is important because it:
1. Makes websites usable by more people.
2. Improves the user experience.
3. Supports keyboard and screen-reader users.
4. Makes content easier to understand.
5. Encourages better HTML structure.
6. Helps users with temporary limitations.
7. Improves usability across different devices and environments.

### Real-Life Example
ধরো, তুমি একটি online registration website তৈরি করেছ। কিন্তু:
- Input field-এর কোনো `label` নেই।
- Submit button keyboard দিয়ে ব্যবহার করা যায় না।
- Error message শুধু লাল color দিয়ে দেখানো হয়।

এখন কিছু user-এর জন্য form পূরণ করা কঠিন হয়ে যাবে। Accessibility practice করলে এই সমস্যাগুলো কমানো সম্ভব।

---

## 03. Who Benefits from Accessibility?

| User Type | Possible Challenge | Accessibility Solution |
| :--- | :--- | :--- |
| **Blind users** | Cannot see images or page layout | Screen reader support and semantic HTML |
| **Low-vision users** | Difficulty reading small text | Zoom support and sufficient contrast |
| **Deaf users** | Cannot hear audio | Captions and transcripts |
| **Motor disability users** | Difficulty using a mouse | Keyboard navigation |
| **Cognitive disability users** | Difficulty understanding complex content | Clear language and consistent layout |
| **Temporary injury users** | Cannot comfortably use a mouse | Keyboard-friendly controls |

---

## 04. The POUR Principles

**POUR** represents four important principles of web accessibility.

### 1. Perceivable
Information must be presented in ways users can perceive.

```html
<img
  src="student.jpg"
  alt="Student learning HTML on a laptop"
>
```
> এখানে image দেখা সম্ভব না হলেও screen reader `alt` text পড়ে image-এর অর্থ জানাতে পারে।

### 2. Operable
Users must be able to operate the website interface.

```html
<button type="button">
  Open Menu
</button>
```
> Native button keyboard দিয়েও operate করা যায়।

### 3. Understandable
Information and interface behavior should be understandable.

```html
<label for="email">Email Address</label>
<input
  type="email"
  id="email"
  name="email"
>
```
> এখানে user সহজেই বুঝতে পারবেন কোন information দিতে হবে।

### 4. Robust
Content should work reliably with different browsers and assistive technologies.

```html
<main>
  <h1>HTML Learning Website</h1>
  <p>Learn HTML step by step.</p>
</main>
```
> Semantic HTML browser এবং assistive technology-কে content-এর structure বুঝতে সাহায্য করে।

### POUR Summary

| Principle | Meaning | Example |
| :--- | :--- | :--- |
| **Perceivable** | Information can be perceived | Alt text |
| **Operable** | Interface can be operated | Keyboard support |
| **Understandable** | Content is clear | Proper labels |
| **Robust** | Works with different technologies | Semantic HTML |

---

## 05. Assistive Technologies

Assistive technologies help people interact with digital content.

### Common Examples

| Technology | Purpose |
| :--- | :--- |
| **Screen Reader** | Reads or interprets webpage content |
| **Screen Magnifier** | Enlarges screen content |
| **Speech Recognition** | Allows voice-based interaction |
| **Keyboard Navigation** | Operates websites without a mouse |
| **Captions** | Displays spoken dialogue and relevant audio information as text |

### Popular Screen Readers
- NVDA
- JAWS
- VoiceOver
- TalkBack

> **Important:** Different assistive technologies may behave differently. Testing with more than one method can reveal issues that a single tool misses.

---

## 06. Accessibility in HTML

HTML provides built-in features that help developers create accessible websites.

| HTML Feature | Accessibility Purpose |
| :--- | :--- |
| `<header>` | Identifies introductory content |
| `<nav>` | Identifies navigation |
| `<main>` | Identifies primary page content |
| `<button>` | Provides native button behavior |
| `<label>` | Gives a form control a label |
| `alt` | Provides image text alternatives |
| `<fieldset>` | Groups related form controls |
| `<legend>` | Names a form control group |
| `<audio>` / `<video>` | Supports multimedia content |
| `<track>` | Adds timed text such as captions |

### Example

```html
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Accessible Learning Website</title>
</head>

<body>

  <header>
    <h1>Learning Hub</h1>
  </header>

  <nav aria-label="Main navigation">
    <a href="/">Home</a>
    <a href="/courses.html">Courses</a>
  </nav>

  <main>
    <h2>Welcome to HTML Learning</h2>

    <img
      src="html-learning.jpg"
      alt="Student practicing HTML on a laptop"
    >

    <p>Learn HTML with practical examples.</p>

    <button type="button">Start Learning</button>
  </main>

  <footer>
    <p>Copyright 2026 Learning Hub.</p>
  </footer>

</body>
</html>
```

### Expected Output
A webpage containing:
- A page header.
- Main navigation links.
- A main content section.
- An image with alternative text.
- A native button.
- A footer.

---

## 07. Basic Code Example

### ❌ Poor Accessibility Example
```html
<div onclick="submitForm()">
  Submit
</div>
```
**Problems:**
- It is not a native button.
- It does not automatically provide button semantics.
- It does not automatically support expected keyboard behavior.
- Assistive technology may not identify it as a button.

### ✅ Better Example
```html
<button type="button" onclick="submitForm()">
  Submit
</button>
```
**Why is this better?**
- Native button semantics.
- Keyboard support from the browser.
- Clear interactive purpose.
- Better support for assistive technologies.

---

## 08. Common Mistakes

| Mistake | Why It Is a Problem |
| :--- | :--- |
| **Missing image alt text** | Screen reader users may miss image information |
| **No form labels** | Users may not understand input purpose |
| **Mouse-only interaction** | Keyboard users cannot operate controls |
| **Removing focus outline** | Keyboard users may lose focus visibility |
| **Using only color for errors** | Some users may not identify the meaning |
| **Incorrect semantic structure** | Assistive technologies may receive confusing information |
| **Unnecessary ARIA** | Can create incorrect or redundant accessibility information |

---

## 09. Best Practices

- Use semantic HTML elements.
- Add meaningful `alt` text to informative images.
- Use empty `alt` text (`alt=""`) for decorative images.
- Give every form control an accessible label.
- Use descriptive link text.
- Make interactive controls keyboard accessible.
- Keep focus indicators visible.
- Use logical heading levels (`h1` to `h6`).
- Provide captions for prerecorded video when needed.
- Use ARIA only when native HTML is insufficient.
- Test the website using a keyboard.
- Review accessibility with browser tools.

---

## 10. Interview Questions

### Basic Questions

**1. What is Web Accessibility?**  
Web Accessibility is the practice of making websites usable by people with different abilities.

**2. What does `a11y` mean?**  
The term `a11y` is a numeronym for accessibility. The number 11 represents the eleven letters between `"a"` and `"y"`.

**3. Why is Web Accessibility important?**  
It helps more people access and use website content, including people who use assistive technologies.

**4. What are the four POUR principles?**  
- Perceivable
- Operable
- Understandable
- Robust

**5. What is assistive technology?**  
Technology that helps people interact with digital content, such as screen readers and screen magnifiers.

### Advanced Questions

**6. Does accessibility benefit only people with disabilities?**  
No. It can also help people with temporary limitations or different browsing situations.

**7. What is the role of semantic HTML in accessibility?**  
Semantic HTML provides meaningful structure that browsers and assistive technologies can interpret.

**8. Is adding ARIA enough to make a website accessible?**  
No. Correct HTML, keyboard support, meaningful content, and proper interaction behavior are also required.

---

## 11. Practice Problems

### Practice 01 — Explain Accessibility
Write your own definition of Web Accessibility.

### Practice 02 — Identify Problems
Find at least five accessibility problems in a website you use regularly.

### Practice 03 — Build an Accessible Page
Create a webpage containing:
- Header
- Navigation
- Main content
- Image with `alt` text
- Accessible button
- Footer

### Practice 04 — POUR Examples
Write one real-life HTML example for each POUR principle.

### Practice 05 — Keyboard Test
Try using a website without touching your mouse. Observe:
- Can you reach all links?
- Can you activate all buttons?
- Can you see the focus indicator?
- Can you complete the main tasks?

---

## 🔁 Quick Revision

- **Web Accessibility** makes websites usable by people with different abilities.
- **a11y** is a short form of accessibility.
- **POUR** stands for *Perceivable, Operable, Understandable,* and *Robust*.
- **Screen readers** help users interpret webpage content.
- **Semantic HTML** improves structure and accessibility.
- **Native HTML controls** provide built-in semantics and keyboard behavior.
- Accessibility should be considered from the beginning of development.

> **Remember:** Accessibility is not an extra feature. It is an essential part of building a better web.
