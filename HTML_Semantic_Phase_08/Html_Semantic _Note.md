HTML Mastery — Semantic HTML5 Practice Problems & Solutions

Phase: 08 — Semantic HTML5
Level: Beginner to Advanced
Total Problems: 30
Folder: 08-Semantic-HTML/
Goal: Master semantic HTML elements through practical coding exercises.

Table of Contents

Basic Level — Problems 01–10

Intermediate Level — Problems 11–20

Advanced Level — Problems 21–25

Challenge Projects — Problems 26–30

Final Learning Checklist

Part 1: Basic Level

Problem 01 — Create a Semantic Website Layout

Task:

Create a basic webpage using these semantic elements:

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

    <main>
        <h2>Welcome</h2>
        <p>This is the main content of my website.</p>
    </main>

    <footer>
        <p>&copy; 2026 My Website</p>
    </footer>

</body>
</html>

Explanation:

<header> contains introductory content.

<nav> contains important navigation links.

<main> contains the primary content.

<footer> contains closing information.

Problem 02 — Semantic vs Non-Semantic HTML

Task:

Convert the following non-semantic layout into semantic HTML.

Given Code:

<div class="header">
    <h1>My Portfolio</h1>
</div>

<div class="navigation">
    <a href="#home">Home</a>
    <a href="#about">About</a>
</div>

<div class="content">
    <h2>About Me</h2>
    <p>I am learning web development.</p>
</div>

<div class="footer">
    <p>Copyright 2026</p>
</div>

Solution:

<header>
    <h1>My Portfolio</h1>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#about">About</a>
</nav>

<main>
    <section>
        <h2>About Me</h2>
        <p>I am learning web development.</p>
    </section>
</main>

<footer>
    <p>Copyright 2026</p>
</footer>

Explanation:

Semantic elements describe the purpose of content. Use <div> only when a generic container is needed.

Problem 03 — Create a Website Header

Task:

Create a website header containing:

Website name.

Short description.

Navigation menu.

Solution:

<header>
    <h1>Learn With Sakib</h1>

    <p>Learn HTML, CSS and JavaScript.</p>

    <nav aria-label="Main navigation">
        <a href="#home">Home</a>
        <a href="#courses">Courses</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
    </nav>
</header>
