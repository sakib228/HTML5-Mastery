# 06 — Email Links

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What are Email Links?](#1-what-are-email-links)
2. [Why do we use Email Links?](#2-why-do-we-use-email-links)
3. [Syntax](#3-syntax)
4. [Basic Example](#4-basic-example)
5. [Email with Subject](#5-email-with-subject)
6. [Email with Body](#6-email-with-body)
7. [Real-world Example](#7-real-world-example)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What are Email Links?

### English Explanation
Email links use the `mailto:` URL scheme to open the user's default email application and prepare an email.

### সহজ বাংলা Explanation
HTML-এ `mailto:` ব্যবহার করে email link তৈরি করা হয়। এতে click করলে user's default email application খুলতে পারে।

---

## 2. Why do we use Email Links?

- Contact information
- Customer support
- Business communication
- Portfolio contact sections
- Feedback systems

---

## 3. Syntax

```html
<a href="mailto:email@example.com">
    Send Email
</a>
```

---

## 4. Basic Example

```html
<a href="mailto:hello@example.com">
    Contact Me
</a>
```

---

## 5. Email with Subject

```html
<a href="mailto:hello@example.com?subject=Project%20Discussion">
    Send Project Email
</a>
```

`%20` represents a space in a URL.

---

## 6. Email with Body

```html
<a href="mailto:hello@example.com?subject=Hello&body=I%20want%20to%20contact%20you">
    Send Message
</a>
```

---

## 7. Real-world Example

```html
<section>
    <h2>Contact Us</h2>

    <p>
        Have any questions?
        Send us an email.
    </p>

    <a href="mailto:support@example.com">
        Email Support
    </a>
</section>
```

---

## 8. Common Mistakes

1. Forgetting `mailto:`.
2. Writing an invalid email address.
3. Forgetting URL encoding for spaces.
4. Expecting email links to send messages automatically.

> **Note:** An email link prepares an email; the user usually needs to send it manually.

---

## 9. Interview Questions

**Q1. How do you create an email link?**  
**Answer:** Use the `mailto:` URL scheme inside the `href` attribute.

**Q2. What does `mailto` do?**  
**Answer:** It opens an email application with the specified recipient.

**Q3. Can we add a subject to an email link?**  
**Answer:** Yes, using the `subject` query parameter.

**Q4. Does clicking a `mailto` link automatically send an email?**  
**Answer:** No.

---

## 10. Practice Problems

1. Create an email link.
2. Add a subject to an email.
3. Add a message body.
4. Create a contact section using email links.

---

**Previous Topic:** `05 — External Links`  
**Next Topic:** `07 — Phone Links`
