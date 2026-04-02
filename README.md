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
- [Author](#author)

## Overview

### Screenshot

![](screenshot.png)

### Links

- Solution URL: [GitHub](https://github.com/tschaffroth/recipe-page.git)
- Live Site URL: [Netlify](https://recipe-page-ts.netlify.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Mobile-first workflow

### What I learned

I refreshed my knowledge of how to build and style tables in HTML and CSS:

```html
<table class="nutrition__table">
  <tbody>
    <tr class="nutrition__table-row">
      <td class="nutrition__property text-preset-4">Calories</td>
      <td class="nutrition__value text-preset-4-bold">277kcal</td>
    </tr>
    <tr class="nutrition__table-row">
      <td class="nutrition__property text-preset-4">Carbs</td>
      <td class="nutrition__value text-preset-4-bold">0g</td>
    </tr>
    <tr class="nutrition__table-row">
      <td class="nutrition__property text-preset-4">Protein</td>
      <td class="nutrition__value text-preset-4-bold">20g</td>
    </tr>
    <tr class="nutrition__table-row">
      <td class="nutrition__property text-preset-4">Fat</td>
      <td class="nutrition__value text-preset-4-bold">22g</td>
    </tr>
  </tbody>
</table>
```

```css
.nutrition__table {
  width: 100%;
  border-collapse: collapse;
}

.nutrition__table-row {
}

.nutrition__property {
  color: var(--COLOR-STONE-MEDIUM);
  padding-left: 3.2rem;
}

.nutrition__value {
  color: var(--COLOR-BROWN);
}

/* Horizontal lines between rows of data */
.nutrition__property,
.nutrition__value {
  padding-bottom: 1.2rem;
  width: 50%;
  border-bottom: 1px solid var(--COLOR-STONE-LIGHT);
}

/* No horizontal line after last row of data */
.nutrition__table-row:last-child .nutrition__property,
.nutrition__table-row:last-child .nutrition__value {
  border-bottom: none;
}
```

### Continued development

I struggled with naming my CSS classes according to the BEM naming convention. That is definitely a topic i want to continue to focus and learn on.

## Author

- Frontend Mentor - [@tschaffroth](https://github.com/tschaffroth/recipe-page)
