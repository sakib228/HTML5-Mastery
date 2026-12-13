# 🌐 HTML5 & Browser APIs Overview

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `14-HTML-APIs-Overview.md`

---

## Table of Contents

1. [What are Browser APIs?](#1-what-are-browser-apis)
2. [Why Do We Use Browser APIs?](#2-why-do-we-use-browser-apis)
3. [Important Browser APIs](#3-important-browser-apis)
4. [DOM API Example](#4-dom-api-example)
5. [Geolocation API Example](#5-geolocation-api-example)
6. [Web Storage API Example](#6-web-storage-api-example)
7. [Fetch API Example](#7-fetch-api-example)
8. [Important Concepts](#8-important-concepts)
9. [Important Security Notes](#9-important-security-notes)
10. [Real-Life Use Cases](#10-real-life-use-cases)
11. [Common Mistakes](#11-common-mistakes)
12. [Interview Questions](#12-interview-questions)
13. [Practice Problems](#13-practice-problems)

---

## 1. What are Browser APIs?

- **English:** Browser APIs are built-in interfaces provided by web browsers that allow JavaScript to interact with browser features and capabilities.
- **বাংলা:** Browser APIs হলো browser-এর built-in functionalities, যেগুলো JavaScript-এর মাধ্যমে ব্যবহার করে website-এ advanced features তৈরি করা যায়।

---

## 2. Why Do We Use Browser APIs?

- Access browser capabilities.
- Store information.
- Handle user interactions.
- Work with files and media.
- Build advanced web applications.

---

## 3. Important Browser APIs

| API | Purpose |
| :--- | :--- |
| **DOM API** | Access and modify HTML elements |
| **Canvas API** | Draw graphics |
| **Drag and Drop API** | Handle drag-and-drop interactions |
| **Geolocation API** | Access location with user permission |
| **Web Storage API** | Store data in the browser |
| **Fetch API** | Request data from servers |
| **History API** | Work with browser session history |
| **Clipboard API** | Read or write clipboard data with permission |
| **Web Audio API** | Process and generate audio |
| **Notifications API** | Display browser notifications with permission |
| **File API** | Work with user-selected files |

---

## 4. DOM API Example

```html
<h1 id="heading">Hello</h1>

<script>
  const heading = document.getElementById("heading");

  heading.textContent = "Welcome to HTML5";
</script>
```

### Expected Output
The heading changes to `Welcome to HTML5`.

---

## 5. Geolocation API Example

```html
<button id="locationBtn">Get Location</button>

<script>
  const button = document.getElementById("locationBtn");

  button.addEventListener("click", () => {
    if ("geolocation" in navigator) {
      navigator.geolocation.getCurrentPosition(
        (position) => {
          console.log(position.coords.latitude);
          console.log(position.coords.longitude);
        },
        (error) => {
          console.log(error.message);
        }
      );
    } else {
      console.log("Geolocation is not supported.");
    }
  });
</script>
```

> **Important:** Geolocation requires user permission and generally a secure context such as HTTPS or `localhost`.

---

## 6. Web Storage API Example

```javascript
localStorage.setItem("username", "Sakib");

const username = localStorage.getItem("username");

console.log(username);
```

### Output
```text
Sakib
```

---

## 7. Fetch API Example

```javascript
fetch("[https://jsonplaceholder.typicode.com/users](https://jsonplaceholder.typicode.com/users)")
  .then((response) => response.json())
  .then((data) => {
    console.log(data);
  })
  .catch((error) => {
    console.log(error);
  });
```

### Explanation
- `fetch()` sends a request.
- `response.json()` parses the response body as JSON.
- `.then()` handles the result.
- `.catch()` handles errors.

---

## 8. Important Concepts

| Concept | Meaning |
| :--- | :--- |
| **API** | Interface for interacting with software functionality |
| **Browser API** | Functionality exposed by the browser |
| **DOM** | Document Object Model |
| **Navigator** | Provides information and capabilities related to the browser |
| **Storage** | Browser-based data storage |
| **Permission** | User authorization for certain capabilities |
| **Secure Context** | A browser context required by many powerful APIs |

---

## 9. Important Security Notes

- Never assume the user will grant permission.
- Handle API errors properly.
- Use HTTPS for APIs that require secure contexts.
- Do not store passwords or sensitive secrets in `localStorage`.
- Validate user-provided data.
- Check browser compatibility before using advanced APIs.

---

## 10. Real-Life Use Cases

- Location-based services.
- Interactive maps.
- Online editors.
- File upload systems.
- Notification systems.
- Data-driven dashboards.
- Media applications.

---

## 11. Common Mistakes

- Assuming every browser supports every API.
- Ignoring permission requirements.
- Not handling errors.
- Using APIs without understanding security restrictions.
- Confusing HTML elements with JavaScript browser APIs.

---

## 12. Interview Questions

1. What are Browser APIs?
2. What is the difference between HTML and Browser APIs?
3. What is the DOM API?
4. What is the Canvas API?
5. What is the Geolocation API?
6. What is Web Storage?
7. What is the Fetch API?
8. Why do some APIs require HTTPS?
9. Why is permission handling important?
10. What is the difference between `localStorage` and `sessionStorage`?

---

## 13. Practice Problems

1. Change HTML content using the DOM API.
2. Store a username using `localStorage`.
3. Retrieve stored information.
4. Fetch user data from a public API.
5. Create a button that requests geolocation permission.
6. Build a small browser API demonstration page.
