# Flexbox Landing Page (Flexbox Only)

Responsive landing page built to practice **CSS Flexbox** and responsive layouts, without using CSS Grid.

The goal of this project is to demonstrate a solid understanding of Flexbox layout patterns, mobile-first design, and basic accessibility best practices.

---

## Features & Goals
- **Mobile-first layout**
- Responsive navbar (logo, menu, burger icon)
- Hero section with image and call-to-action
- Services section with responsive cards (1 → 2 → 3 columns)
- Pricing section with a highlighted “featured” plan
- Responsive footer layout

---

## Tech Stack
- **HTML5**
- **CSS3**
  - Flexbox
  - Media queries

> ❌ No CSS Grid  
> ❌ No JavaScript (by design)

---

## Accessibility Notes
- Visible keyboard focus using `:focus-visible`
- Burger menu button with `aria-label`
- Navigation landmark labeled with `aria-label` for screen readers
- Semantic HTML structure (`header`, `nav`, `main`, `section`, `footer`)

---

## Responsive Breakpoints
- **600px** → 2-column layouts
- **768px** → desktop navigation, hero layout in row, footer in row
- **900px** → 3-column layouts (services & pricing)

---

## Flexbox Patterns Used
- `display: flex`
- `flex-direction`
- `flex-wrap`
- `gap`
- `flex: 1 0 ...` combined with `calc()` for responsive grids
- `margin-top: auto` to align buttons at the bottom of cards

---

## Limitations (Intentional)
- The burger menu is **visual only** (no JavaScript interaction).
- This choice was intentional to keep the focus on **layout and Flexbox logic**.

---

## How to Run
Open `index.html` directly in the browser, or use **Live Server** in VS Code.

---

Created as a Flexbox practice project.