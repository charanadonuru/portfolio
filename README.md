# Personal Portfolio — Donuru Charana (24CSB0B21)

A fully responsive personal portfolio website built with semantic HTML5 and CSS3. No external frameworks or libraries are used for styling or layout.

## Design Rationale

The portfolio uses a **slate & coral** color palette to create a warm, professional look. The background (`#f7f7f5`) keeps the page easy on the eyes, while the coral accent (`#ff6b57`) draws attention to key elements like the name, section headings, CTA buttons, and skill tags. A soft tint (`#ffe8e4`) is used for tag backgrounds to keep things subtle. The Inter font from Google Fonts was chosen for its clean, modern readability across all screen sizes.

## Layout Technique

**CSS Grid** is used for the main content layouts — the about section (2-column grid), projects section (3-column grid), and contact section (form + info side-by-side). **Flexbox** handles one-dimensional layouts like the navigation bar, hero content stacking, skill tags, and social icon rows. CSS custom properties (`:root` variables) centralize the color palette and design tokens, making theming consistent and easy to maintain.

## Responsive Strategy

Two breakpoints handle responsiveness:

- **Tablet (≤ 768px):** Grids collapse to single columns. Navigation switches to a hamburger menu with a slide-down menu panel.
- **Mobile (≤ 480px):** Further reduction in font sizes, padding, and spacing for comfortable viewing on small screens.

## Known Limitations

- The contact form is not connected to a backend, so submissions do not send emails.
- Icons are inline SVGs, which increases the HTML file size slightly compared to an icon font.
- The hamburger menu toggle requires a small inline JavaScript snippet for open/close functionality.

## Files

| File       | Description              |
|------------|--------------------------|
| index.html | Main HTML document       |
| style.css  | External stylesheet      |
| README.md  | Project documentation    |
