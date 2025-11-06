# HTML Complete Guide: Beginner to Advanced

## Table of Contents
- [Introduction](#introduction)
- [Basic Structure](#basic-structure)
- [Text Elements](#text-elements)
- [Links & Images](#links--images)
- [Lists](#lists)
- [Tables](#tables)
- [Forms](#forms)
- [Semantic HTML](#semantic-html)
- [Advanced Features](#advanced-features)
- [Best Practices](#best-practices)

## Introduction

### What is HTML?
HTML (HyperText Markup Language) is the standard markup language for creating web pages. It provides the structure and content of a webpage.

**Key Points:**
- HTML is NOT a programming language
- It uses tags to define elements
- Files are saved with `.html` extension
- Works with CSS (styling) and JavaScript (interactivity)

### Basic HTML Document Structure
```html
<!DOCTYPE html>
<html>
<head>
    <title>My First Page</title>
</head>
<body>
    <h1>Hello World!</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```

**What each part does:**
- `<!DOCTYPE html>` - Tells browser this is HTML5
- `<html>` - Root element of the page
- `<head>` - Contains meta information (not visible)
- `<title>` - Page title (shown in browser tab)
- `<body>` - Contains visible content

## Basic Structure

### HTML Tags Syntax
```html
<tagname>content</tagname>
```

**Self-closing tags:**
```html
<br>  <!-- Line break -->
<img src="image.jpg">  <!-- Image -->
<input type="text">  <!-- Input field -->
```

### Common Structure Elements

#### Headings
```html
<h1>Main Title (Most Important)</h1>
<h2>Section Heading</h2>
<h3>Sub-section</h3>
<h4>Smaller heading</h4>
<h5>Even smaller</h5>
<h6>Least important heading</h6>
```

#### Paragraphs
```html
<p>This is a paragraph. It automatically adds space before and after.</p>
<p>This is another paragraph.</p>
```

#### Line Breaks & Horizontal Rules
```html
<p>This is first line.<br>This is second line.</p>
<hr>  <!-- Creates a horizontal line -->
<p>Section after the line.</p>
```

## Text Elements

### Text Formatting
```html
<p>This is <strong>bold text</strong> using strong tag.</p>
<p>This is <b>bold text</b> using b tag.</p>
<p>This is <em>italic text</em> using em tag.</p>
<p>This is <i>italic text</i> using i tag.</p>
<p>This is <u>underlined text</u>.</p>
<p>This is <mark>highlighted text</mark>.</p>
<p>This is <small>smaller text</small>.</p>
<p>This is <del>deleted text</del>.</p>
<p>This is <ins>inserted text</ins>.</p>
<p>H<sub>2</sub>O - subscript example</p>
<p>E = mc<sup>2</sup> - superscript example</p>
```

### Quotes & Code
```html
<blockquote>
    This is a block quote. It's used for longer quotations.
    It typically indents the text.
</blockquote>

<q>This is a short inline quote.</q>

<pre>
This is preformatted text.
It preserves spaces
and line breaks.
</pre>

<code>
function hello() {
    console.log("Hello World!");
}
</code>
```

## Links & Images

### Creating Links
```html
<!-- Basic link -->
<a href="https://www.example.com">Visit Example.com</a>

<!-- Link that opens in new tab -->
<a href="https://www.example.com" target="_blank">Open in new tab</a>

<!-- Link to email -->
<a href="mailto:someone@example.com">Send Email</a>

<!-- Link to phone number -->
<a href="tel:+1234567890">Call us</a>

<!-- Link to section on same page -->
<a href="#section1">Go to Section 1</a>

<!-- Download link -->
<a href="document.pdf" download>Download PDF</a>
```

### Adding Images
```html
<!-- Basic image -->
<img src="photo.jpg" alt="Description of photo">

<!-- Image with dimensions -->
<img src="photo.jpg" alt="Description" width="400" height="300">

<!-- Responsive image -->
<img src="photo.jpg" alt="Description" style="max-width: 100%; height: auto;">

<!-- Image as link -->
<a href="large-image.jpg">
    <img src="thumbnail.jpg" alt="Click to enlarge">
</a>
```

### Image Attributes Explained
- `src` - Path to image file
- `alt` - Alternative text (required for accessibility)
- `width`/`height` - Dimensions in pixels
- `title` - Tooltip text

## Lists

### Unordered Lists (Bullet points)
```html
<ul>
    <li>First item</li>
    <li>Second item</li>
    <li>Third item</li>
</ul>

<!-- With different bullet styles -->
<ul style="list-style-type: circle;">
    <li>Circle bullets</li>
</ul>

<ul style="list-style-type: square;">
    <li>Square bullets</li>
</ul>
```

### Ordered Lists (Numbered)
```html
<ol>
    <li>First item</li>
    <li>Second item</li>
    <li>Third item</li>
</ol>

<!-- Different numbering types -->
<ol type="A">
    <li>Uppercase letters</li>
</ol>

<ol type="a">
    <li>Lowercase letters</li>
</ol>

<ol type="I">
    <li>Roman numerals</li>
</ol>

<!-- Start from specific number -->
<ol start="10">
    <li>Item 10</li>
    <li>Item 11</li>
</ol>
```

### Nested Lists
```html
<ul>
    <li>Fruits
        <ul>
            <li>Apples</li>
            <li>Oranges</li>
        </ul>
    </li>
    <li>Vegetables
        <ul>
            <li>Carrots</li>
            <li>Broccoli</li>
        </ul>
    </li>
</ul>
```

### Description Lists
```html
<dl>
    <dt>HTML</dt>
    <dd>HyperText Markup Language</dd>
    
    <dt>CSS</dt>
    <dd>Cascading Style Sheets</dd>
    
    <dt>JavaScript</dt>
    <dd>Programming language for web</dd>
</dl>
```

## Tables

### Basic Table Structure
```html
<table border="1">
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>City</th>
    </tr>
    <tr>
        <td>John</td>
        <td>25</td>
        <td>New York</td>
    </tr>
    <tr>
        <td>Sarah</td>
        <td>30</td>
        <td>London</td>
    </tr>
</table>
```

### Advanced Table Features
```html
<table>
    <caption>Employee Information</caption>
    <thead>
        <tr>
            <th>ID</th>
            <th>Name</th>
            <th>Department</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>001</td>
            <td>John Doe</td>
            <td>Marketing</td>
        </tr>
        <tr>
            <td>002</td>
            <td>Jane Smith</td>
            <td>Engineering</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <td colspan="3">Total Employees: 2</td>
        </tr>
    </tfoot>
</table>
```

### Table Cell Spanning
```html
<table border="1">
    <tr>
        <td colspan="2">Spans 2 columns</td>
        <td>Normal cell</td>
    </tr>
    <tr>
        <td rowspan="2">Spans 2 rows</td>
        <td>Cell 2</td>
        <td>Cell 3</td>
    </tr>
    <tr>
        <td>Cell 4</td>
        <td>Cell 5</td>
    </tr>
</table>
```

## Forms

### Basic Form Structure
```html
<form action="/submit" method="POST">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>
    
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>
    
    <button type="submit">Submit</button>
</form>
```

### Input Types
```html
<form>
    <!-- Text input -->
    <input type="text" placeholder="Enter text">
    
    <!-- Email with validation -->
    <input type="email" placeholder="Enter email">
    
    <!-- Password (hidden) -->
    <input type="password" placeholder="Enter password">
    
    <!-- Number input -->
    <input type="number" min="1" max="100" step="1">
    
    <!-- Date picker -->
    <input type="date">
    
    <!-- Color picker -->
    <input type="color">
    
    <!-- File upload -->
    <input type="file">
    
    <!-- Range slider -->
    <input type="range" min="0" max="100">
    
    <!-- Checkbox -->
    <input type="checkbox" id="subscribe" name="subscribe">
    <label for="subscribe">Subscribe to newsletter</label>
    
    <!-- Radio buttons -->
    <input type="radio" id="male" name="gender" value="male">
    <label for="male">Male</label>
    
    <input type="radio" id="female" name="gender" value="female">
    <label for="female">Female</label>
</form>
```

### Select Dropdowns
```html
<label for="country">Country:</label>
<select id="country" name="country">
    <option value="">Select a country</option>
    <option value="us">United States</option>
    <option value="ca">Canada</option>
    <option value="uk">United Kingdom</option>
</select>

<!-- Multiple selection -->
<select multiple size="3">
    <option>Option 1</option>
    <option>Option 2</option>
    <option>Option 3</option>
</select>
```

### Textarea
```html
<label for="message">Message:</label>
<textarea id="message" name="message" rows="4" cols="50" placeholder="Enter your message here..."></textarea>
```

### Form Validation & Attributes
```html
<form>
    <!-- Required field -->
    <input type="text" required>
    
    <!-- Pattern validation -->
    <input type="text" pattern="[A-Za-z]{3,}">
    
    <!-- Minimum length -->
    <input type="text" minlength="3">
    
    <!-- Maximum length -->
    <input type="text" maxlength="10">
    
    <!-- Placeholder text -->
    <input type="text" placeholder="Enter your name">
    
    <!-- Readonly field -->
    <input type="text" value="Cannot edit" readonly>
    
    <!-- Disabled field -->
    <input type="text" disabled>
</form>
```

## Semantic HTML

### Why Use Semantic HTML?
- Better accessibility
- Improved SEO
- Easier to read and maintain
- Better screen reader support

### Semantic Elements
```html
<!-- Page structure with semantic tags -->
<header>
    <h1>Website Title</h1>
    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
        <a href="/contact">Contact</a>
    </nav>
</header>

<main>
    <article>
        <header>
            <h2>Article Title</h2>
            <p>Published on <time datetime="2023-10-01">October 1, 2023</time></p>
        </header>
        
        <section>
            <h3>Introduction</h3>
            <p>Article content...</p>
        </section>
        
        <aside>
            <h4>Related Links</h4>
            <ul>
                <li><a href="#">Related article 1</a></li>
                <li><a href="#">Related article 2</a></li>
            </ul>
        </aside>
    </article>
</main>

<footer>
    <p>&copy; 2023 My Website. All rights reserved.</p>
</footer>
```

### Common Semantic Tags
- `<header>` - Introductory content
- `<nav>` - Navigation links
- `<main>` - Main content
- `<article>` - Self-contained composition
- `<section>` - Thematic grouping
- `<aside>` - Side content
- `<footer>` - Footer content
- `<figure>` & `<figcaption>` - Images with captions
- `<time>` - Date/time information

## Advanced Features

### HTML Entities
```html
<!-- Common special characters -->
&lt; <!-- Less than < -->
&gt; <!-- Greater than > -->
&amp; <!-- Ampersand & -->
&quot; <!-- Double quote " -->
&apos; <!-- Single quote ' -->
&copy; <!-- Copyright © -->
&reg; <!-- Registered trademark ® -->
&nbsp; <!-- Non-breaking space -->
```

### Iframes (Embedding Content)
```html
<!-- Embed another webpage -->
<iframe src="https://www.example.com" width="600" height="400" title="Example Website"></iframe>

<!-- Embed YouTube video -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/VIDEO_ID" frameborder="0" allowfullscreen></iframe>

<!-- Embed Google Map -->
<iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3024.1234567890!2d-74.005941!3d40.712784!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zNDDCsDQyJzQ2LjAiTiA3NMKwMDAnMjEuNCJX!5e0!3m2!1sen!2sus!4v1234567890" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
```

### Audio & Video
```html
<!-- Audio player -->
<audio controls>
    <source src="audio.mp3" type="audio/mpeg">
    <source src="audio.ogg" type="audio/ogg">
    Your browser does not support the audio element.
</audio>

<!-- Video player -->
<video controls width="600">
    <source src="video.mp4" type="video/mp4">
    <source src="video.webm" type="video/webm">
    Your browser does not support the video tag.
</video>

<!-- Video with poster image -->
<video controls poster="thumbnail.jpg">
    <source src="video.mp4" type="video/mp4">
</video>
```

### Data Attributes
```html
<div id="user" data-user-id="123" data-role="admin" data-registration-date="2023-01-15">
    User information
</div>

<!-- Access with JavaScript:
const user = document.getElementById('user');
console.log(user.dataset.userId); // "123"
-->
```

### Details & Summary
```html
<details>
    <summary>Click to expand</summary>
    <p>This content is hidden by default and shown when clicked.</p>
</details>

<details open>
    <summary>Already expanded</summary>
    <p>This content is visible by default.</p>
</details>
```

### Progress & Meter
```html
<!-- Progress bar -->
<label for="file">Download progress:</label>
<progress id="file" value="70" max="100">70%</progress>

<!-- Meter element -->
<label for="fuel">Fuel level:</label>
<meter id="fuel" min="0" max="100" low="33" high="66" optimum="80" value="50">50/100</meter>
```

## Best Practices

### Accessibility
```html
<!-- Good: Proper label association -->
<label for="username">Username:</label>
<input type="text" id="username" name="username">

<!-- Good: Alt text for images -->
<img src="logo.jpg" alt="Company Logo">

<!-- Good: Semantic headings -->
<h1>Main Title</h1>
<h2>Section Title</h2>
<h3>Subsection Title</h3>

<!-- Good: ARIA labels when needed -->
<button aria-label="Close menu">X</button>
```

### SEO Optimization
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Free web development tutorials and resources">
    <meta name="keywords" content="HTML, CSS, JavaScript, web development">
    <meta name="author" content="Your Name">
    <title>Complete HTML Guide - Learn Web Development</title>
    
    <!-- Open Graph tags for social media -->
    <meta property="og:title" content="Complete HTML Guide">
    <meta property="og:description" content="Learn HTML from beginner to advanced">
    <meta property="og:image" content="thumbnail.jpg">
</head>
```

### Performance
```html
<!-- Lazy loading images -->
<img src="image.jpg" alt="Description" loading="lazy">

<!-- Lazy loading iframes -->
<iframe src="content.html" loading="lazy"></iframe>

<!-- Preload important resources -->
<link rel="preload" href="font.woff2" as="font" type="font/woff2" crossorigin>

<!-- Defer non-critical JavaScript -->
<script src="script.js" defer></script>
```

### Validation
Always validate your HTML using:
- W3C Validator: https://validator.w3.org/
- Browser developer tools
- HTML linters in your code editor

### Complete Example Page
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <style>
        /* Basic CSS for demonstration */
        body { font-family: Arial, sans-serif; margin: 0; padding: 20px; }
        nav { background: #333; padding: 1rem; }
        nav a { color: white; margin-right: 1rem; text-decoration: none; }
    </style>
</head>
<body>
    <header>
        <h1>John Doe - Web Developer</h1>
        <nav>
            <a href="#about">About</a>
            <a href="#projects">Projects</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <main>
        <section id="about">
            <h2>About Me</h2>
            <p>I'm a passionate web developer with 5 years of experience.</p>
            <img src="profile.jpg" alt="John Doe profile picture" width="200">
        </section>

        <section id="projects">
            <h2>My Projects</h2>
            <article>
                <h3>E-commerce Website</h3>
                <p>Built with HTML, CSS, and JavaScript.</p>
            </article>
            <article>
                <h3>Weather App</h3>
                <p>Real-time weather application using APIs.</p>
            </article>
        </section>

        <section id="contact">
            <h2>Contact Me</h2>
            <form>
                <label for="name">Name:</label>
                <input type="text" id="name" name="name" required>
                
                <label for="email">Email:</label>
                <input type="email" id="email" name="email" required>
                
                <label for="message">Message:</label>
                <textarea id="message" name="message" rows="4" required></textarea>
                
                <button type="submit">Send Message</button>
            </form>
        </section>
    </main>

    <footer>
        <p>&copy; 2023 John Doe. All rights reserved.</p>
        <p>Email: <a href="mailto:john@example.com">john@example.com</a></p>
    </footer>
</body>
</html>
```
Remember: Practice is key! Build small projects and gradually increase complexity.