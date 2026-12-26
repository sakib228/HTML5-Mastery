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
## 6. Input Attributes

### English Explanation
Input attributes control the behavior, value, validation, and appearance of form fields.

### সহজ বাংলা Explanation
Input-এর attribute ব্যবহার করে field-এর behavior control করা যায়। যেমন input বাধ্যতামূলক করা, minimum বা maximum value নির্ধারণ করা, character limit দেওয়া ইত্যাদি।

### Common Attributes

1. **Required**
```html
<input type="text" name="username" required>
```
The field must be completed before normal form submission.

2. **Placeholder**
```html
<input type="text" placeholder="Enter your name">
```
Displays a hint inside an empty field.

3. **Value**
```html
<input type="text" name="country" value="Bangladesh">
```
Sets the initial value.

4. **Min and Max**
```html
<input type="number" name="age" min="18" max="60">
```
Defines the allowed numeric range.

5. **Minlength and Maxlength**
```html
<input type="text" name="username" minlength="3" maxlength="20">
```
Defines minimum and maximum text length.

6. **Step**
```html
<input type="number" name="price" min="0" step="0.5">
```
Defines valid increments.

7. **Readonly**
```html
<input type="text" name="student-id" value="CSE-101" readonly>
```
The user cannot edit the value, but it can still be submitted if it has a `name`.

8. **Disabled**
```html
<input type="text" name="username" value="Sakib" disabled>
```
The field is disabled and is not submitted with the form.

9. **Multiple**
```html
<input type="file" name="documents" multiple>
```
Allows selecting multiple files.

10. **Checked**
```html
<input type="checkbox" name="subscribe" checked>
```
Makes a checkbox initially selected. It also works with radio inputs.

11. **Autocomplete**
```html
<input type="email" name="email" autocomplete="email">
```
Provides a hint to the browser about autofill.

12. **Autofocus**
```html
<input type="text" name="username" autofocus>
```
Requests focus when the page loads.

13. **Pattern**
```html
<input type="text" name="code" pattern="[A-Z]{3}[0-9]{3}">
```
Defines a regular-expression pattern for validation.

14. **Accept**
```html
<input type="file" name="photo" accept="image/*">
```
Suggests which file types the file picker should allow. It is not a security check.

### Important Difference: Readonly vs Disabled

| Feature | Readonly | Disabled |
| :--- | :--- | :--- |
| User can edit? | No | No |
| Can receive focus? | Generally yes | No |
| Submitted with form? | Yes | No |
| Can be required? | No | Not applicable |

---

## 7. Label and Placeholder

### English Explanation
The `<label>` element provides a text description for a form control. The `placeholder` attribute provides a short hint inside an input field. A label and a placeholder have different purposes.

### সহজ বাংলা Explanation
`label` user-কে জানায় input field-এ কী দিতে হবে। `placeholder` input-এর ভিতরে একটি temporary hint দেখায়। Placeholder কখনো label-এর বিকল্প নয়।

### Method 1 — Using `for` and `id`
```html
<label for="email">Email Address:</label>
<input type="email" id="email" name="email">
```
The `for` value must match the input's `id`.

### Method 2 — Wrapping the Input
```html
<label>
    Full Name:
    <input type="text" name="fullname">
</label>
```

### Placeholder Example
```html
<label for="username">Username:</label>

<input
    type="text"
    id="username"
    name="username"
    placeholder="Enter your username"
>
```

### Label vs Placeholder

| Label | Placeholder |
| :--- | :--- |
| Describes the field | Gives a short hint |
| Remains visible | Disappears or changes as the user types |
| Important for accessibility | Not a replacement for a label |
| Connected using `for` and `id` | Added as an input attribute |

### Best Practice
```html
<label for="email">Email Address</label>
<input
    type="email"
    id="email"
    name="email"
    placeholder="example@email.com"
>
```

---

## 8. Textarea

### English Explanation
The `<textarea>` element creates a multi-line text input field. It is useful when users need to enter longer text. Unlike `<input>`, `<textarea>` has an opening and closing tag.

### সহজ বাংলা Explanation
এক লাইনের পরিবর্তে অনেক লাইন text input নেওয়ার জন্য `<textarea>` ব্যবহার করা হয়। যেমন message, feedback, address বা description লেখার জন্য।

### Syntax
```html
<textarea name="message"></textarea>
```

### Code Example
```html
<form>

    <label for="message">Your Message:</label>

    <textarea
        id="message"
        name="message"
        rows="5"
        cols="40"
        placeholder="Write your message here..."
    ></textarea>

    <button type="submit">Send</button>

</form>
```

### Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `rows` | Defines visible text rows |
| `cols` | Defines visible text columns |
| `placeholder` | Displays a hint |
| `minlength` | Minimum allowed text length |
| `maxlength` | Maximum allowed text length |
| `required` | Makes the field mandatory |
| `readonly` | Prevents editing |

### Real-life Use Cases
- Contact messages
- Product reviews
- Feedback forms
- Address fields
- Blog comments

> **Important:** The initial value of a `<textarea>` is placed between its opening and closing tags.
> ```html
> <textarea name="message">Hello, welcome!</textarea>
> ```

---
## 9. Select and Option

### English Explanation
The `<select>` element creates a dropdown list. The `<option>` element defines an individual option inside the dropdown.

### সহজ বাংলা Explanation
অনেকগুলো option থেকে user যেন একটি বা একাধিক option select করতে পারে, তার জন্য `<select>` ব্যবহার করা হয়। প্রতিটি option তৈরি করা হয় `<option>` দিয়ে।

### Syntax
```html
<select name="country">
    <option value="bd">Bangladesh</option>
    <option value="in">India</option>
    <option value="np">Nepal</option>
</select>
```

### Code Example
```html
<form>

    <label for="department">Select Department:</label>

    <select id="department" name="department">

        <option value="">Choose a department</option>

        <option value="cse">Computer Science</option>
        <option value="eee">Electrical Engineering</option>
        <option value="bba">Business Administration</option>

    </select>

    <button type="submit">Submit</button>

</form>
```

### Important Attributes

#### `selected`
```html
<option value="bd" selected>Bangladesh</option>
```
Sets the initial selected option.

#### `disabled`
```html
<option value="" disabled selected>Choose a country</option>
```
Prevents selecting the option.

#### `multiple`
```html
<select name="skills" multiple>
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
</select>
```
Allows multiple selections.

#### `size`
```html
<select name="country" size="3">
    <option>Bangladesh</option>
    <option>India</option>
    <option>Nepal</option>
</select>
```
Controls the number of visible options in a list-style select.

### Real-life Use Cases
- Country selection
- Department selection
- Category selection
- Product filtering

---

## 10. Checkbox

### English Explanation
A checkbox allows users to select or deselect an option. Multiple checkboxes can be selected independently.

### সহজ বাংলা Explanation
Checkbox ব্যবহার করে user একাধিক option select করতে পারে। যেমন user একসাথে HTML, CSS এবং JavaScript—সবগুলো skill select করতে পারবে।

### Syntax
```html
<input type="checkbox" name="skill" value="html">
```

### Code Example
```html
<form>

    <h3>Select Your Skills</h3>

    <label>
        <input type="checkbox" name="skills" value="html">
        HTML
    </label>

    <br>

    <label>
        <input type="checkbox" name="skills" value="css">
        CSS
    </label>

    <br>

    <label>
        <input type="checkbox" name="skills" value="javascript">
        JavaScript
    </label>

    <br>

    <button type="submit">Submit</button>

</form>
```

### Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `checked` | Selects checkbox initially |
| `name` | Defines submitted field name |
| `value` | Defines submitted value |
| `required` | Requires the checkbox to be checked |

### Checked Example
```html
<input type="checkbox" name="newsletter" value="yes" checked>
```

### Real-life Use Cases
- Selecting skills
- Accepting terms and conditions
- Choosing interests
- Selecting multiple products

> **Important:** An unchecked checkbox is not included in the submitted form data.

---

## 11. Radio Button

### English Explanation
A radio button allows users to select only one option from a group. Radio buttons belong to the same group when they share the same `name`.

### সহজ বাংলা Explanation
Radio button ব্যবহার করলে একই group থেকে সাধারণত একটি option select করা যায়। যেমন Gender বা Payment Method নির্বাচন করা।

### Syntax
```html
<input type="radio" name="gender" value="male">
```

### Code Example
```html
<form>

    <h3>Select Your Gender</h3>

    <label>
        <input type="radio" name="gender" value="male">
        Male
    </label>

    <br>

    <label>
        <input type="radio" name="gender" value="female">
        Female
    </label>

    <br>

    <label>
        <input type="radio" name="gender" value="other">
        Other
    </label>

    <br>

    <button type="submit">Submit</button>

</form>
```

### Important Rule
All radio buttons in the same group should have the same `name`. Different groups should use different names.

### Checkbox vs Radio Button

| Checkbox | Radio Button |
| :--- | :--- |
| Multiple options can be selected | One option per group |
| Independent selection | Group-based selection |
| Uses `type="checkbox"` | Uses `type="radio"` |
| Useful for skills | Useful for choosing one payment method |

### Real-life Use Cases
- Gender selection
- Payment method selection
- Delivery option selection
- Yes/No questions

---

## 12. Button Element

### English Explanation
The `<button>` element creates a clickable button. It supports three common types:
1. `submit`
2. `reset`
3. `button`

### সহজ বাংলা Explanation
Button ব্যবহার করে user-এর action নেওয়া হয়। যেমন form submit, form reset অথবা JavaScript function চালানো।

### Submit Button
```html
<button type="submit">Submit Form</button>
```
Submits the form.

### Reset Button
```html
<button type="reset">Reset Form</button>
```
Resets form controls to their initial values.

### Normal Button
```html
<button type="button">Click Me</button>
```
Does not submit the form by default.

### Complete Example
```html
<form>

    <label for="name">Name:</label>
    <input type="text" id="name" name="name">

    <br><br>

    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
    <button type="button">Normal Button</button>

</form>
```

> **Important:** Always specify the button `type` inside a form. A `<button>` inside a form defaults to `submit` behavior when no `type` is specified.

### Button vs Input Submit
```html
<input type="submit" value="Submit">
<button type="submit">Submit</button>
```
The `<button>` element can contain richer HTML content, while an input submit button uses its `value` as its displayed text.

---

## 13. Fieldset and Legend

### English Explanation
The `<fieldset>` element groups related form controls. The `<legend>` element provides a caption for the fieldset.

### সহজ বাংলা Explanation
একটি বড় form-এর related input field-গুলোকে group করার জন্য `<fieldset>` ব্যবহার করা হয়। `<legend>` সেই group-এর heading বা title হিসেবে কাজ করে।

### Syntax
```html
<fieldset>
    <legend>Personal Information</legend>

    <!-- Form controls -->
</fieldset>
```

### Code Example
```html
<form>

    <fieldset>

        <legend>Personal Information</legend>

        <label for="fullname">Full Name:</label>
        <input type="text" id="fullname" name="fullname">

        <br><br>

        <label for="email">Email:</label>
        <input type="email" id="email" name="email">

    </fieldset>

    <br>

    <fieldset>

        <legend>Account Information</legend>

        <label for="username">Username:</label>
        <input type="text" id="username" name="username">

        <br><br>

        <label for="password">Password:</label>
        <input type="password" id="password" name="password">

    </fieldset>

    <br>

    <button type="submit">Register</button>

</form>
```

### Real-life Use Cases
- Registration forms
- Job applications
- Survey forms
- Multi-section forms

---

## 14. Datalist

### English Explanation
The `<datalist>` element provides a list of predefined suggestions for an `<input>` element. Users can select a suggestion or enter their own value.

### সহজ বাংলা Explanation
Datalist input field-এ suggestion দেখায়। User suggestion থেকে value select করতে পারে অথবা নিজের মতো value লিখতে পারে।

### Syntax
```html
<input list="options" name="choice">

<datalist id="options">
    <option value="Option 1">
    <option value="Option 2">
</datalist>
```

### Code Example
```html
<form>

    <label for="browser">Choose a browser:</label>

    <input
        type="text"
        id="browser"
        name="browser"
        list="browser-options"
    >

    <datalist id="browser-options">
        <option value="Google Chrome">
        <option value="Mozilla Firefox">
        <option value="Microsoft Edge">
        <option value="Safari">
        <option value="Opera">
    </datalist>

    <button type="submit">Submit</button>

</form>
```

### Select vs Datalist

| Select | Datalist |
| :--- | :--- |
| Provides a dropdown of defined options | Provides suggestions for an input |
| User selects from available options | User can type a custom value |
| Uses `<select>` and `<option>` | Uses `<input>` and `<datalist>` |

### Real-life Use Cases
- Browser suggestions
- City suggestions
- Product suggestions
- Search recommendations

---

## 15. Output Element

### English Explanation
The `<output>` element represents the result of a calculation or user action. It is commonly used with JavaScript or form controls.

### সহজ বাংলা Explanation
কোনো calculation বা user interaction-এর result দেখানোর জন্য `<output>` ব্যবহার করা হয়। যেমন দুইটি number যোগ করে result দেখানো।

### Syntax
```html
<output name="result">0</output>
```

### Code Example — JavaScript Calculation
```html
<form oninput="result.value = Number(a.value) + Number(b.value)">

    <label for="a">First Number:</label>
    <input type="number" id="a" name="a" value="0">

    <br><br>

    <label for="b">Second Number:</label>
    <input type="number" id="b" name="b" value="0">

    <br><br>

    <label>Result:</label>
    <output name="result" for="a b">0</output>

</form>
```

### How It Works
1. User changes the first number.
2. User changes the second number.
3. The `oninput` event runs.
4. JavaScript adds both values.
5. The result appears inside `<output>`.

### Real-life Use Cases
- Price calculations
- Quantity totals
- Calculator interfaces
- Form-based calculations

> **Important:** The `<output>` element is for displaying a result. It is not a replacement for a normal input field.

---

## 16. HTML Form Validation

### English Explanation
HTML form validation checks whether the user's input follows specified rules before normal form submission. HTML provides built-in validation through attributes and input types.

Examples:
- `required`
- `min`
- `max`
- `minlength`
- `maxlength`
- `type="email"`
- `pattern`

### সহজ বাংলা Explanation
User form-এ সঠিক information দিয়েছে কি না, তা check করার process হলো form validation। HTML-এর built-in validation ব্যবহার করে অনেক basic error browser নিজেই detect করতে পারে।

### Code Example
```html
<form action="/register" method="post">

    <label for="name">Full Name:</label>
    <input
        type="text"
        id="name"
        name="name"
        required
        minlength="3"
    >

    <br><br>

    <label for="email">Email:</label>
    <input
        type="email"
        id="email"
        name="email"
        required
    >

    <br><br>

    <label for="age">Age:</label>
    <input
        type="number"
        id="age"
        name="age"
        min="18"
        max="60"
        required
    >

    <br><br>

    <button type="submit">Register</button>

</form>
```

### Types of Validation

1. **Required Validation**
```html
<input type="text" name="username" required>
```

2. **Email Validation**
```html
<input type="email" name="email" required>
```

3. **Number Range Validation**
```html
<input type="number" name="age" min="18" max="60">
```

4. **Text Length Validation**
```html
<input type="text" name="username" minlength="3" maxlength="20">
```

5. **Pattern Validation**
```html
<input type="text" name="code" pattern="[A-Z]{3}[0-9]{3}">
```

> **Important Security Concept:** Client-side validation improves user experience, but it is not a security boundary. A user can bypass browser validation or send a request directly. Always validate submitted data on the server as well.

---

## 17. Required and Pattern

### Required Attribute

#### English Explanation
The `required` attribute makes a form control mandatory. The browser prevents normal form submission if a required field is empty or does not have a valid value.

#### সহজ বাংলা Explanation
কোনো field অবশ্যই পূরণ করতে হবে—এমন নিয়ম দিতে `required` ব্যবহার করা হয়।

#### Example
```html
<form>

    <label for="username">Username:</label>
    <input
        type="text"
        id="username"
        name="username"
        required
    >

    <button type="submit">Submit</button>

</form>
```

### Pattern Attribute

#### English Explanation
The `pattern` attribute defines a regular expression that the input value must match. It is commonly used with text-like inputs.

#### সহজ বাংলা Explanation
Input-এর value নির্দিষ্ট format অনুসরণ করছে কি না তা check করতে `pattern` ব্যবহার করা হয়।

#### Example 1 — Three Capital Letters
```html
<input
    type="text"
    name="code"
    pattern="[A-Z]{3}"
    title="Enter exactly three capital letters"
>
```
- **Valid example:** `ABC`
- **Invalid examples:** `abc`, `AB12`

#### Example 2 — Six Digits
```html
<input
    type="text"
    name="pin"
    pattern="[0-9]{6}"
    title="Enter exactly six digits"
>
```
- **Valid example:** `123456`

#### Example 3 — Username
```html
<input
    type="text"
    name="username"
    pattern="[A-Za-z0-9_]{4,12}"
    title="Use 4 to 12 letters, numbers, or underscores"
    required
>
```

### Required vs Pattern

| Required | Pattern |
| :--- | :--- |
| Makes the field mandatory | Checks a specific format |
| Checks whether a value is provided | Checks whether the value matches a rule |
| Does not define a format | Uses a regular expression |

> **Important:** `pattern` alone does not make an empty optional field invalid. Use `required` too when the field must be completed.

---

## 18. Form Accessibility

### English Explanation
Form accessibility means designing forms so people with different abilities can understand and use them. Accessible forms are easier to use with:
- Screen readers
- Keyboard navigation
- Assistive technologies
- Different input methods

### সহজ বাংলা Explanation
সব ধরনের user যেন সহজে form ব্যবহার করতে পারে, সেটি নিশ্চিত করাই form accessibility। বিশেষ করে screen reader এবং keyboard ব্যবহারকারীদের জন্য accessible form খুব গুরুত্বপূর্ণ।

### Best Practices

1. **Always Use Labels**
```html
<label for="email">Email Address:</label>
<input type="email" id="email" name="email">
```
Avoid relying only on placeholder text.

2. **Connect Label and Input**
The label's `for` attribute should match the input's `id`.
```html
<label for="username">Username:</label>
<input type="text" id="username" name="username">
```

3. **Group Related Fields**
```html
<fieldset>
    <legend>Contact Information</legend>

    <label for="phone">Phone:</label>
    <input type="tel" id="phone" name="phone">
</fieldset>
```

4. **Provide Clear Instructions**
```html
<label for="password">Password:</label>

<input
    type="password"
    id="password"
    name="password"
    aria-describedby="password-help"
>

<small id="password-help">
    Use at least 8 characters.
</small>
```

5. **Show Clear Error Messages**  
A form should explain what went wrong and how to fix it.

6. **Support Keyboard Navigation**  
Users should be able to reach and operate form controls using a keyboard.

7. **Use Semantic Buttons**
```html
<button type="submit">Submit Registration</button>
```
Use meaningful button text instead of unclear labels such as `"Click Here"`.

8. **Do Not Use Color Alone**  
Do not communicate errors only through red color. Include a text message too.

### Real-life Use Cases
- University admission forms
- Banking forms
- E-commerce checkout
- Government application forms
- Login and registration systems

---

## 19. Form Practice

### Beginner Level
1. **Basic Form:** Create a form containing Name, Email, and a Submit button.
2. **Login Form:** Create a login form containing Email, Password, and a Login button.
3. **Textarea Form:** Create a feedback form containing Name, Message, and a Submit button.
4. **Dropdown:** Create a country dropdown containing Bangladesh, India, Nepal, and Pakistan.
5. **Checkbox:** Create a skills selection form containing HTML, CSS, JavaScript, and React.

### Intermediate Level
6. **Radio Buttons:** Create a form where the user can select one payment method: Cash, Card, or Mobile Banking.
7. **Input Attributes:** Create a form using `required`, `min`, `max`, `minlength`, `maxlength`, and `placeholder`.
8. **Datalist:** Create a city input with suggestions: Dhaka, Chattogram, Sylhet, and Rajshahi.
9. **Fieldset and Legend:** Create a registration form with two groups: Personal Information and Account Information.
10. **Form Validation:** Create a form that validates:
    - Name is required.
    - Email must be valid.
    - Age must be between 18 and 60.
    - Password must contain at least 8 characters.

### Advanced Level
11. **File Upload:** Create a file upload form that accepts image files.
12. **Multiple Selection:** Create a form that allows users to select multiple skills.
13. **Pattern Validation:** Create a student ID field that accepts a pattern like `CSE123` (e.g., `[A-Z]{3}[0-9]{3}`).
14. **Accessible Form:** Build a form with proper labels, fieldset and legend, helpful instructions, accessible error messages, and keyboard-friendly controls.
15. **Output Calculation:** Create a simple form that accepts two numbers and displays their sum using `<output>`.

---

## 20. Common Mistakes

| Mistake | Correct Practice |
| :--- | :--- |
| Missing `name` attribute | Add `name` to controls that should be submitted |
| Label not connected to input | Match label `for` with input `id` |
| Using `placeholder` instead of label | Use a real `<label>` |
| Using `GET` for passwords | Use `POST` over HTTPS |
| Giving different names to radio options in one group | Use the same `name` |
| Forgetting button `type` | Specify `submit`, `reset`, or `button` |
| Expecting unchecked checkboxes to submit | Unchecked checkboxes are omitted |
| Assuming disabled fields are submitted | Disabled controls are not submitted |
| Trusting client-side validation | Validate data on the server |
| Using `pattern` without understanding regex | Test valid and invalid examples |
| Assuming `accept` secures file uploads | Validate file type and content on the server |
| Forgetting input IDs | Use unique IDs for label connections |

---

## 21. Interview Questions

### Basic Questions

**1. What is an HTML form?**  
An HTML form collects information from users.

**2. What is the purpose of the `<form>` element?**  
It defines a form and groups form controls.

**3. What is the purpose of the `action` attribute?**  
It specifies the destination URL for form submission.

**4. What is the purpose of the `method` attribute?**  
It specifies the HTTP method used to submit form data.

**5. What is the difference between `GET` and `POST`?**  
`GET` sends data through URL query parameters, while `POST` sends data in the request body.

**6. Is `<input>` a void element?**  
Yes. It does not require a closing tag.

**7. What is the purpose of the `name` attribute?**  
It identifies a form control's submitted data field.

**8. What is the difference between `id` and `name`?**  
`id` identifies an element in the document. `name` identifies the field in submitted form data.

### Intermediate Questions

**9. What is the difference between checkbox and radio button?**  
Checkboxes allow independent multiple selections. Radio buttons allow one selection within a group.

**10. What is the purpose of the `<textarea>` element?**  
It creates a multi-line text input.

**11. What is the difference between `<select>` and `<datalist>`?**  
`select` provides a defined selection list. `datalist` provides suggestions while allowing users to enter their own value.

**12. What is the purpose of the `required` attribute?**  
It makes a form control mandatory.

**13. What is the purpose of the `pattern` attribute?**  
It validates an input against a regular expression.

**14. What is the difference between `readonly` and `disabled`?**  
`readonly` controls cannot be edited but are generally submitted. `disabled` controls cannot be interacted with and are not submitted.

**15. What is the purpose of `<fieldset>`?**  
It groups related form controls.

**16. What is the purpose of `<legend>`?**  
It provides a caption for a fieldset.

**17. What is the purpose of the `<output>` element?**  
It represents the result of a calculation or user action.

### Advanced Questions

**18. Why is the `name` attribute important?**  
Because it identifies the form field in the submitted data.

**19. Why should we use labels in forms?**  
Labels improve usability and accessibility by identifying form controls.

**20. Is HTML form validation enough for security?**  
No. Server-side validation is also necessary.

**21. Does `type="email"` guarantee that an email address exists or is completely valid for every case?**  
No. It performs basic syntax checking in the browser, not full mailbox verification or server-side validation.
