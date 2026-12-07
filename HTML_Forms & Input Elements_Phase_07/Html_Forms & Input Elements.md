# Phase 07 — Forms & Input Elements

- **Level:** Beginner to Advanced
- **Technology:** HTML5
- **Phase:** 07
- **Folder:** `07-Forms/`
- **Goal:** Learn how to collect user information, create different input fields, validate form data, and build accessible HTML forms.

## 📚 Table of Contents

1. [Introduction to Forms](#1-introduction-to-forms)
2. [Form Tag](#2-form-tag)
3. [Action and Method](#3-action-and-method)
4. [Input Element](#4-input-element)
5. [Input Types](#5-input-types)
6. [Input Attributes](#6-input-attributes)
7. [Label and Placeholder](#7-label-and-placeholder)
8. [Textarea](#8-textarea)
9. [Select and Option](#9-select-and-option)
10. [Checkbox](#10-checkbox)
11. [Radio Button](#11-radio-button)
12. [Button Element](#12-button-element)
13. [Fieldset and Legend](#13-fieldset-and-legend)
14. [Datalist](#14-datalist)
15. [Output Element](#15-output-element)
16. [HTML Form Validation](#16-html-form-validation)
17. [Required and Pattern](#17-required-and-pattern)
18. [Form Accessibility](#18-form-accessibility)
19. [Form Practice](#19-form-practice)
20. [Common Mistakes](#20-common-mistakes)
21. [Interview Questions](#21-interview-questions)

---

## 1. Introduction to Forms

### English Explanation
An HTML form is used to collect information from users. Forms allow users to enter and submit data such as:
- Name
- Email address
- Password
- Phone number
- Address
- Feedback
- Login information

HTML provides different form elements to collect different types of data.

### সহজ বাংলা Explanation
HTML Form ব্যবহার করে website-এর visitor বা user-এর কাছ থেকে information সংগ্রহ করা হয়। যেমন:
- Registration form
- Login form
- Contact form
- Feedback form
- Search form
- Job application form

User form-এ data input করে submit করলে সেই data server-এ পাঠানো যেতে পারে।

### Basic Form Example
```html
<form>
    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <button type="submit">Submit</button>
</form>
```

### How It Works
1. User input field-এ information লেখে।
2. User Submit button-এ click করে।
3. Browser form validation সম্পন্ন করে, যদি validation rules থাকে।
4. Browser configured method অনুযায়ী form data পাঠানোর চেষ্টা করে।

> **Important:** HTML form তৈরি করতে পারে, কিন্তু data সংরক্ষণ বা account তৈরি করার জন্য সাধারণত backend/server-side processing প্রয়োজন।

### Real-life Use Cases
- User registration
- Login systems
- Contact forms
- Online applications
- Customer feedback

---

## 2. Form Tag

### English Explanation
The `<form>` element defines an HTML form. It acts as a container for form controls such as:
- `<input>`
- `<textarea>`
- `<select>`
- `<button>`
- `<fieldset>`

### সহজ বাংলা Explanation
`<form>` হলো form-এর main container। এর ভিতরে বিভিন্ন input field, button এবং অন্যান্য form control রাখা হয়।

### Syntax
```html
<form action="/submit" method="post">
    <!-- Form elements -->
</form>
```

### Code Example
```html
<form action="/register" method="post">

    <label for="name">Full Name:</label>
    <input type="text" id="name" name="fullname">

    <br><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <br><br>

    <button type="submit">Register</button>

</form>
```

### Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `action` | Specifies where the form data is sent |
| `method` | Specifies the HTTP method |
| `enctype` | Specifies how form data is encoded |
| `autocomplete` | Controls browser autofill behavior |
| `novalidate` | Disables built-in validation during submission |

### Real-life Use Cases
- Registration forms
- Login forms
- Contact forms
- Search forms

---

## 3. Action and Method

### English Explanation
The `action` attribute specifies the URL where form data should be submitted. The `method` attribute specifies how the browser sends the form data.

The two commonly used methods are:
1. `GET`
2. `POST`

### সহজ বাংলা Explanation
`action` বলে দেয় form submit হলে data কোথায় যাবে। `method` বলে দেয় data কোন HTTP method দিয়ে পাঠানো হবে।

### GET Method
`GET` sends form data as URL query parameters.

```html
<form action="/search" method="get">
    <label for="search">Search:</label>
    <input type="text" id="search" name="q">

    <button type="submit">Search</button>
</form>
```

Example URL after submission:
```text
/search?q=html
```

#### GET Characteristics
- Data is included in the URL query string.
- Useful for search and filtering.
- URLs can be bookmarked and shared.
- Not suitable for sensitive information.

### POST Method
`POST` sends form data in the request body.

```html
<form action="/register" method="post">
    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <button type="submit">Register</button>
</form>
```

#### POST Characteristics
- Data is sent in the request body.
- Useful for submitting or creating data.
- Data is not normally displayed in the URL.
- HTTPS is still necessary to protect data in transit.

### GET vs POST

| Feature | GET | POST |
| :--- | :--- | :--- |
| Data location | URL query string | Request body |
| Typical purpose | Retrieve/search data | Submit data |
| Bookmarkable URL | Usually yes | No, not as a normal form submission |
| Sensitive data | Not suitable | Better than GET, but requires HTTPS |
| File upload | Not suitable | Commonly used with multipart encoding |

> **Important: Form Data and Name Attribute**  
> A form control generally needs a `name` attribute to be included in submitted form data.
> ```html
> <input type="text" id="username" name="username">
> ```
> Here:
> - `id` identifies the element in the document.
> - `name` identifies the submitted data field.

> **Important:** The HTTP method alone does not provide security. Use HTTPS and server-side validation.

---
## 4. Input Element

### English Explanation
The `<input>` element creates an interactive field that allows users to enter or select data. It is a **void element** and does not need a closing tag. The `type` attribute determines what kind of input field is displayed.

### সহজ বাংলা Explanation
`<input>` হলো HTML form-এর সবচেয়ে গুরুত্বপূর্ণ element-গুলোর একটি। এর মাধ্যমে user text, email, password, number, date, file ইত্যাদি দিতে পারে।

### Syntax
```html
<input type="text" name="username">
```

### Code Example
```html
<form>

    <label for="username">Username:</label>
    <input type="text" id="username" name="username">

    <br><br>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email">

    <br><br>

    <label for="password">Password:</label>
    <input type="password" id="password" name="password">

</form>
```

### Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `type` | Defines input type |
| `id` | Provides a unique identifier |
| `name` | Defines submitted field name |
| `value` | Defines the current/default value |
| `placeholder` | Displays a short hint |
| `required` | Makes the field mandatory |

### Real-life Use Cases
- Login fields
- Registration forms
- Search inputs
- Contact forms

---

## 5. Input Types

### English Explanation
The `type` attribute defines the behavior and appearance of an `<input>` element. HTML supports many input types.

### সহজ বাংলা Explanation
`type` attribute পরিবর্তন করলে input field-এর কাজও পরিবর্তন হয়। যেমন:
- `text` সাধারণ text নেওয়ার জন্য।
- `email` email নেওয়ার জন্য।
- `password` password input-এর জন্য।
- `number` numeric input-এর জন্য।
- `date` date select করার জন্য।

### Common Input Types

1. **Text**
```html
<input type="text" name="username">
```
Used for general text.

2. **Password**
```html
<input type="password" name="password">
```
Used for password input. Characters are visually masked by default.

3. **Email**
```html
<input type="email" name="email">
```
Used for email addresses. It provides basic browser validation.

4. **Number**
```html
<input type="number" name="age" min="1" max="100">
```
Used for numeric values.

5. **Tel**
```html
<input type="tel" name="phone">
```
Used for telephone numbers. It does not automatically validate a particular phone-number format.

6. **URL**
```html
<input type="url" name="website">
```
Used for website URLs.

7. **Date**
```html
<input type="date" name="birthday">
```
Used to select a date.

8. **Time**
```html
<input type="time" name="meeting-time">
```
Used to select a time.

9. **Datetime-local**
```html
<input type="datetime-local" name="meeting">
```
Used to select a local date and time without a timezone.

10. **Month**
```html
<input type="month" name="birth-month">
```
Used to select a month and year.

11. **Week**
```html
<input type="week" name="week">
```
Used to select a week and year.

12. **Checkbox**
```html
<input type="checkbox" name="agree" value="yes">
```
Used for independent yes/no or multiple selections.

13. **Radio**
```html
<input type="radio" name="gender" value="male">
```
Used to select one option from a group.

14. **File**
```html
<input type="file" name="document">
```
Used to select files.

15. **Range**
```html
<input type="range" name="volume" min="0" max="100">
```
Used to select a value from a range.

16. **Color**
```html
<input type="color" name="favorite-color">
```
Used to select a color.

17. **Search**
```html
<input type="search" name="search">
```
Used for search queries.

18. **Hidden**
```html
<input type="hidden" name="user-id" value="101">
```
Used to submit a value that is not displayed as a normal input field.

> **Important:** Hidden inputs are not secure. Users can inspect and modify them.

19. **Submit**
```html
<input type="submit" value="Submit Form">
```
Used to submit a form.

20. **Reset**
```html
<input type="reset" value="Reset Form">
```
Used to reset form controls to their initial values.

21. **Button**
```html
<input type="button" value="Click Me">
```
Creates a button without a built-in submit action.

### Input Types Summary

| Type | Purpose |
| :--- | :--- |
| `text` | General text |
| `password` | Password |
| `email` | Email address |
| `number` | Number |
| `tel` | Phone number |
| `url` | Website URL |
| `date` | Date |
| `time` | Time |
| `datetime-local` | Local date and time |
| `month` | Month and year |
| `week` | Week and year |
| `checkbox` | Multiple independent selections |
| `radio` | One selection from a group |
| `file` | File selection |
| `range` | Range selection |
| `color` | Color selection |
| `search` | Search text |
| `hidden` | Hidden submitted value |
| `submit` | Submit form |
| `reset` | Reset form |
| `button` | General button |

---
