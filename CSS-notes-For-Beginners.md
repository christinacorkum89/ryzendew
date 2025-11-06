# COMPLETE CSS GUIDE FOR BEGINNERS

## Table of Contents
1. What is CSS?
2. CSS Syntax
3. Selectors
4. Colors
5. Backgrounds
6. Box Model
7. Typography
8. Layout & Display
9. Positioning
10. Flexbox
11. CSS Grid
12. Responsive Design
13. Transitions & Animations
14. Best Practices

# 1. WHAT IS CSS?

CSS (Cascading Style Sheets) is a stylesheet language used to describe the presentation of HTML documents. It controls how web pages look - colors, layouts, fonts, spacing, etc.

### Three Ways to Add CSS:

**External CSS (Recommended):**
```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

**Internal CSS:**
```html
<head>
    <style>
        body { background-color: lightblue; }
    </style>
</head>
```

**Inline CSS:**
```html
<h1 style="color:blue;">Heading</h1>
```

## 2. CSS SYNTAX

```css
selector {
    property: value;
    property: value;
}
```

**Example:**
```css
h1 {
    color: navy;
    font-size: 24px;
    text-align: center;
}
```

## 3. SELECTORS

### Basic Selectors:
```css
/* Element selector */
p { color: red; }

/* Class selector */
.my-class { font-weight: bold; }

/* ID selector */
#my-id { background: yellow; }

/* Universal selector */
* { margin: 0; padding: 0; }
```

### Combination Selectors:
```css
/* Descendant selector */
div p { color: blue; }

/* Child selector */
div > p { font-size: 18px; }

/* Adjacent sibling selector */
h1 + p { margin-top: 0; }

/* Attribute selector */
a[target="_blank"] { color: purple; }
input[type="text"] { border: 1px solid #ccc; }
```

### Pseudo-classes:
```css
/* Link states */
a:link { color: blue; }
a:visited { color: purple; }
a:hover { color: red; }
a:active { color: green; }

/* Form states */
input:focus { border-color: blue; }
input:disabled { opacity: 0.5; }

/* Structural */
li:first-child { font-weight: bold; }
li:last-child { border-bottom: none; }
li:nth-child(odd) { background: #f0f0f0; }
```

### Pseudo-elements:
```css
p::first-line { font-weight: bold; }
p::first-letter { font-size: 200%; }
p::before { content: ">> "; }
p::after { content: " <<"; }
```

## 4. COLORS

### Color Formats:
```css
/* Named colors */
color: red;
color: blue;

/* Hexadecimal */
color: #ff0000;        /* red */
color: #00ff00;        /* green */
color: #0000ff;        /* blue */
color: #ff000080;      /* red with 50% opacity */

/* RGB */
color: rgb(255, 0, 0);        /* red */
color: rgba(255, 0, 0, 0.5);  /* red with 50% opacity */

/* HSL */
color: hsl(0, 100%, 50%);        /* red */
color: hsla(0, 100%, 50%, 0.5);  /* red with 50% opacity */
```

### Color Properties:
```css
.element {
    color: #333;                    /* Text color */
    background-color: #f0f0f0;      /* Background color */
    border-color: red;              /* Border color */
    outline-color: blue;            /* Outline color */
}
```

## 5. BACKGROUNDS

```css
.element {
    /* Basic background */
    background-color: #f0f0f0;
    
    /* Background image */
    background-image: url('image.jpg');
    
    /* Background repeat */
    background-repeat: no-repeat;    /* no-repeat, repeat, repeat-x, repeat-y */
    
    /* Background position */
    background-position: center center;  /* x-position y-position */
    
    /* Background size */
    background-size: cover;          /* cover, contain, or specific dimensions */
    
    /* Multiple backgrounds */
    background: 
        url('image1.jpg') no-repeat center center,
        url('image2.jpg') repeat-x top left;
    
    /* Gradient background */
    background: linear-gradient(to right, red, blue);
    background: radial-gradient(circle, red, blue);
}
```

## 6. BOX MODEL

Every element is represented as a rectangular box with:

### Box Model Properties:
```css
.element {
    /* Content dimensions */
    width: 300px;
    height: 200px;
    
    /* Padding - space inside border */
    padding: 20px;                  /* all sides */
    padding: 10px 20px;             /* top/bottom left/right */
    padding: 10px 20px 15px 25px;   /* top right bottom left */
    
    /* Border - around padding */
    border: 2px solid black;        /* width style color */
    border-width: 1px 2px 3px 4px;
    border-style: solid dashed dotted double;
    border-color: red green blue yellow;
    border-radius: 10px;            /* rounded corners */
    
    /* Margin - space outside border */
    margin: 20px;                   /* all sides */
    margin: 0 auto;                 /* center horizontally */
    
    /* Box sizing */
    box-sizing: content-box;        /* default - width/height = content only */
    box-sizing: border-box;         /* width/height includes padding + border */
}
```

### Box Model Example:
```css
.box {
    width: 200px;
    height: 100px;
    padding: 20px;
    border: 5px solid black;
    margin: 15px;
    box-sizing: border-box;
}
/* Total width = 200px (includes padding + border) */
/* Total space occupied = 200px + 30px margin = 230px */
```

## 7. TYPOGRAPHY

### Font Properties:
```css
.text {
    /* Font family */
    font-family: Arial, sans-serif;  /* font stack */
    font-family: "Times New Roman", serif;
    
    /* Font size */
    font-size: 16px;
    font-size: 1rem;                /* relative to root */
    font-size: 1em;                 /* relative to parent */
    
    /* Font weight */
    font-weight: normal;            /* normal, bold, 100-900 */
    
    /* Font style */
    font-style: normal;             /* normal, italic, oblique */
    
    /* Line height */
    line-height: 1.5;               /* unitless - multiplies font size */
    
    /* Text alignment */
    text-align: left;               /* left, right, center, justify */
    
    /* Text decoration */
    text-decoration: none;          /* none, underline, overline, line-through */
    
    /* Text transform */
    text-transform: none;           /* none, capitalize, uppercase, lowercase */
    
    /* Letter and word spacing */
    letter-spacing: 1px;
    word-spacing: 2px;
    
    /* Text shadow */
    text-shadow: 2px 2px 4px rgba(0,0,0,0.5);  /* x-offset y-offset blur color */
}
```

### Web Fonts:
```css
/* Import from Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Roboto:wght@400;700&display=swap');

.element {
    font-family: 'Roboto', sans-serif;
}

/* Self-hosted fonts */
@font-face {
    font-family: 'MyFont';
    src: url('myfont.woff2') format('woff2'),
         url('myfont.woff') format('woff');
}
```

## 8. LAYOUT & DISPLAY

### Display Property:
```css
/* Block - takes full width, new line */
.block-element {
    display: block;
    width: 100%;  /* can set width/height */
    height: 100px;
}

/* Inline - takes only needed width, flows with text */
.inline-element {
    display: inline;
    /* width/height have no effect */
}

/* Inline-block - flows like inline but respects width/height */
.inline-block-element {
    display: inline-block;
    width: 100px;
    height: 50px;
}

/* None - completely removed from layout */
.hidden-element {
    display: none;
}

/* Flex - for flexible layouts */
.flex-container {
    display: flex;
}

/* Grid - for 2D layouts */
.grid-container {
    display: grid;
}
```

### Visibility:
```css
.visible {
    visibility: visible;    /* element is visible */
}

.hidden {
    visibility: hidden;     /* element is hidden but space is reserved */
}
```

## 9. POSITIONING

### Position Property:
```css
/* Static - default, normal flow */
.static {
    position: static;
    /* top, right, bottom, left have no effect */
}

/* Relative - positioned relative to normal position */
.relative {
    position: relative;
    top: 10px;
    left: 20px;
    /* other content not affected */
}

/* Absolute - positioned relative to nearest positioned ancestor */
.absolute {
    position: absolute;
    top: 0;
    right: 0;
    /* removed from normal flow */
}

/* Fixed - positioned relative to viewport */
.fixed {
    position: fixed;
    bottom: 20px;
    right: 20px;
    /* stays in place during scroll */
}

/* Sticky - hybrid of relative and fixed */
.sticky {
    position: sticky;
    top: 0;
    /* acts relative until scrolled to threshold, then fixed */
}
```

### Z-index:
```css
.element {
    position: relative;
    z-index: 10;  /* higher z-index appears on top */
}
```

## 10. FLEXBOX

### Flex Container:
```css
.flex-container {
    display: flex;
    
    /* Direction */
    flex-direction: row;            /* row, row-reverse, column, column-reverse */
    
    /* Wrapping */
    flex-wrap: nowrap;              /* nowrap, wrap, wrap-reverse */
    
    /* Justify content - main axis alignment */
    justify-content: flex-start;    /* flex-start, flex-end, center, space-between, space-around, space-evenly */
    
    /* Align items - cross axis alignment */
    align-items: stretch;           /* stretch, flex-start, flex-end, center, baseline */
    
    /* Align content - for multi-line flex containers */
    align-content: stretch;         /* same values as justify-content */
    
    /* Gap */
    gap: 10px;                      /* space between items */
    row-gap: 10px;
    column-gap: 20px;
}
```

### Flex Items:
```css
.flex-item {
    /* Grow ability */
    flex-grow: 0;                   /* can grow if needed */
    
    /* Shrink ability */
    flex-shrink: 1;                 /* can shrink if needed */
    
    /* Initial size */
    flex-basis: auto;               /* default size before growing/shrinking */
    
    /* Shorthand */
    flex: 1;                        /* flex-grow flex-shrink flex-basis */
    flex: 0 1 auto;                 /* default */
    
    /* Self alignment */
    align-self: auto;               /* overrides container's align-items */
    
    /* Order */
    order: 0;                       /* display order (not source order) */
}
```

### Flexbox Example:
```css
.container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
}

.item {
    flex: 1;
    padding: 20px;
}

.item-large {
    flex: 2;  /* takes twice the space */
}
```

## 11. CSS GRID

### Grid Container:
```css
.grid-container {
    display: grid;
    
    /* Template definitions */
    grid-template-columns: 1fr 1fr 1fr;        /* 3 equal columns */
    grid-template-rows: 100px auto 200px;      /* row sizes */
    grid-template-areas: 
        "header header header"
        "sidebar content content"
        "footer footer footer";
    
    /* Gap */
    gap: 20px;
    row-gap: 10px;
    column-gap: 30px;
    
    /* Alignment */
    justify-items: stretch;         /* start, end, center, stretch */
    align-items: stretch;           /* start, end, center, stretch */
    justify-content: start;         /* start, end, center, stretch, space-around, space-between, space-evenly */
    align-content: start;           /* same as justify-content */
    
    /* Auto placement */
    grid-auto-flow: row;            /* row, column, dense */
    grid-auto-columns: 100px;       /* size for auto-generated columns */
    grid-auto-rows: 100px;          /* size for auto-generated rows */
}
```

### Grid Items:
```css
.grid-item {
    /* Placement by line numbers */
    grid-column: 1 / 3;            /* start at line 1, end at line 3 */
    grid-row: 1 / 2;               /* start at line 1, end at line 2 */
    
    /* Placement by area name */
    grid-area: header;
    
    /* Self alignment */
    justify-self: stretch;          /* start, end, center, stretch */
    align-self: stretch;            /* start, end, center, stretch */
}
```

### Grid Functions:
```css
.container {
    /* Repeat function */
    grid-template-columns: repeat(3, 1fr);          /* 3 equal columns */
    grid-template-columns: repeat(auto-fit, 200px); /* auto-fit columns */
    
    /* Minmax function */
    grid-template-columns: 200px minmax(100px, 1fr);
    
    /* Fractional units */
    grid-template-columns: 1fr 2fr 1fr;  /* middle column takes 2/4 space */
}
```

### Grid Example:
```css
.container {
    display: grid;
    grid-template-columns: 200px 1fr;
    grid-template-rows: 80px 1fr 60px;
    grid-template-areas: 
        "header header"
        "sidebar content"
        "footer footer";
    height: 100vh;
    gap: 10px;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.content { grid-area: content; }
.footer { grid-area: footer; }
```

## 12. RESPONSIVE DESIGN

### Media Queries:
```css
/* Mobile First Approach */

/* Base styles (mobile) */
.container {
    width: 100%;
    padding: 10px;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        width: 750px;
        margin: 0 auto;
    }
}

/* Desktop */
@media (min-width: 992px) {
    .container {
        width: 970px;
    }
}

/* Large Desktop */
@media (min-width: 1200px) {
    .container {
        width: 1170px;
    }
}
```

### Responsive Units:
```css
.element {
    /* Relative units */
    width: 80%;                    /* percentage of parent */
    font-size: 1.2em;              /* relative to parent font size */
    font-size: 1.5rem;             /* relative to root font size */
    
    /* Viewport units */
    width: 100vw;                  /* 100% of viewport width */
    height: 100vh;                 /* 100% of viewport height */
    font-size: 2vmin;              /* 2% of viewport smaller dimension */
    
    /* Container queries (modern) */
    container-type: inline-size;
}

@container (min-width: 400px) {
    .element {
        /* Styles when container is at least 400px wide */
    }
}
```

### Responsive Images:
```css
img {
    max-width: 100%;      /* never wider than container */
    height: auto;         /* maintain aspect ratio */
}

.responsive-bg {
    background-image: url('small.jpg');
}

@media (min-width: 768px) {
    .responsive-bg {
        background-image: url('large.jpg');
    }
}
```

## 13. TRANSITIONS & ANIMATIONS

### Transitions:
```css
.element {
    /* Single property */
    transition: color 0.3s ease;
    
    /* Multiple properties */
    transition: all 0.3s ease;
    transition: color 0.3s ease, background 0.5s ease-in-out;
    
    /* Individual properties */
    transition-property: color, background;
    transition-duration: 0.3s, 0.5s;
    transition-timing-function: ease, ease-in-out;
    transition-delay: 0s, 0.1s;
}

.element:hover {
    color: red;
    background: yellow;
}
```

### Animations:
```css
/* Define animation */
@keyframes slideIn {
    0% {
        transform: translateX(-100%);
        opacity: 0;
    }
    100% {
        transform: translateX(0);
        opacity: 1;
    }
}

@keyframes bounce {
    0%, 100% {
        transform: translateY(0);
    }
    50% {
        transform: translateY(-20px);
    }
}

/* Apply animation */
.element {
    animation: slideIn 1s ease forwards;
    
    /* Individual properties */
    animation-name: bounce;
    animation-duration: 1s;
    animation-timing-function: ease;
    animation-delay: 0s;
    animation-iteration-count: infinite;
    animation-direction: normal;
    animation-fill-mode: both;
    animation-play-state: running;
}
```

### Transform Property:
```css
.element {
    /* 2D Transforms */
    transform: translateX(100px);     /* move horizontally */
    transform: translateY(50px);      /* move vertically */
    transform: translate(100px, 50px); /* move both */
    transform: rotate(45deg);         /* rotate */
    transform: scale(1.5);            /* scale */
    transform: scaleX(2);             /* scale horizontally */
    transform: skew(10deg, 5deg);     /* skew */
    
    /* 3D Transforms */
    transform: rotateX(45deg);
    transform: rotateY(45deg);
    transform: translateZ(100px);
    transform: perspective(500px) rotateX(45deg);
    
    /* Multiple transforms */
    transform: translate(100px, 50px) rotate(45deg) scale(1.2);
    
    /* Transform origin */
    transform-origin: center center;  /* x-position y-position */
}
```

## 14. CSS BEST PRACTICES

### Organization:
```css
/* 1. Use consistent naming */
/* BEM Methodology */
.block { }
.block__element { }
.block--modifier { }

/* 2. Group related properties */
.selector {
    /* Positioning */
    position: relative;
    top: 0;
    left: 0;
    z-index: 10;
    
    /* Box model */
    display: block;
    width: 100%;
    padding: 20px;
    margin: 0 auto;
    
    /* Typography */
    font-family: Arial, sans-serif;
    font-size: 16px;
    line-height: 1.5;
    
    /* Colors */
    color: #333;
    background-color: #fff;
    
    /* Other */
    border: 1px solid #ccc;
    border-radius: 5px;
}
```

### CSS Variables:
```css
:root {
    /* Color palette */
    --primary-color: #3498db;
    --secondary-color: #2ecc71;
    --text-color: #333;
    --bg-color: #fff;
    
    /* Spacing */
    --spacing-xs: 5px;
    --spacing-sm: 10px;
    --spacing-md: 20px;
    --spacing-lg: 40px;
    
    /* Typography */
    --font-size-sm: 14px;
    --font-size-md: 16px;
    --font-size-lg: 24px;
    
    /* Breakpoints */
    --breakpoint-mobile: 768px;
    --breakpoint-tablet: 992px;
}

.element {
    color: var(--primary-color);
    padding: var(--spacing-md);
    font-size: var(--font-size-md);
}
```

### Responsive Tips:
```css
/* Mobile First */
.container {
    /* Base mobile styles */
    padding: 10px;
}

@media (min-width: 768px) {
    .container {
        /* Tablet styles */
        padding: 20px;
    }
}

/* Use relative units */
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
}

.text {
    font-size: clamp(1rem, 2.5vw, 2rem); /* fluid typography */
}
```

### Performance:
```css
/* Efficient selectors */
/* Good */
.nav-item { }
#header { }
input[type="text"] { }

/* Avoid */
div ul li a { }                    /* too specific */
.container * { }                   /* universal selector */
```

This comprehensive guide covers all fundamental CSS concepts with practical examples. Practice each section by creating HTML files and applying these CSS rules to see how they work in real scenarios.