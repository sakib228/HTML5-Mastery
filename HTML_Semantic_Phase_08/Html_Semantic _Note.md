HTML Mastery — Semantic HTML5 Practice Problems & Solutions

Phase: 08 — Semantic HTML5
Level: Beginner to Advanced
Total Practice Problems: 30
Goal: Practice semantic HTML elements and build meaningful, accessible webpage structures.

Table of Contents

Basic Semantic HTML Practice

Intermediate Semantic HTML Practice

Advanced Semantic HTML Practice

Real-World Challenge Projects

Quick Revision — Semantic HTML

Final Learning Checklist

Part 01 — Basic Practice Problems

Problem 01 — Create a Basic Semantic Layout

Task:

Create a webpage using the following semantic elements:

<header>

<nav>

<main>

<footer>

Solution:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Website</title>
</head>
<body>

    <header>
        <h1>My Website</h1>
        <p>Welcome to my website.</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>

    <main id="home">
        <h2>Welcome</h2>
        <p>This is the main content of my website.</p>
    </main>

    <footer id="contact">
        <p>&copy; 2026 My Website. All rights reserved.</p>
    </footer>

</body>
</html>

Explanation:

<header> contains introductory content.

<nav> contains important navigation links.

<main> contains the primary page content.

<footer> contains footer information.

Problem 02 — Convert Non-Semantic HTML into Semantic HTML

Task:

Convert this non-semantic structure into semantic HTML.

<div class="header">
    <h1>Learn HTML</h1>
</div>

<div class="navigation">
    <a href="/">Home</a>
    <a href="/about">About</a>
</div>

<div class="main-content">
    <h2>Welcome</h2>
    <p>Learn web development.</p>
</div>

<div class="footer">
    <p>Copyright 2026</p>
</div>

Solution:

<header>
    <h1>Learn HTML</h1>
</header>

<nav>
    <a href="/">Home</a>
    <a href="/about">About</a>
</nav>

<main>
    <h2>Welcome</h2>
    <p>Learn web development.</p>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>

Explanation:

Use semantic elements when they accurately describe the purpose of the content. Use <div> when a generic container is needed.

Problem 03 — Create a Website Header

Task:

Create a website header containing:

Website name.

Short description.

Navigation menu.

Solution:

<header>
    <h1>Learn With Sakib</h1>

    <p>Learn Web Development Step by Step.</p>

    <nav aria-label="Main navigation">
        <a href="#home">Home</a>
        <a href="#courses">Courses</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
</header>

Explanation:

The <header> element represents introductory content. The <nav> element identifies a major navigation area.

Problem 04 — Create a Navigation Section

Task:

Create a navigation menu with five links:

Home

About

Services

Blog

Contact

Solution:

<nav aria-label="Main navigation">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#blog">Blog</a>
    <a href="#contact">Contact</a>
</nav>

Explanation:
