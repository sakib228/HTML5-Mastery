# 07 — Character Encoding

- **Level:** Beginner

## 1. What is Character Encoding?

### English Explanation
Character encoding is a system that maps characters to numeric values so computers can store and process text. HTML documents commonly use **UTF-8** encoding.

### সহজ বাংলা Explanation
Computer মূলত number দিয়ে data store এবং process করে। Character encoding নির্ধারণ করে text-এর character-গুলো কীভাবে computer-এ represent হবে। `UTF-8` ব্যবহার করলে English, Bangla এবং আরও অনেক ভাষার character support পাওয়া যায়।

---

## 2. What is UTF-8?

**UTF-8** stands for **Unicode Transformation Format - 8-bit**. It is a Unicode encoding format and supports characters from many languages.

---

## 3. Syntax

```html
<meta charset="UTF-8">
```

---

## 4. Example

```html
<!DOCTYPE html>
<html lang="bn">

<head>
    <meta charset="UTF-8">
    <title>বাংলা ওয়েবসাইট</title>
</head>

<body>

    <h1>স্বাগতম</h1>

    <p>আমি HTML শিখছি।</p>

</body>

</html>
```

---

## 5. Why Use UTF-8?

- Supports English.
- Supports Bangla.
- Supports many international languages.
- Helps prevent text encoding problems (such as broken or garbled characters).
- Widely used across the web.

---

## 6. Common Mistakes

- Forgetting the `charset` declaration.
- Using an incorrect encoding.
- Saving files in a different encoding than expected.
- Placing the `charset` declaration too late in the document (it should be near the top of `<head>`).

---

## 7. Interview Questions

**Q1. What is character encoding?**  
A system for representing characters as numeric data.

**Q2. What is UTF-8?**  
A Unicode encoding format (Unicode Transformation Format - 8-bit).

**Q3. Why do we use UTF-8 in HTML?**  
To support text from many languages and avoid encoding problems.

---

## 8. Practice Problems

1. Create an HTML document with `UTF-8`.
2. Write English and Bangla text in the same page.
3. Explain why `UTF-8` is useful.
