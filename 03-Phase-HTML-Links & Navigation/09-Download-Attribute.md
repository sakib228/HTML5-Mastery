# 09 — `download` Attribute

- **Level:** Beginner
- **Phase:** 03 — Links & Navigation

## 📑 Table of Contents

1. [What is the Download Attribute?](#1-what-is-the-download-attribute)
2. [Why do we use Download?](#2-why-do-we-use-download)
3. [Syntax](#3-syntax)
4. [Basic Example](#4-basic-example)
5. [Rename Downloaded Files](#5-rename-downloaded-files)
6. [Real-world Example](#6-real-world-example)
7. [Important Notes](#7-important-notes)
8. [Common Mistakes](#8-common-mistakes)
9. [Interview Questions](#9-interview-questions)
10. [Practice Problems](#10-practice-problems)

---

## 1. What is the Download Attribute?

### English Explanation
The `download` attribute indicates that the linked resource is intended to be downloaded instead of navigated to. It can also suggest a filename for the downloaded resource.

### সহজ বাংলা Explanation
`download` attribute ব্যবহার করে কোনো file download করার নির্দেশ দেওয়া যায়। প্রয়োজনে download হওয়া file-এর নামও নির্ধারণ করা যায়।

---

## 2. Why do we use Download?

- Download PDF files
- Download images
- Download documents
- Download project resources
- Provide downloadable CVs

---

## 3. Syntax

```html
<a href="file.pdf" download>
    Download PDF
</a>
```

---

## 4. Basic Example

```html
<a href="files/notes.pdf" download>
    Download Notes
</a>
```

---

## 5. Rename Downloaded Files

```html
<a
    href="files/notes.pdf"
    download="HTML-Notes.pdf"
>
    Download HTML Notes
</a>
```

The suggested downloaded filename is `HTML-Notes.pdf`.

---

## 6. Real-world Example

```html
<section>
    <h2>My Resume</h2>

    <p>Download my latest resume.</p>

    <a href="assets/resume.pdf" download="My-Resume.pdf">
        Download Resume
    </a>
</section>
```

---

## 7. Important Notes

- The `download` attribute works best for same-origin URLs.
- It also supports `blob:` and `data:` URLs.
- Cross-origin downloads may depend on server configuration.
- The browser may handle certain file types differently.
- The attribute does not guarantee every resource will download.

---

## 8. Common Mistakes

1. Using an incorrect file path.
2. Forgetting to include the file.
3. Assuming every external file can be forced to download.
4. Using the wrong filename.
5. Expecting the attribute to generate a file automatically.

---

## 9. Interview Questions

**Q1. What is the `download` attribute?**  
**Answer:** It indicates that a linked resource is intended to be downloaded.

**Q2. Can we rename a downloaded file?**  
**Answer:** Yes, by providing a filename as the `download` attribute value.

**Q3. Can `download` work with external URLs?**  
**Answer:** Cross-origin downloads are restricted and depend on browser and server behavior.

---

## 10. Practice Problems

1. Create a PDF download link.
2. Create an image download link.
3. Rename a downloaded file.
4. Create a downloadable CV section.
5. Create a resource download page.

---

**Previous Topic:** `08 — target Attribute`  
**Next Topic:** `10 — Page Navigation`
