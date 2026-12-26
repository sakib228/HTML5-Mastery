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
## 4. Table Headers

### What is `<th>`?
The `<th>` tag defines a header cell in a table. By default, browsers usually display header cells in **bold** and center-aligned text.

### Example
```html
<table border="1">
    <tr>
        <th>Student Name</th>
        <th>Department</th>
        <th>CGPA</th>
    </tr>

    <tr>
        <td>Sakib</td>
        <td>CSE</td>
        <td>3.80</td>
    </tr>

    <tr>
        <td>Rahim</td>
        <td>EEE</td>
        <td>3.65</td>
    </tr>
</table>
```

### Difference Between `<th>` and `<td>`

| `<th>` | `<td>` |
| :--- | :--- |
| Defines a header cell | Defines a data cell |
| Represents heading information | Represents normal information |
| Usually bold by default | Usually normal text |
| Provides header semantics | Provides data semantics |

---

## 5. Table Caption

### What is `<caption>`?
The `<caption>` tag defines a title or description for a table.

### Why do we use it?
- Give a table a meaningful title.
- Help users understand the table's purpose.
- Improve accessibility and context.

### Example
```html
<table border="1">
    <caption>Student Information</caption>

    <tr>
        <th>Name</th>
        <th>Department</th>
    </tr>

    <tr>
        <td>Sakib</td>
        <td>CSE</td>
    </tr>
</table>
```

**Expected Caption:** `Student Information`

---

## 6. Table Sections

HTML provides three semantic table sections:
- `<thead>`: Groups the header rows.
- `<tbody>`: Groups the main data rows.
- `<tfoot>`: Groups footer or summary rows.

### Example
```html
<table border="1">
    <caption>Student Result</caption>

    <thead>
        <tr>
            <th>Subject</th>
            <th>Marks</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>HTML</td>
            <td>85</td>
        </tr>

        <tr>
            <td>CSS</td>
            <td>90</td>
        </tr>

        <tr>
            <td>JavaScript</td>
            <td>95</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <th>Total</th>
            <td>270</td>
        </tr>
    </tfoot>
</table>
```

### Expected Output

| Subject | Marks |
| :--- | :--- |
| HTML | 85 |
| CSS | 90 |
| JavaScript | 95 |
| **Total** | **270** |

### Why do we use these sections?
They make the table structure more meaningful and easier to maintain.

---
## 7. Colspan Attribute

### What is Colspan?
The `colspan` attribute allows a table cell to span across multiple columns.

### সহজ বাংলা Explanation
একটি cell-কে একাধিক Column জুড়ে দেখানোর জন্য `colspan` ব্যবহার করা হয়।

### Example
```html
<table border="1">
    <tr>
        <th colspan="3">Student Information</th>
    </tr>

    <tr>
        <th>Name</th>
        <th>Department</th>
        <th>CGPA</th>
    </tr>

    <tr>
        <td>Sakib</td>
        <td>CSE</td>
        <td>3.80</td>
    </tr>
</table>
```

### Explanation
```html
<th colspan="3">Student Information</th>
```
The header cell occupies three columns.

---

## 8. Rowspan Attribute

### What is Rowspan?
The `rowspan` attribute allows a table cell to span across multiple rows.

### সহজ বাংলা Explanation
একটি cell-কে একাধিক Row জুড়ে দেখানোর জন্য `rowspan` ব্যবহার করা হয়।

### Example
```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Subject</th>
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

### Explanation
```html
<td rowspan="2">Sakib</td>
```
The cell containing `Sakib` occupies two rows.

---

## 9. Combining Colspan and Rowspan

We can use both attributes in the same table to create complex layouts.

### Example
```html
<table border="1">
    <tr>
        <th colspan="3">University Result</th>
    </tr>

    <tr>
        <th>Student</th>
        <th>Subject</th>
        <th>Marks</th>
    </tr>

    <tr>
        <td rowspan="2">Sakib</td>
        <td>HTML</td>
        <td>85</td>
    </tr>

    <tr>
        <td>CSS</td>
        <td>90</td>
    </tr>
</table>
```

### Important
- `colspan` controls horizontal cell spanning.
- `rowspan` controls vertical cell spanning.

---
## 10. Table Attributes

Some attributes commonly used with tables and table cells:

| Attribute | Used With | Purpose |
| :--- | :--- | :--- |
| `colspan` | `<td>`, `<th>` | Spans multiple columns |
| `rowspan` | `<td>`, `<th>` | Spans multiple rows |
| `scope` | `<th>` | Defines the header's relationship |
| `headers` | `<td>`, `<th>` | Associates a cell with header cells |
| `id` | HTML elements | Provides a unique identifier |

> **Important Note:** The old HTML attributes `border`, `cellpadding`, `cellspacing`, `align`, and `bgcolor` are obsolete for modern HTML table styling. Use CSS instead.

---

## 11. Styling Tables with CSS

CSS is used to control the appearance of HTML tables.

### Example
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Styled Table</title>

    <style>
        table {
            width: 100%;
            border-collapse: collapse;
        }

        th,
        td {
            border: 1px solid black;
            padding: 12px;
            text-align: left;
        }

        th {
            background-color: #222;
            color: white;
        }

        tbody tr:nth-child(even) {
            background-color: #f2f2f2;
        }
    </style>
</head>

<body>

    <h2>Student Information</h2>

    <table>
        <thead>
            <tr>
                <th>Name</th>
                <th>Department</th>
                <th>CGPA</th>
            </tr>
        </thead>

        <tbody>
            <tr>
                <td>Sakib</td>
                <td>CSE</td>
                <td>3.80</td>
            </tr>

            <tr>
                <td>Rahim</td>
                <td>EEE</td>
                <td>3.65</td>
            </tr>

            <tr>
                <td>Karim</td>
                <td>BBA</td>
                <td>3.90</td>
            </tr>
        </tbody>
    </table>

</body>
</html>
```

### Important CSS Properties

| CSS Property | Purpose |
| :--- | :--- |
| `width` | Sets table width |
| `border` | Adds borders |
| `border-collapse` | Controls border collapsing |
| `padding` | Adds space inside cells |
| `text-align` | Aligns text horizontally |
| `background-color` | Changes background color |
| `nth-child()` | Selects elements based on their position |
| `overflow-x` | Controls horizontal overflow |

---

## 12. Accessible HTML Tables

Accessibility helps people using assistive technologies understand table data.

### 1. Use `<caption>`
Give the table a meaningful title.

### 2. Use `<th>` for Headers
Use header cells instead of using `<td>` for every cell.

### 3. Use the `scope` Attribute
The `scope` attribute helps identify which cells a header applies to.

Common values:
- `col`: Header applies to a column.
- `row`: Header applies to a row.
- `colgroup`: Header applies to a group of columns.
- `rowgroup`: Header applies to a group of rows.

### Example
```html
<table>
    <caption>Student Marks</caption>

    <thead>
        <tr>
            <th scope="col">Name</th>
            <th scope="col">HTML</th>
            <th scope="col">CSS</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <th scope="row">Sakib</th>
            <td>85</td>
            <td>90</td>
        </tr>
    </tbody>
</table>
```

### 4. Use Proper Table Structure
Organize related header, body, and footer content using semantic table sections.

---

## 13. Real-Life Use Cases

| Use Case | HTML Table Feature |
| :--- | :--- |
| Student Results | Rows and Columns |
| Employee Records | Table Headers |
| Product Comparison | Table Structure |
| Class Routine | `rowspan` and `colspan` |
| Sales Reports | Table Footer |
| Financial Reports | Structured Table Data |
| Monthly Attendance | Rows and Columns |

> **Important:** Tables should be used for tabular data, not for building the overall layout of a website.

---

## 14. Common Mistakes

### Mistake 1: Forgetting `<tr>`
❌ Incorrect:
```html
<table>
    <td>Sakib</td>
    <td>CSE</td>
</table>
```
✅ Correct:
```html
<table>
    <tr>
        <td>Sakib</td>
        <td>CSE</td>
    </tr>
</table>
```

### Mistake 2: Using `<td>` for Every Cell
Use `<th>` for header cells and `<td>` for regular data cells.

### Mistake 3: Incorrect Colspan
```html
<th colspan="3">Student Information</th>
```
The cell spans three columns, so the remaining row structure must be planned accordingly.

### Mistake 4: Incorrect Rowspan
A cell with `rowspan="2"` occupies two rows. Do not add another cell in the second row for the same occupied position.

### Mistake 5: Using Tables for Website Layout
Avoid using HTML tables to create general page layouts. Use CSS Flexbox or Grid instead.

### Mistake 6: Forgetting Accessibility
Use meaningful captions and header cells to make tables easier to understand.

---

## 15. Interview Questions

### Basic Questions

**Q1. What is an HTML Table?**  
An HTML Table is used to display structured data in rows and columns.

**Q2. Which tag creates an HTML table?**  
`<table>`.

**Q3. What is the purpose of `<tr>`?**  
It defines a table row.

**Q4. What is the difference between `<th>` and `<td>`?**  
`<th>` defines a header cell, while `<td>` defines a normal data cell.

**Q5. What is the purpose of `<caption>`?**  
It defines a title or description for a table.

### Intermediate Questions

**Q6. What is the purpose of `<thead>`?**  
It groups the header rows of a table.

**Q7. What is the difference between `<thead>`, `<tbody>`, and `<tfoot>`?**  
- `<thead>` groups header rows.
- `<tbody>` groups main data rows.
- `<tfoot>` groups footer or summary rows.

**Q8. What is Colspan?**  
Colspan allows a cell to occupy multiple columns.

**Q9. What is Rowspan?**  
Rowspan allows a cell to occupy multiple rows.

**Q10. What is the difference between Colspan and Rowspan?**  
Colspan works horizontally across columns, while Rowspan works vertically across rows.

### Advanced Questions

**Q11. What is the purpose of `scope`?**  
It identifies whether a header applies to a row, column, or group.

**Q12. Why should we use `<caption>`?**  
It provides a meaningful title and improves the accessibility and understanding of the table.

**Q13. What is `border-collapse`?**  
It is a CSS property that controls whether adjacent table borders are merged or separated.

**Q14. Can we use Colspan and Rowspan together?**  
Yes. Both can be used to create complex table structures.

**Q15. Should HTML tables be used for website layouts?**  
No. Tables are intended for tabular data. CSS Flexbox and Grid are better for page layouts.

---

## 16. Practice Problems

### Beginner Level
1. Create a table containing three student names and their departments.
2. Create a student result table with Name, Subject, and Marks.
3. Create a product table with Product Name, Price, and Quantity.
4. Add a caption to your student table.

### Intermediate Level
5. Create a table using `<thead>`, `<tbody>`, and `<tfoot>`.
6. Create a table using `colspan`.
7. Create a table using `rowspan`.
8. Create a class routine using both `rowspan` and `colspan`.
9. Create an employee information table with five employees.

### Advanced Level
10. Create a university result sheet with multiple subjects and a total row.
11. Create a product comparison table.
12. Create a weekly class routine with days and time slots.
13. Create an accessible table using `<caption>`, `<thead>`, `<tbody>`, and `scope`.
14. Style a student information table using CSS.
15. Create a responsive table using a wrapper with horizontal scrolling.

---

## 17. Final Practice Project

### Project: University Student Result Management Table
Create a complete HTML page containing:
1. A heading named `"University Student Result"`.
2. A table caption.
3. Student ID, Name, Department, and Subject columns.
4. Multiple student records.
5. A total marks section using `<tfoot>`.
6. At least one example of `colspan`.
7. At least one example of `rowspan`.
8. CSS styling for borders, padding, and background colors.
9. Proper table accessibility using `<th>` and `scope`.

### Learning Outcomes
After completing this phase, you should understand:
- HTML Table structure.
- Table rows, columns, and cells.
- Difference between `<th>` and `<td>`.
- Table sections.
- `colspan` and `rowspan`.
- CSS table styling.
- Accessible table structures.
- Real-world applications of HTML tables.

---

**Phase 05 Completed — HTML Tables**  
*Keep Practicing. Keep Building. Keep Learning.*
