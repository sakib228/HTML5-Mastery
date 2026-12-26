<h1 align="center">Phase 05 — HTML Tables</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-05-blue?style=for-the-badge" alt="Phase 05">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
  <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner </b><br>
<b> Category : HTML Fundamentals</b>
</p>

![HTML Tables Overview](./assets/html-tables.jpg)

## 📚 Overview

HTML Tables are used to organize and display structured data in rows and columns. From student result sheets and class routines to financial reports and product comparisons, tables allow users to easily read, scan, and compare tabular information.

In this phase, you will learn how to build semantic HTML tables using `<table>`, `<tr>`, `<th>`, `<td>`, `<caption>`, `<thead>`, `<tbody>`, and `<tfoot>`, merge cells with `colspan` and `rowspan`, style tables with modern CSS, and ensure accessibility for screen readers.

---

## 🎯 Learning Objectives

After completing this phase, you will be able to:

- Understand the purpose and semantic structure of HTML tables.
- Create rows (`<tr>`), header cells (`<th>`), and data cells (`<td>`).
- Add meaningful titles to tables using `<caption>`.
- Group table content semantically with `<thead>`, `<tbody>`, and `<tfoot>`.
- Merge cells horizontally using `colspan` and vertically using `rowspan`.
- Style tables cleanly using CSS (`border-collapse`, `padding`, `nth-child()`).
- Build accessible tables using `scope` and proper header semantics.
- Avoid common mistakes such as using tables for page layouts.

---

## 📑 Table of Contents

1. [What are HTML Tables?](#1-what-are-html-tables)
2. [Basic Table Tags](#2-basic-table-tags)
3. [Semantic Table Sections](#3-semantic-table-sections)
4. [Merging Cells (`colspan` & `rowspan`)](#4-merging-cells-colspan--rowspan)
5. [Styling Tables with CSS](#5-styling-tables-with-css)
6. [Accessible HTML Tables](#6-accessible-html-tables)
7. [Real-Life Use Cases](#7-real-life-use-cases)
8. [Practice Projects](#8-practice-projects)
9. [Phase Completion Checklist](#9-phase-completion-checklist)

---

## 📂 Folder Structure

```text
Phase-05-HTML-Tables/
│
├── README.md
├── 01-basic-table-structure.md
├── 02-table-headers-and-caption.md
├── 03-table-sections.md
├── 04-colspan-and-rowspan.md
├── 05-styling-tables-with-css.md
├── 06-accessible-html-tables.md
└── projects/
    └── university-student-result.html
```

---

## 1. What are HTML Tables?

HTML Tables arrange data into a two-dimensional grid of **rows** and **columns**, making structured datasets easy to compare and analyze.

```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
    </tr>
    <tr>
        <td>Sakib</td>
        <td>22</td>
    </tr>
</table>
```

---

## 2. Basic Table Tags

| Tag | Purpose |
| :--- | :--- |
| `<table>` | Defines the root table container |
| `<tr>` | Defines a horizontal table row |
| `<th>` | Defines a header cell (bold & centered by default) |
| `<td>` | Defines a standard data cell |
| `<caption>` | Defines a visible title/description for the table |

---

## 3. Semantic Table Sections

| Tag | Purpose |
| :--- | :--- |
| `<thead>` | Groups the header row(s) of a table |
| `<tbody>` | Groups the main body data rows |
| `<tfoot>` | Groups summary or footer rows (e.g., totals) |

---

## 4. Merging Cells (`colspan` & `rowspan`)

- **`colspan`:** Merges a cell horizontally across multiple columns.
- **`rowspan`:** Merges a cell vertically across multiple rows.

```html
<table>
    <tr>
        <th colspan="2">Student Details</th>
    </tr>
    <tr>
        <td rowspan="2">Sakib</td>
        <td>HTML</td>
    </tr>
    <tr>
        <td>CSS</td>
    </tr>
</table>
```

---

## 5. Styling Tables with CSS

Modern HTML avoids legacy attributes (`border`, `cellpadding`, `bgcolor`) in favor of CSS:

```css
table {
    width: 100%;
    border-collapse: collapse;
}

th, td {
    border: 1px solid #333;
    padding: 12px;
    text-align: left;
}

tbody tr:nth-child(even) {
    background-color: #f4f4f4;
}
```

---

## 6. Accessible HTML Tables

To make tables accessible for assistive technologies:
1. Always include a descriptive `<caption>`.
2. Use `<th>` instead of `<td>` for all column and row headers.
3. Add `scope="col"` or `scope="row"` on `<th>` elements to clarify header relationships.

---

## 7. Real-Life Use Cases

- **Academic:** University Result Sheets & Weekly Class Routines
- **Business:** Monthly Financial Reports & Employee Records
- **E-Commerce:** Product Feature Comparison Matrices

> **Note:** Never use `<table>` for overall webpage layout—use CSS Flexbox or CSS Grid instead.

---

## 8. Practice Projects

- **University Student Result Management Table** (Full semantic structure, `colspan`, `rowspan`, `<tfoot>` totals, CSS styling, and `scope` accessibility)
- **Weekly University Class Routine** (Complex `rowspan` and `colspan` time slots)
- **Product Comparison Matrix** (Accessible headers and zebra-striped CSS rows)
- **Responsive Sales Report** (Horizontal scroll wrapper with `overflow-x: auto`)

---

## 9. Phase Completion Checklist

- [ ] Build basic tables using `<table>`, `<tr>`, `<th>`, and `<td>`
- [ ] Add meaningful titles with `<caption>`
- [ ] Structure tables semantically using `<thead>`, `<tbody>`, and `<tfoot>`
- [ ] Span cells horizontally and vertically with `colspan` and `rowspan`
- [ ] Style tables cleanly using modern CSS (`border-collapse`, `nth-child()`)
- [ ] Implement accessible headers with `scope="col"` and `scope="row"`
- [ ] Complete the Final Practice Project (`University Student Result Management Table`)

---

**Previous Phase:** `Phase 04 — HTML Lists`  
**Next Phase:** `Phase 06 — HTML Forms`

---

HTML5 Mastery | Learn • Practice • Build
