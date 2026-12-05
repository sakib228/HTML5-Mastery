# 07 — Phone Links

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What are Phone Links?](#1-what-are-phone-links)
2. [Why do we use Phone Links?](#2-why-do-we-use-phone-links)
3. [Syntax](#3-syntax)
4. [Basic Example](#4-basic-example)
5. [Real-world Example](#5-real-world-example)
6. [Common Mistakes](#6-common-mistakes)
7. [Interview Questions](#7-interview-questions)
8. [Practice Problems](#8-practice-problems)

---

## 1. What are Phone Links?

### English Explanation
Phone links use the `tel:` URL scheme to create clickable telephone numbers.

### সহজ বাংলা Explanation
HTML-এ `tel:` ব্যবহার করে clickable phone number তৈরি করা যায়। Mobile device-এ click করলে calling application খুলতে পারে।

---

## 2. Why do we use Phone Links?

- Contact pages
- Customer support
- Business websites
- Mobile-friendly websites
- Emergency contact information

---

## 3. Syntax

```html
<a href="tel:+8801700000000">
    Call Us
</a>
```

---

## 4. Basic Example

```html
<h2>Contact Number</h2>

<a href="tel:+8801700000000">
    +8801700000000
</a>
```

---

## 5. Real-world Example

```html
<footer>
    <h2>Customer Support</h2>

    <p>Call us for assistance:</p>

    <a href="tel:+8801700000000">
        Call Customer Support
    </a>
</footer>
```

---

## 6. Common Mistakes

1. Forgetting `tel:`.
2. Writing an incorrect phone number.
3. Using spaces or formatting inconsistently in the URL.
4. Expecting every desktop browser to make calls.

---

## 7. Interview Questions

**Q1. How do you create a phone link?**  
**Answer:** Use `tel:` inside the anchor element's `href` attribute.

**Q2. Does `tel` work on every device?**  
**Answer:** It depends on the device and installed calling applications.

**Q3. Why are phone links useful?**  
**Answer:** They make phone numbers easier to use on mobile devices.

---

## 8. Practice Problems

1. Create a clickable phone number.
2. Add a customer support phone link.
3. Create a contact page with email and phone links.
4. Build a mobile-friendly contact section.

---

**Previous Topic:** `06 — Email Links`  
**Next Topic:** `08 — Target Attribute`
