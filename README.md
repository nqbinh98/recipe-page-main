# Frontend Mentor - Recipe page solution

This is a solution to the [Recipe page challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/recipe-page-KiTsR8QQKm). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![](./screenshot.png)


### Links

- Solution URL: [Solution URL here](https://github.com/nqbinh98/recipe-page-main)
- Live Site URL: [Live site URL here](https://nqbinh98.github.io/recipe-page-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow


### What I learned

This project was a great exercise in handling complex typography and structured data. I learned how to style HTML tables effectively by using border-collapse and removing the border on the last row for a clean look.

I also practiced customizing list styles. For example, I used the ::marker pseudo-element to color the numbers in the ordered list without changing the text color:

CSS
/* Customizing the color of ordered list numbers */
.instructions ol li::marker {
    color: var(--rose-800);
    font-weight: 700;
}
Additionally, I improved my skills in Responsive Design by using Media Queries to adjust container padding and image border-radius only for desktop views.

### Continued development

In the future, I want to:

Improve Accessibility: Use ARIA labels for the nutrition table to help screen readers.

Advanced CSS Layouts: Experiment with CSS Grid for the nutrition section to see if it provides more flexibility than a standard table.

Image Optimization: Research different image formats like .webp for faster loading times.


### Useful resources

- [MDN - HTML Table Basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_table_basics) - This helped me structure the nutrition data correctly.
- [CSS-Tricks - Custom List Styles](https://css-tricks.com/css-counters-custom-list-number-styling/) -A great guide on using ::marker.

### AI Collaboration

I collaborated with Gemini (AI) to:

- Audit the semantic structure of the nutrition table (adding <tbody> and <th>).

- Refine the Media Query breakpoints (lowering it from 1400px to 1024px for better tablet support).

- Resolve the issue of image borders and "overflow" on mobile devices.

## Author

- Github - [nqbinh98](https://github.com/nqbinh98/)
- Frontend Mentor - [@nqbinh98](https://www.frontendmentor.io/profile/nqbinh98)
