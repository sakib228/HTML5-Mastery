# Phase 05 — HTML Tables

- **Level:** Beginner to Intermediate
- **Technology:** HTML5
- **Phase:** 05

HTML Tables are used to organize and display data in rows and columns.

## 📚 Table of Contents

1. [What are HTML Tables?](#1-what-are-html-tables)
2. [Basic Table Structure](#2-basic-table-structure)
3. [Table Rows and Cells](#3-table-rows-and-cells)
4. [Table Headers](#4-table-headers)
5. [Table Caption](#5-table-caption)
6. [Table Sections](#6-table-sections)
7. [Colspan Attribute](#7-colspan-attribute)
8. [Rowspan Attribute](#8-rowspan-attribute)
9. [Combining Colspan and Rowspan](#9-combining-colspan-and-rowspan)
10. [Table Attributes](#10-table-attributes)
11. [Styling Tables with CSS](#11-styling-tables-with-css)
12. [Accessible HTML Tables](#12-accessible-html-tables)
13. [Real-Life Use Cases](#13-real-life-use-cases)
14. [Common Mistakes](#14-common-mistakes)
15. [Interview Questions](#15-interview-questions)
16. [Practice Problems](#16-practice-problems)
17. [Final Practice Project](#17-final-practice-project)

---

## 1. What are HTML Tables?

### English Explanation
HTML Tables are used to display structured data in rows and columns. Tables help organize information so users can easily compare and understand data.

### সহজ বাংলা Explanation
HTML Table ব্যবহার করা হয় তথ্যকে Row এবং Column আকারে সাজিয়ে দেখানোর জন্য। যেমন:
- Student Result
- Employee Information
- Product Prices
- Monthly Reports
- Class Routine

### Example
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

## 2. Basic Table Structure

HTML Tables use different tags to define their structure.

### Important Table Tags

| Tag | Meaning |
| :--- | :--- |
| `<table>` | Defines a table |
| `<tr>` | Defines a table row |
| `<th>` | Defines a header cell |
| `<td>` | Defines a data cell |
| `<caption>` | Defines a table caption |
| `<thead>` | Groups header rows |
| `<tbody>` | Groups body rows |
| `<tfoot>` | Groups footer rows |

### Basic Syntax
```html
<table>
    <tr>
        <th>Column 1</th>
        <th>Column 2</th>
    </tr>

    <tr>
        <td>Data 1</td>
        <td>Data 2</td>
    </tr>
</table>
```

### How It Works
1. `<table>` creates the table.
2. `<tr>` creates a row.
3. `<th>` creates a header cell.
4. `<td>` creates a normal data cell.

---

## 3. Table Rows and Cells

### What is a Table Row?
The `<tr>` element defines a horizontal row inside a table.

### What is a Table Data Cell?
The `<td>` element defines a normal data cell.

### Example
```html
<table border="1">
    <tr>
        <td>HTML</td>
        <td>Beginner</td>
    </tr>

    <tr>
        <td>CSS</td>
        <td>Intermediate</td>
    </tr>

    <tr>
        <td>JavaScript</td>
        <td>Advanced</td>
    </tr>
</table>
```

### Expected Output

| Subject | Level |
| :--- | :--- |
| HTML | Beginner |
| CSS | Intermediate |
| JavaScript | Advanced |

> **Note:** The example above demonstrates the data layout. A real table should also have appropriate header cells (`<th>`).

---
