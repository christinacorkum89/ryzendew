# CSS Methodologies Complete Guide: BEM & SMACSS

## Table of Contents
- [Introduction to CSS Methodologies](#introduction-to-css-methodologies)
- [BEM (Block Element Modifier)](#bem-block-element-modifier)
  - [Core Concepts](#bem-core-concepts)
  - [Naming Convention](#bem-naming-convention)
  - [Basic Examples](#bem-basic-examples)
  - [Advanced BEM Patterns](#bem-advanced-patterns)
  - [BEM with Preprocessors](#bem-with-preprocessors)
  - [BEM Best Practices](#bem-best-practices)
- [SMACSS (Scalable and Modular Architecture for CSS)](#smacss-scalable-and-modular-architecture-for-css)
  - [Core Principles](#smacss-core-principles)
  - [Five Categories](#smacss-five-categories)
  - [SMACSS Examples](#smacss-examples)
  - [Advanced SMACSS](#smacss-advanced)
  - [SMACSS Best Practices](#smacss-best-practices)
- [Methodology Comparison](#methodology-comparison)
- [Real-World Implementation](#real-world-implementation)
- [Best Practices](#best-practices)

## Introduction to CSS Methodologies

### What are CSS Methodologies?
CSS methodologies are systematic approaches to writing and organizing CSS code that make it more maintainable, scalable, and predictable.

### Why Use CSS Methodologies?
- **Maintainability**: Easier to update and modify code
- **Scalability**: Works well in large projects and teams
- **Predictability**: Consistent naming and structure
- **Reusability**: Components can be reused across projects
- **Collaboration**: Multiple developers can work together efficiently

### Common Problems CSS Methodologies Solve
1. **Specificity Wars**: `!important` and selector conflicts
2. **Naming Conflicts**: Class name collisions
3. **Unmaintainable Code**: CSS that grows uncontrollably
4. **Poor Organization**: No clear structure or system

## BEM (Block Element Modifier)

### What is BEM?
BEM stands for Block, Element, Modifier - a naming methodology that creates a clear relationship between HTML and CSS.

### Core Concepts

#### Block
A standalone entity that is meaningful on its own.
- Examples: `header`, `menu`, `search-form`
- Can be nested inside other blocks

#### Element
A part of a block that has no standalone meaning.
- Examples: `menu__item`, `search-form__input`
- Always belongs to a block

#### Modifier
A flag on a block or element that changes appearance or behavior.
- Examples: `menu--dark`, `button--large`, `menu__item--active`

### BEM Naming Convention

#### Basic Syntax
```
.block {}
.block__element {}
.block--modifier {}
.block__element--modifier {}
```

#### Rules
1. **Use lowercase letters**
2. **Separate words with a single hyphen** (`my-block`)
3. **Separate elements with double underscore** (`block__element`)
4. **Separate modifiers with double dash** (`block--modifier`)

### Basic Examples

#### Simple Button Component
```html
<!-- Block -->
<button class="button">
    Click me
</button>

<!-- Block with modifier -->
<button class="button button--primary">
    Primary Button
</button>

<!-- Block with multiple modifiers -->
<button class="button button--large button--disabled">
    Large Disabled Button
</button>
```

```css
/* Block */
.button {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-family: inherit;
}

/* Modifiers */
.button--primary {
    background-color: #007bff;
    color: white;
}

.button--large {
    padding: 15px 30px;
    font-size: 1.2rem;
}

.button--disabled {
    opacity: 0.6;
    cursor: not-allowed;
}
```

#### Card Component
```html
<!-- Block -->
<div class="card">
    <!-- Element -->
    <img class="card__image" src="image.jpg" alt="Card image">
    
    <!-- Element -->
    <div class="card__content">
        <!-- Element -->
        <h3 class="card__title">Card Title</h3>
        
        <!-- Element -->
        <p class="card__description">Card description text goes here.</p>
        
        <!-- Element -->
        <button class="card__button">Learn More</button>
    </div>
</div>

<!-- Card with modifier -->
<div class="card card--featured">
    <img class="card__image" src="featured.jpg" alt="Featured card">
    <div class="card__content">
        <h3 class="card__title">Featured Card</h3>
        <p class="card__description">This is a featured card.</p>
        <button class="card__button card__button--primary">Featured Button</button>
    </div>
</div>
```

```css
/* Block */
.card {
    border: 1px solid #ddd;
    border-radius: 8px;
    overflow: hidden;
    background: white;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

/* Elements */
.card__image {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.card__content {
    padding: 20px;
}

.card__title {
    margin: 0 0 10px 0;
    font-size: 1.5rem;
    color: #333;
}

.card__description {
    margin: 0 0 15px 0;
    color: #666;
    line-height: 1.5;
}

.card__button {
    padding: 8px 16px;
    border: 1px solid #007bff;
    background: transparent;
    color: #007bff;
    border-radius: 4px;
    cursor: pointer;
}

/* Modifiers */
.card--featured {
    border-color: #007bff;
    box-shadow: 0 4px 8px rgba(0,123,255,0.2);
}

.card__button--primary {
    background: #007bff;
    color: white;
}
```

#### Navigation Menu
```html
<!-- Block -->
<nav class="menu">
    <!-- Element -->
    <ul class="menu__list">
        <!-- Element with modifier -->
        <li class="menu__item menu__item--active">
            <a class="menu__link" href="#">Home</a>
        </li>
        
        <!-- Element -->
        <li class="menu__item">
            <a class="menu__link" href="#">About</a>
        </li>
        
        <!-- Element with modifier -->
        <li class="menu__item menu__item--disabled">
            <a class="menu__link" href="#">Services</a>
        </li>
        
        <!-- Element -->
        <li class="menu__item">
            <a class="menu__link" href="#">Contact</a>
        </li>
    </ul>
</nav>

<!-- Menu with modifier -->
<nav class="menu menu--vertical">
    <ul class="menu__list">
        <li class="menu__item menu__item--active">
            <a class="menu__link" href="#">Home</a>
        </li>
        <li class="menu__item">
            <a class="menu__link" href="#">About</a>
        </li>
    </ul>
</nav>
```

```css
/* Block */
.menu {
    background: #f8f9fa;
    padding: 0;
}

/* Elements */
.menu__list {
    list-style: none;
    margin: 0;
    padding: 0;
    display: flex;
}

.menu__item {
    margin: 0;
}

.menu__link {
    display: block;
    padding: 12px 20px;
    text-decoration: none;
    color: #333;
    transition: background-color 0.3s;
}

.menu__link:hover {
    background-color: #e9ecef;
}

/* Modifiers */
.menu--vertical .menu__list {
    flex-direction: column;
}

.menu__item--active .menu__link {
    background-color: #007bff;
    color: white;
}

.menu__item--disabled .menu__link {
    color: #6c757d;
    cursor: not-allowed;
}

.menu__item--disabled .menu__link:hover {
    background-color: transparent;
}
```

### Advanced BEM Patterns

#### Mixes (Combining Blocks)
```html
<!-- Mix: Button block inside Card block -->
<div class="card">
    <div class="card__content">
        <h3 class="card__title">Card with Button</h3>
        <!-- This button uses both card__button and button classes -->
        <button class="card__button button button--primary">
            Click Me
        </button>
    </div>
</div>

<!-- Mix: Different contexts -->
<header class="header">
    <!-- Same button block, different context -->
    <button class="button header__button">Header Button</button>
</header>

<footer class="footer">
    <!-- Same button block, different context -->
    <button class="button footer__button">Footer Button</button>
</footer>
```

```css
/* Button block (reusable) */
.button {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-family: inherit;
}

.button--primary {
    background: #007bff;
    color: white;
}

/* Card element */
.card__button {
    margin-top: 15px;
}

/* Header element */
.header__button {
    background: transparent;
    border: 1px solid white;
    color: white;
}

/* Footer element */
.footer__button {
    background: #6c757d;
    color: white;
}
```

#### Element Modifiers with Boolean and Key-Value
```html
<!-- Boolean modifier (on/off) -->
<div class="search-form search-form--expanded">
    <input class="search-form__input" type="text">
    <button class="search-form__button search-form__button--submit">
        Search
    </button>
</div>

<!-- Key-value modifier (property-value) -->
<div class="product-card product-card--theme-dark product-card--size-large">
    <h3 class="product-card__title">Product Name</h3>
    <p class="product-card__description">Product description</p>
</div>
```

```css
/* Boolean modifier */
.search-form--expanded {
    width: 100%;
}

.search-form--expanded .search-form__input {
    width: 300px;
}

/* Key-value modifiers */
.product-card--theme-dark {
    background: #333;
    color: white;
}

.product-card--theme-light {
    background: white;
    color: #333;
}

.product-card--size-small {
    padding: 10px;
}

.product-card--size-large {
    padding: 30px;
}
```

#### Nested Blocks
```html
<!-- Nested blocks -->
<div class="page">
    <header class="header page__header">
        <nav class="navigation header__navigation">
            <ul class="navigation__list">
                <li class="navigation__item">
                    <a class="navigation__link" href="#">Home</a>
                </li>
            </ul>
        </nav>
    </header>
    
    <main class="content page__content">
        <article class="article content__article">
            <h1 class="article__title">Article Title</h1>
            <p class="article__text">Article content...</p>
        </article>
    </main>
</div>
```

### BEM with Preprocessors

#### SASS/SCSS Example
```scss
// Button block with SASS
.button {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-family: inherit;
    transition: all 0.3s ease;

    // Element
    &__icon {
        margin-right: 8px;
    }

    // Modifiers
    &--primary {
        background: #007bff;
        color: white;

        &:hover {
            background: darken(#007bff, 10%);
        }
    }

    &--large {
        padding: 15px 30px;
        font-size: 1.2rem;
    }

    &--disabled {
        opacity: 0.6;
        cursor: not-allowed;
    }
}

// Card block with nested elements
.card {
    border: 1px solid #ddd;
    border-radius: 8px;
    overflow: hidden;

    &__image {
        width: 100%;
        height: 200px;
        object-fit: cover;
    }

    &__content {
        padding: 20px;
    }

    &__title {
        margin: 0 0 10px 0;
        font-size: 1.5rem;
    }

    &__description {
        margin: 0 0 15px 0;
        color: #666;
        line-height: 1.5;
    }

    // Modifier
    &--featured {
        border-color: #007bff;
        box-shadow: 0 4px 8px rgba(0,123,255,0.2);
    }
}
```

#### BEM with CSS Custom Properties
```css
/* Using CSS variables with BEM */
:root {
    --button-primary-bg: #007bff;
    --button-primary-text: white;
    --card-border-radius: 8px;
    --card-padding: 20px;
}

.button {
    padding: 10px 20px;
    border: none;
    border-radius: 4px;
    cursor: pointer;

    &--primary {
        background: var(--button-primary-bg);
        color: var(--button-primary-text);
    }
}

.card {
    border-radius: var(--card-border-radius);
    
    &__content {
        padding: var(--card-padding);
    }
}
```

### BEM Best Practices

#### Do's and Don'ts
```css
/* ✅ GOOD: Proper BEM */
.menu {}
.menu__item {}
.menu__item--active {}
.menu--vertical {}

/* ❌ BAD: Wrong naming */
.menu {}
.menu-item {}
.menuItem {}
.menu .item {}
.menu .active {}

/* ✅ GOOD: Independent blocks */
.button {}
.header__button {} /* Context-specific styling */

/* ❌ BAD: Over-nesting */
.header .navigation .menu .list .item .link {}

/* ✅ GOOD: Modifier usage */
.button--large {}
.button--disabled {}

/* ❌ BAD: Element without block */
.search-input {} /* Should be .search-form__input */
```

#### File Organization
```
styles/
├── blocks/              # BEM blocks
│   ├── _button.scss
│   ├── _card.scss
│   ├── _menu.scss
│   └── _form.scss
├── elements/            # Global elements
│   ├── _base.scss
│   └── _typography.scss
├── utilities/           # Utility classes
│   ├── _spacing.scss
│   └── _display.scss
└── main.scss           # Main import file
```

## SMACSS (Scalable and Modular Architecture for CSS)

### What is SMACSS?
SMACSS (pronounced "smacks") is a style guide for organizing CSS into five distinct categories, making it more modular and scalable.

### Core Principles

1. **Categorization**: CSS rules are divided into 5 categories
2. **Naming Convention**: Prefixes indicate category (`l-` for layout, `is-` for state)
3. **Depth of Applicability**: Minimize nesting depth
4. **Selector Performance**: Use efficient selectors

### Five Categories

#### 1. Base Rules
Default styles for single element selectors
- HTML elements: `html`, `body`, `h1`, `p`, `a`
- No classes or IDs
- Default styling

#### 2. Layout Rules
Divide the page into major sections
- Header, footer, sidebar, main content
- Grid systems
- Use `l-` prefix

#### 3. Module Rules
Reusable, modular components
- Navigation, dialog, carousel, widget
- Self-contained components
- No prefix needed

#### 4. State Rules
How modules or layouts look in particular states
- Hidden, expanded, active, error
- Use `is-` prefix
- Can override other rules

#### 5. Theme Rules
Look-and-feel of base, layout, or modules
- Color schemes, typography
- Separate theme files

### SMACSS Examples

#### Base Rules
```css
/* Base Rules - element selectors only */
html, body {
    margin: 0;
    padding: 0;
    font-family: 'Arial', sans-serif;
    line-height: 1.6;
    color: #333;
}

h1, h2, h3, h4, h5, h6 {
    margin: 0 0 1rem 0;
    font-weight: 600;
    line-height: 1.25;
}

a {
    color: #007bff;
    text-decoration: none;
}

a:hover {
    text-decoration: underline;
}

input, textarea, select {
    font-family: inherit;
    font-size: inherit;
    border: 1px solid #ddd;
    border-radius: 4px;
    padding: 8px 12px;
}

/* No classes or IDs in base rules! */
```

#### Layout Rules
```html
<!-- Layout structure -->
<div class="l-container">
    <header class="l-header">
        <div class="l-brand">Logo</div>
        <nav class="l-nav">Navigation</nav>
    </header>
    
    <div class="l-main">
        <aside class="l-sidebar">Sidebar</aside>
        <main class="l-content">Main Content</main>
    </div>
    
    <footer class="l-footer">Footer</footer>
</div>

<!-- Grid layout -->
<div class="l-grid l-grid--3col">
    <div class="l-grid__item">Item 1</div>
    <div class="l-grid__item">Item 2</div>
    <div class="l-grid__item">Item 3</div>
</div>
```

```css
/* Layout Rules - use l- prefix */
.l-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

.l-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 0;
    border-bottom: 1px solid #ddd;
}

.l-main {
    display: flex;
    gap: 2rem;
    margin: 2rem 0;
}

.l-sidebar {
    flex: 0 0 250px;
}

.l-content {
    flex: 1;
}

.l-footer {
    padding: 2rem 0;
    border-top: 1px solid #ddd;
    text-align: center;
}

/* Grid layout */
.l-grid {
    display: grid;
    gap: 1rem;
}

.l-grid--2col {
    grid-template-columns: repeat(2, 1fr);
}

.l-grid--3col {
    grid-template-columns: repeat(3, 1fr);
}

.l-grid--4col {
    grid-template-columns: repeat(4, 1fr);
}

.l-grid__item {
    background: #f8f9fa;
    padding: 1rem;
    border-radius: 4px;
}
```

#### Module Rules
```html
<!-- Module: Product Card -->
<div class="product-card">
    <img class="product-card__image" src="product.jpg" alt="Product">
    <div class="product-card__content">
        <h3 class="product-card__title">Product Name</h3>
        <p class="product-card__description">Product description</p>
        <div class="product-card__price">$99.99</div>
        <button class="product-card__button">Add to Cart</button>
    </div>
</div>

<!-- Module: Search Form -->
<form class="search-form">
    <input class="search-form__input" type="text" placeholder="Search...">
    <button class="search-form__button" type="submit">
        <span class="search-form__icon">🔍</span>
    </button>
</form>
```

```css
/* Module Rules - no prefix needed */
.product-card {
    border: 1px solid #ddd;
    border-radius: 8px;
    overflow: hidden;
    background: white;
    transition: box-shadow 0.3s ease;
}

.product-card:hover {
    box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.product-card__image {
    width: 100%;
    height: 200px;
    object-fit: cover;
}

.product-card__content {
    padding: 1rem;
}

.product-card__title {
    margin: 0 0 0.5rem 0;
    font-size: 1.25rem;
    color: #333;
}

.product-card__description {
    margin: 0 0 1rem 0;
    color: #666;
    line-height: 1.5;
}

.product-card__price {
    font-size: 1.5rem;
    font-weight: bold;
    color: #007bff;
    margin-bottom: 1rem;
}

.product-card__button {
    width: 100%;
    padding: 10px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1rem;
}

/* Search Form Module */
.search-form {
    display: flex;
    border: 1px solid #ddd;
    border-radius: 4px;
    overflow: hidden;
}

.search-form__input {
    flex: 1;
    border: none;
    padding: 10px;
    outline: none;
}

.search-form__button {
    background: #007bff;
    color: white;
    border: none;
    padding: 10px 15px;
    cursor: pointer;
}

.search-form__icon {
    font-size: 1rem;
}
```

#### State Rules
```html
<!-- State examples -->
<div class="product-card is-featured">
    <span class="product-card__badge is-visible">Featured</span>
    <!-- content -->
</div>

<div class="modal is-hidden">
    <div class="modal__content">
        <button class="modal__close is-active">×</button>
    </div>
</div>

<form class="search-form">
    <input class="search-form__input is-error" type="text">
    <div class="search-form__message is-visible">Error message</div>
</form>

<button class="button is-loading">Loading...</button>
<button class="button is-disabled">Disabled</button>
```

```css
/* State Rules - use is- prefix */
.is-hidden {
    display: none !important;
}

.is-visible {
    display: block !important;
}

.is-active {
    background: #007bff !important;
    color: white !important;
}

.is-error {
    border-color: #dc3545 !important;
    background-color: #f8d7da !important;
}

.is-success {
    border-color: #28a745 !important;
    background-color: #d4edda !important;
}

.is-loading {
    opacity: 0.6;
    cursor: wait !important;
}

.is-disabled {
    opacity: 0.5;
    cursor: not-allowed !important;
}

/* Module with state */
.product-card.is-featured {
    border-color: #ffc107;
    box-shadow: 0 4px 8px rgba(255,193,7,0.3);
}

.product-card__badge.is-visible {
    display: inline-block;
    background: #ffc107;
    color: #333;
    padding: 2px 8px;
    border-radius: 4px;
    font-size: 0.8rem;
}
```

#### Theme Rules
```css
/* Theme Rules - override default styling */
/* Default theme (light) */
:root {
    --primary-color: #007bff;
    --background-color: #ffffff;
    --text-color: #333333;
    --border-color: #dddddd;
}

/* Dark theme */
.theme-dark {
    --primary-color: #0d6efd;
    --background-color: #1a1a1a;
    --text-color: #ffffff;
    --border-color: #444444;
}

/* Apply theme to base elements */
body {
    background-color: var(--background-color);
    color: var(--text-color);
}

/* Apply theme to modules */
.product-card {
    background: var(--background-color);
    border-color: var(--border-color);
}

.button {
    background: var(--primary-color);
}

/* High contrast theme */
.theme-high-contrast {
    --primary-color: #000000;
    --background-color: #ffffff;
    --text-color: #000000;
    --border-color: #000000;
}
```

### Advanced SMACSS

#### Subclassing Modules
```css
/* Base module */
.media {
    display: flex;
    gap: 1rem;
    align-items: flex-start;
}

.media__image {
    flex: 0 0 auto;
}

.media__content {
    flex: 1;
}

/* Subclassed module */
.media--reverse {
    flex-direction: row-reverse;
}

.media--vertical {
    flex-direction: column;
}

.media--center {
    align-items: center;
}

/* Using subclasses */
<div class="media media--reverse">
    <img class="media__image" src="..." alt="...">
    <div class="media__content">Content</div>
</div>
```

#### Contextual Styling
```css
/* Module in different contexts */
.product-card {
    /* Default styles */
}

/* Contextual styling */
.l-sidebar .product-card {
    padding: 0.5rem;
    font-size: 0.9rem;
}

.l-featured .product-card {
    border: 2px solid #007bff;
}

/* Using data attributes for context */
[data-theme="dark"] .product-card {
    background: #333;
    color: white;
}
```

#### SMACSS with CSS Grid
```css
/* Layout module with grid */
.l-app {
    display: grid;
    grid-template-areas: 
        "header header"
        "sidebar main"
        "footer footer";
    grid-template-columns: 250px 1fr;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

.l-header { grid-area: header; }
.l-sidebar { grid-area: sidebar; }
.l-main { grid-area: main; }
.l-footer { grid-area: footer; }

/* State variations */
.l-app.is-collapsed {
    grid-template-columns: 60px 1fr;
}

.l-app.is-fullscreen .l-sidebar {
    display: none;
}

.l-app.is-fullscreen {
    grid-template-columns: 1fr;
    grid-template-areas: 
        "header"
        "main"
        "footer";
}
```

### SMACSS Best Practices

#### File Organization
```
css/
├── base/
│   ├── _reset.scss
│   ├── _typography.scss
│   └── _elements.scss
├── layout/
│   ├── _grid.scss
│   ├── _header.scss
│   ├── _footer.scss
│   └── _navigation.scss
├── modules/
│   ├── _buttons.scss
│   ├── _forms.scss
│   ├── _cards.scss
│   └── _modals.scss
├── state/
│   ├── _state.scss
│   └── _animations.scss
├── theme/
│   ├── _default.scss
│   └── _dark.scss
└── main.scss
```

#### main.scss
```scss
// Base
@import 'base/reset';
@import 'base/typography';
@import 'base/elements';

// Layout
@import 'layout/grid';
@import 'layout/header';
@import 'layout/footer';
@import 'layout/navigation';

// Modules
@import 'modules/buttons';
@import 'modules/forms';
@import 'modules/cards';
@import 'modules/modals';

// State
@import 'state/state';
@import 'state/animations';

// Theme
@import 'theme/default';
```

#### Naming Convention Guidelines
```css
/* ✅ GOOD SMACSS */
.l-header {}          /* Layout */
.product-card {}      /* Module */
.is-hidden {}         /* State */
.theme-dark {}        /* Theme */

/* ❌ BAD SMACSS */
.header {}            /* Could be layout or module? */
.hidden {}            /* No state prefix */
.dark-theme {}        /* No theme prefix */

/* ✅ GOOD: Clear categorization */
.l-grid {}            /* Layout grid system */
.navigation {}        /* Navigation module */
.is-expanded {}       /* State */
.t-high-contrast {}   /* Theme */

/* ✅ GOOD: Module subclasses */
.media {}
.media--reverse {}
.media--vertical {}

/* ❌ BAD: Overly specific */
.header .navigation .menu .item {}
```

## Methodology Comparison

### BEM vs SMACSS

| Aspect | BEM | SMACSS |
|--------|-----|--------|
| **Focus** | Naming convention | Architectural framework |
| **Structure** | Block__Element--Modifier | Base, Layout, Module, State, Theme |
| **Learning Curve** | Low | Moderate |
| **Flexibility** | Strict naming | Flexible categorization |
| **File Organization** | Block-based | Category-based |
| **Team Size** | Good for all sizes | Better for larger teams |

### When to Use Which

#### Use BEM When:
- You want a strict, predictable naming convention
- Working with component-based frameworks (React, Vue)
- Team prefers clear, self-documenting class names
- Project has many reusable components

#### Use SMACSS When:
- Building large, complex applications
- Need clear separation of concerns
- Working with multiple themes
- Team understands CSS architecture principles

### Combining Both Methodologies

```css
/* SMACSS categories with BEM naming */

/* Base (SMACSS) - no BEM needed */
html, body, button, input {}

/* Layout (SMACSS) with BEM-like naming */
.l-container {}
.l-header {}
.l-main {}
.l-sidebar {}
.l-footer {}

/* Modules (SMACSS) with BEM naming */
.product-card {}           /* Block */
.product-card__image {}    /* Element */
.product-card__title {}    /* Element */
.product-card--featured {} /* Modifier */

/* State (SMACSS) */
.is-hidden {}
.is-active {}
.is-loading {}

/* Theme (SMACSS) */
.theme-dark {}
.theme-light {}
```

## Real-World Implementation

### E-commerce Product Page
```html
<!DOCTYPE html>
<html lang="en" class="theme-light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Product Page</title>
    <style>
        /* Base Rules */
        * { box-sizing: border-box; }
        body { margin: 0; font-family: Arial, sans-serif; line-height: 1.6; }
        
        /* Layout Rules */
        .l-container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
        .l-header { display: flex; justify-content: space-between; align-items: center; padding: 1rem 0; border-bottom: 1px solid #ddd; }
        .l-main { display: grid; grid-template-columns: 1fr 300px; gap: 2rem; margin: 2rem 0; }
        .l-sidebar { background: #f8f9fa; padding: 1rem; border-radius: 8px; }
        
        /* Module: Product Gallery */
        .product-gallery { position: relative; }
        .product-gallery__main-image { width: 100%; height: 400px; object-fit: cover; border-radius: 8px; }
        .product-gallery__thumbnails { display: flex; gap: 10px; margin-top: 1rem; }
        .product-gallery__thumbnail { width: 60px; height: 60px; object-fit: cover; border-radius: 4px; cursor: pointer; border: 2px solid transparent; }
        .product-gallery__thumbnail.is-active { border-color: #007bff; }
        
        /* Module: Product Info */
        .product-info {}
        .product-info__title { font-size: 2rem; margin: 0 0 1rem 0; color: #333; }
        .product-info__price { font-size: 1.5rem; color: #007bff; font-weight: bold; margin-bottom: 1rem; }
        .product-info__description { color: #666; margin-bottom: 2rem; line-height: 1.6; }
        
        /* Module: Add to Cart */
        .add-to-cart { background: #f8f9fa; padding: 1.5rem; border-radius: 8px; }
        .add-to-cart__quantity { display: flex; align-items: center; gap: 1rem; margin-bottom: 1rem; }
        .add-to-cart__quantity-label { font-weight: bold; }
        .add-to-cart__quantity-input { width: 80px; padding: 8px; border: 1px solid #ddd; border-radius: 4px; }
        .add-to-cart__button { width: 100%; padding: 12px; background: #007bff; color: white; border: none; border-radius: 4px; font-size: 1.1rem; cursor: pointer; }
        .add-to-cart__button.is-loading { opacity: 0.6; cursor: wait; }
        
        /* Module: Product Tabs */
        .product-tabs { margin-top: 2rem; }
        .product-tabs__nav { display: flex; border-bottom: 1px solid #ddd; }
        .product-tabs__nav-item { padding: 1rem 2rem; cursor: pointer; border-bottom: 2px solid transparent; }
        .product-tabs__nav-item.is-active { border-bottom-color: #007bff; color: #007bff; }
        .product-tabs__content { padding: 2rem 0; }
        .product-tabs__panel { display: none; }
        .product-tabs__panel.is-visible { display: block; }
        
        /* State Rules */
        .is-hidden { display: none; }
        .is-visible { display: block; }
        .is-active { border-color: #007bff; }
        .is-loading { opacity: 0.6; pointer-events: none; }
        
        /* Theme Rules */
        .theme-dark { background: #1a1a1a; color: white; }
        .theme-dark .l-header { border-bottom-color: #444; }
        .theme-dark .l-sidebar { background: #333; }
        .theme-dark .add-to-cart { background: #333; }
    </style>
</head>
<body>
    <div class="l-container">
        <header class="l-header">
            <div class="logo">MyStore</div>
            <nav class="navigation">
                <button class="theme-toggle">Toggle Theme</button>
            </nav>
        </header>
        
        <main class="l-main">
            <div class="product-content">
                <div class="product-gallery">
                    <img class="product-gallery__main-image" src="product-main.jpg" alt="Product">
                    <div class="product-gallery__thumbnails">
                        <img class="product-gallery__thumbnail is-active" src="thumb1.jpg" alt="Thumbnail 1">
                        <img class="product-gallery__thumbnail" src="thumb2.jpg" alt="Thumbnail 2">
                        <img class="product-gallery__thumbnail" src="thumb3.jpg" alt="Thumbnail 3">
                    </div>
                </div>
                
                <div class="product-info">
                    <h1 class="product-info__title">Premium Wireless Headphones</h1>
                    <div class="product-info__price">$199.99</div>
                    <div class="product-info__description">
                        High-quality wireless headphones with noise cancellation and premium sound quality.
                    </div>
                    
                    <div class="product-tabs">
                        <nav class="product-tabs__nav">
                            <div class="product-tabs__nav-item is-active" data-tab="description">Description</div>
                            <div class="product-tabs__nav-item" data-tab="specs">Specifications</div>
                            <div class="product-tabs__nav-item" data-tab="reviews">Reviews</div>
                        </nav>
                        <div class="product-tabs__content">
                            <div class="product-tabs__panel is-visible" id="description">
                                <p>Detailed product description...</p>
                            </div>
                            <div class="product-tabs__panel" id="specs">
                                <p>Product specifications...</p>
                            </div>
                            <div class="product-tabs__panel" id="reviews">
                                <p>Customer reviews...</p>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
            
            <aside class="l-sidebar">
                <div class="add-to-cart">
                    <div class="add-to-cart__quantity">
                        <label class="add-to-cart__quantity-label">Quantity:</label>
                        <input class="add-to-cart__quantity-input" type="number" value="1" min="1">
                    </div>
                    <button class="add-to-cart__button" id="addToCartBtn">
                        Add to Cart
                    </button>
                </div>
                
                <div class="shipping-info">
                    <h3>Shipping Information</h3>
                    <p>Free shipping on orders over $50</p>
                </div>
            </aside>
        </main>
    </div>

    <script>
        // Tab functionality
        document.querySelectorAll('.product-tabs__nav-item').forEach(tab => {
            tab.addEventListener('click', () => {
                // Remove active class from all tabs and panels
                document.querySelectorAll('.product-tabs__nav-item').forEach(t => t.classList.remove('is-active'));
                document.querySelectorAll('.product-tabs__panel').forEach(p => p.classList.remove('is-visible'));
                
                // Add active class to clicked tab
                tab.classList.add('is-active');
                
                // Show corresponding panel
                const tabId = tab.getAttribute('data-tab');
                document.getElementById(tabId).classList.add('is-visible');
            });
        });

        // Add to cart loading state
        document.getElementById('addToCartBtn').addEventListener('click', function() {
            this.classList.add('is-loading');
            this.textContent = 'Adding...';
            
            setTimeout(() => {
                this.classList.remove('is-loading');
                this.textContent = 'Added to Cart!';
            }, 1500);
        });

        // Theme toggle
        document.querySelector('.theme-toggle').addEventListener('click', () => {
            document.documentElement.classList.toggle('theme-dark');
        });
    </script>
</body>
</html>
```

## Best Practices

### General CSS Methodology Best Practices

#### 1. Start with a Plan
```css
/* Define your methodology early */
:root {
    /* Color system */
    --color-primary: #007bff;
    --color-secondary: #6c757d;
    --color-success: #28a745;
    
    /* Spacing system */
    --space-xs: 0.25rem;
    --space-sm: 0.5rem;
    --space-md: 1rem;
    --space-lg: 1.5rem;
    --space-xl: 3rem;
    
    /* Typography scale */
    --text-sm: 0.875rem;
    --text-base: 1rem;
    --text-lg: 1.125rem;
    --text-xl: 1.25rem;
}
```

#### 2. Consistent Naming
```css
/* ✅ GOOD: Consistent naming */
.btn {}
.btn--primary {}
.btn--large {}

.card {}
.card__header {}
.card__body {}
.card--featured {}

/* ❌ BAD: Inconsistent naming */
.button {}
.btn-primary {}
.btnLarge {}

.card {}
.card-header {}
.cardBody {}
.card.featured {}
```

#### 3. Avoid Over-nesting
```css
/* ✅ GOOD: Flat structure */
.menu {}
.menu__item {}
.menu__link {}
.menu__link--active {}

/* ❌ BAD: Over-nested */
.menu {
    .item {
        .link {
            &.active {}
        }
    }
}
```

#### 4. Use Meaningful Names
```css
/* ✅ GOOD: Semantic names */
.media-object {}
.media-object__image {}
.media-object__content {}

.search-form {}
.search-form__input {}
.search-form__button {}

/* ❌ BAD: Presentational names */
.red-box {}
.big-text {}
.left-floated-image {}
```

### Performance Considerations

#### Specificity Management
```css
/* ✅ GOOD: Low specificity */
.button {}
.button--primary {}

/* ❌ BAD: High specificity */
header nav ul li a.button.primary {}

/* ✅ GOOD: Efficient selectors */
.nav__link {}
.form__input {}

/* ❌ BAD: Inefficient selectors */
div > ul > li > a {}
[type="text"] {}
```

#### File Organization Strategy
```
css/
├── base/
│   ├── _reset.css
│   ├── _typography.css
│   └── _variables.css
├── components/
│   ├── _buttons.css
│   ├── _cards.css
│   ├── _forms.css
│   └── _navigation.css
├── layout/
│   ├── _grid.css
│   ├── _header.css
│   └── _footer.css
├── pages/
│   ├── _home.css
│   ├── _product.css
│   └── _contact.css
├── utilities/
│   ├── _spacing.css
│   ├── _display.css
│   └── _text.css
└── main.css
```

### Team Collaboration Guidelines

#### 1. Documentation
```css
/**
 * Product Card Component
 * 
 * A card component for displaying product information
 * 
 * Elements:
 * - __image - Product image
 * - __title - Product title
 * - __price - Product price
 * - __button - Action button
 * 
 * Modifiers:
 * - --featured - Featured product styling
 * - --on-sale - Product on sale
 * 
 * Example:
 * <div class="product-card product-card--featured">
 *   <img class="product-card__image" src="...">
 *   <h3 class="product-card__title">Product</h3>
 *   <div class="product-card__price">$99</div>
 *   <button class="product-card__button">Buy</button>
 * </div>
 */

.product-card {
    /* Component styles */
}
```

#### 2. Code Review Checklist
- [ ] Follows naming convention
- [ ] No specificity conflicts
- [ ] Proper file organization
- [ ] No !important usage
- [ ] Responsive design considered
- [ ] Accessibility supported

### Migration Strategy

#### Gradual Adoption
```css
/* Legacy CSS */
.old-button {
    padding: 10px 20px;
    background: blue;
    color: white;
}

/* New BEM component */
.btn {
    padding: var(--space-md) var(--space-lg);
    border: none;
    border-radius: 4px;
    cursor: pointer;
}

.btn--primary {
    background: var(--color-primary);
    color: white;
}

/* During migration */
.old-button {
    @extend .btn;
    @extend .btn--primary;
}
```

## Next Steps

### Advanced Topics to Explore
1. **CSS Architecture Patterns** - ITCSS, Atomic Design
2. **CSS-in-JS** - Styled Components, Emotion
3. **Design Systems** - Building component libraries
4. **Performance Optimization** - Critical CSS, code splitting
5. **Automation Tools** - PostCSS, Stylelint

### Practice Projects
1. **Component Library** - Build a reusable component system
2. **Refactor Existing CSS** - Migrate legacy code to methodologies
3. **Design System** - Create a comprehensive design system
4. **Team Guidelines** - Document methodology standards for your team

### Resources
- **BEM**: [getbem.com](http://getbem.com/)
- **SMACSS**: [smacss.com](https://smacss.com/)
- **CSS Guidelines**: [cssguidelin.es](https://cssguidelin.es/)

**Remember:** The goal of CSS methodologies is to write maintainable, scalable CSS. Choose the methodology that works best for your team and project, and be consistent in its application!