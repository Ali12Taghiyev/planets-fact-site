# Frontend Mentor - Planets fact site solution

This is a solution to the [Planets fact site challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/planets-fact-site-gazqN8w_f). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Status](#status)
  - [Screenshot](#screenshot)
  - [Link](#link)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the app depending on their device's screen size
- See hover states for all interactive elements on the page
- View each planet page and toggle between "Overview", "Internal Structure", and "Surface Geology"

### Status

| Requirement | Status |
| --- | --- |
| Responsive layout (desktop and mobile) | Done |
| Hover states on interactive elements | Done |
| All 8 planet pages | Done |
| Tab switching (Overview / Internal Structure / Surface Geology) | **Not done yet** (see Continued development) |

### Screenshot

![](./screenshot.jpg)

### Link

- Live Site URL: [View the live site](https://aesthetic-basbousa-ef2bf3.netlify.app)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Media queries
- Google Fonts (Antonio and League Spartan)

### What I learned

- **One stylesheet for eight pages.** All planet pages share `styles.css`. Each page puts a class on `<body>`, and that class changes a single CSS variable, so one rule colors the active tab on every page:

```css
:root { --accent: #419EBB; }
body.venus { --accent: #EDA249; }

button:first-child {
  background-color: var(--accent);
  border-color: var(--accent);
}
```

- **Choosing the right HTML element.** The planet names are links (they go to another page), the tabs are buttons (they change what is shown), and each stat is a label and value pair in a description list (`dl`, `dt`, `dd`).
- **Flexbox.** I used it for the header, the planet and text side by side, and the row of stat boxes. I also learned why a flex child can get squashed or stretched, and how to stop it.
- **Debugging by measuring.** Venus looked about 11% bigger than Mercury. I first suspected the CSS, but every measurement was scaled equally, which pointed to browser zoom. Checking the evidence first saved time.

### Continued development

- **Tab switching.** This is the main missing feature. At the moment all three descriptions show at once, and the active "01 Overview" button is styled with CSS only. My plan is to wrap each description in a panel, hide two with the `hidden` attribute, and use JavaScript to show the panel matching the clicked button, with proper `tab` and `tabpanel` roles for accessibility.
- **Tab images.** The Internal Structure and Surface Geology images are in `/assets` but not used yet.
- **Mobile menu.** The design uses a hamburger menu. My version wraps all eight links instead.
- **Colors.** A few colors (borders, hover fill) are close approximations of the design values and should be checked against Figma.
- **Accessibility and performance.** I want to test keyboard navigation and run a Lighthouse audit.
- **Duplicated markup.** The header is copied into all eight pages. A small build step or templating would let me write it once.

### Useful resources

- [MDN Web Docs](https://developer.mozilla.org) - Helped me understand `target="_blank"` with `rel`, description lists and flexbox.
- [Google Fonts](https://fonts.google.com) - Where I got Antonio and League Spartan.
- [Netlify Drop](https://app.netlify.com/drop) - Hosted the site with no Git needed.

### AI Collaboration

I used Claude as a coding mentor throughout the project.

- **How I used it:** It explained concepts, gave hints, and reviewed my code and screenshots. I wrote the HTML structure and most of the CSS myself, with guidance. For repetitive work, like copying the finished layout into the other seven planet pages, it wrote the HTML for me.
- **What worked well:** Quick debugging from screenshots, and breaking the project into small steps.
- **What didn't:** It was sometimes wrong. For example, it first blamed the font loading and later the CSS for size differences that turned out to be browser zoom, and some color values it suggested were approximations I had to check.

## Author

- GitHub - [@Ali12Taghiyev](https://github.com/your-username)

## Acknowledgments

- Thanks to Frontend Mentor for the design and the challenge.
- Thanks to Claude for patient mentoring.
