# Tiffinly — Food Delivery Website

**Theme:** Tiffinly is a responsive neighbourhood food delivery website built purely with **HTML5** and **CSS3** (zero JavaScript, zero frameworks, zero external libraries). It features local SVG food and avatar illustrations so the entire experience works offline.

## Page Sections

1. **Header & Navigation:** Sticky header with the Tiffinly brand mark, primary navigation links (`Categories`, `Restaurants`, `Offers`, `Reviews`, `Get the App`), `Log in` / `Sign up` actions, and a CSS-only checkbox hamburger menu on mobile.
2. **Hero & Search Bar:** Headline (*"Hot food, at your door in 30 minutes."*), tagline, CTA buttons, hero SVG illustration, and an overlapping search form with location input and category selector.
3. **Browse by Category:** 6 interactive category tiles (`Pizza`, `Burgers`, `Sushi`, `Indian`, `Chinese`, `Desserts`) with emoji icons.
4. **Featured Restaurants:** 6 restaurant cards with local SVG dishes, ratings, cuisine tags, delivery times, and CSS-only radio filter chips powered by `:has()` and `data-cat`.
5. **Offers (`<aside>`):** 3 promotional deal cards (`30% off first order`, `Free delivery above Rs 499`, `Buy 1 Get 1 on burgers on Fridays`).
6. **Testimonials:** 3 customer review cards built with `<figure>`, `<blockquote>`, and `<figcaption>` with circular SVG avatars.
7. **Contact / Sign-up Form:** Two-column layout pairing a benefit tick list with a labelled, accessible sign-up form (`name`, `email`, `city`, optional `message`).
8. **Footer:** Brand summary, explore links, `<address>` with `mailto:` and `tel:` links, 3 inline SVG social icons (`Instagram`, `YouTube`, `LinkedIn`), and copyright notice.

## Layout Techniques & Breakpoints

- **CSS Flexbox:** Used for the header, navigation drawer, search bar, filter chips, and footer.
- **CSS Grid:** Used for the hero split, category tiles, restaurant cards, offers, testimonials, and contact section.
- **Responsive Breakpoints:**
  - `min-width: 1400px`: Slightly larger root font-size (`17.5px`).
  - `1024px` and above (Desktop): 3-column restaurant, offer, and testimonial grids; 6-column category grid.
  - `max-width: 1023px` (Tablet): 2-column grids for restaurants, offers, and testimonials; 3-column category grid.
  - `max-width: 768px`: Single-column grids, header collapses into CSS-only hamburger menu, hero stacks with image on top, search bar stacks vertically.
  - `max-width: 480px`: 2-column category grid, full-width buttons, smaller root font-size (`14.5px`).

## How to Open Locally

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, or Safari), or serve it locally with:
   ```bash
   npx serve .
   ```

## Live Demo

- **GitHub Pages:** `https://<your-username>.github.io/<repo-name>/`
