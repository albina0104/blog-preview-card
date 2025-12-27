# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshots

| Desktop | Mobile |
|-|-|
| ![](screenshots/screenshot1.png) | ![](screenshots/screenshot2.png) |

### Links

- Solution URL: [https://github.com/albina0104/blog-preview-card](https://github.com/albina0104/blog-preview-card)
- Live Site URL: [https://albina0104.github.io/blog-preview-card/](https://albina0104.github.io/blog-preview-card/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

- This challenge provided both static and variable fonts. I learned about variable fonts - they can contain different font variations in one file, which reduces font file sizes, so it's recommended to use variable fonts.
- TTF font files have large size. For web, it's recommended to convert them to WOFF2 format to reduce the file size. I used `woff2` package in Ubuntu for the conversion.
  ```bash
  $ sudo apt install woff2
  $ woff2_compress Figtree-VariableFont_wght.ttf
  ```
- Found a new CSS property value: `width: fit-content`. I used it for a block element to make it wrap around its content, while retaining block element properties.

### Useful resources

- [Introduction to variable fonts on the web - web.dev](https://web.dev/articles/variable-fonts)
- [Variable fonts - caniuse.com](https://caniuse.com/variable-fonts)
- [Fluid-responsive font-size calculator](https://websemantics.uk/tools/responsive-font-calculator/) - I used this online calculator to get the correct sizes for the `clamp()` function, to make the text responsive without media queries.

## Author

- Frontend Mentor - [@albina0104](https://www.frontendmentor.io/profile/albina0104)
- GitHub - [albina0104](https://github.com/albina0104)
