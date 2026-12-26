# Testimonials Grid Section Solution

My solution for the [Testimonials Grid challenge](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7) on Frontend Mentor.

## Contents

- [Overview](#overview)
  - [Goals](#goals)
  - [Links](#links)
- [Workflow](#workflow)
  - [Stack](#stack)
  - [What I practiced](#what-i-practiced)
  - [Next steps](#next-steps)
- [Author](#author)

## Overview

### Goals

- Build a responsive card layout for mobile (375px) and desktop (1440px) screens.
- Match colors, typography, shadows, and card proportions cleanly.

### Links

## Workflow

### Stack

- Semantic HTML5 (`<main>`, `<section>`)
- SCSS (`@use` reset partial, nested `@media` queries)
- CSS Grid & Flexbox
- BEM class naming

### What I practiced

In this task, I practiced building a multi-column grid on desktop (`min-width: 900px`) while keeping a single column on mobile screens. Placing wide cards across columns and stretching the tall card over two rows helped me understand `grid-column` and `grid-row` line numbers:

```scss
.container {
  display: flex;
  flex-direction: column;
  gap: 24px;

  @media (min-width: 900px) {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    max-width: 1110px;
  }
}

.kira {
  @media (min-width: 900px) {
    grid-column: 4 / 5;
    grid-row: 1 / 3;
  }
}
```

### Next steps

I plan to keep practicing responsive CSS Grid layouts and refine spacing and decorative background elements in upcoming challenges.

## Author

- Frontend Mentor: [@MAARYOH](https://frontendmentor.io)
- GitHub: [@MAARYOH](https://github.com)
