# Frontend Mentor - Four Card Feature Section Solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Overview

### The Challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size (3-column layout on desktop with a stacked middle column, single column on mobile)
- View accurate card border highlights and soft drop shadows

### Links

- **Live Site URL:** [https://fourr-cards-feature-section.netlify.app/](https://fourr-cards-feature-section.netlify.app/)
- **Solution URL:** [https://github.com/haris-25/four-card-feature-section](https://github.com/haris-25/four-card-feature-section)

## My Process

### Built With

- Semantic HTML5 markup (`<header>`, `<main>`, structural wrappers)
- CSS custom styling & reset (`box-sizing: border-box`)
- CSS Flexbox (3-column asymmetric desktop alignment and stacked mobile structure)
- Colored accent top borders (`border-top`) for multi-feature visual hierarchy
- Soft colored box shadows (`box-shadow`)
- Responsive font and spacing sizing using `vw` and `vh` units
- Media queries for mobile breakpoints

### What I Learned

This challenge provided practical experience with multi-column asymmetric layouts and independent card styling:

* Implementing an asymmetric 3-column layout using nested Flexbox containers:
```css
#card-section {
  display: flex;
  align-items: center;
  column-gap: 1.5vw;
}

#column-cards {
  display: flex;
  flex-direction: column;
  row-gap: 1.5vw;
}
```
Aligning icons to the bottom-right corner of each card using align-self:
```css
.content img {
  align-self: flex-end;
  margin-top: 3vw;
}
```
Applying specific top border accent colors to each distinct feature card:
```css
#card1 { border-top: solid 5px hsl(180, 62%, 55%); }
#card2 { border-top: 5px solid hsl(0, 78%, 62%); }
#card3 { border-top: 5px solid hsl(34, 97%, 64%); }
#card4 { border-top: 5px solid hsl(212, 86%, 64%); }
```
