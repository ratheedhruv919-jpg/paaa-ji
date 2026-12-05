# Urbane – E-commerce Store UI

**Web Dev I – Lab Assignment 5: Capstone (Responsive Website Project)**
**Theme:** E-commerce Store UI (fashion store)

A fully responsive static website built with only **HTML5 and CSS3** (no JavaScript, no frameworks).

## Sections Implemented
- **Header / Nav** – logo, "Skip to main content" link, primary navigation with a CSS-only dropdown, search form, cart badge, login button, and a mobile hamburger menu (checkbox toggle).
- **Hero banner** – split layout with "Summer Sale is Here!", tagline, two CTA buttons, key stats, an illustrated hero scene and a slide/fade keyframe animation.
- **Flash sale banner** – announcement bar with countdown-style timer (static).
- **Trust strip** – free shipping, easy returns, secure payment and support highlights with inline SVG icons.
- **Shop by Category** – Men, Women, Accessories cards.
- **Filter sidebar + Product grid** – visual-only filters (category, price, color, sort) and 8 product cards with ratings, prices, sale tags, and Add to Cart buttons.
- **Product detail layout** – image gallery with thumbnails, size picker, quantity input, Add to Cart / Wishlist buttons, and an accordion (`<details>`) for details and shipping.
- **Customer reviews** – three testimonial cards.
- **Newsletter form** – labelled, `required` email field.
- **Footer** – Account / Help / Policies links, inline SVG social icons, copyright.

## Layout Techniques
- **CSS Grid** for category cards, product grid, shop layout, product detail, reviews, and footer.
- **Flexbox** for header, actions, buttons, forms, and alignment.
- CSS variables in `:root` for colors, fonts, spacing, shadows, and transitions.
- Relative units (`rem`, `%`, `clamp()`), semantic HTML (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`), meaningful `alt` text, and `aria-label`s.
- Hover effects with `transition: all 0.25s ease` and a `@keyframes` hero animation.

## Breakpoints
| Range | Behaviour |
|-------|-----------|
| ≥ 1440px (large desktop) | Larger base font, wider container |
| ≥ 1024px (desktop) | Full layout: sidebar + multi-column grids |
| ≤ 1024px | Narrower sidebar, 2-column footer |
| ≤ 768px (tablet) | Single-column grids, stacked header, hamburger menu |
| ≤ 600px (mobile) | 2-column product grid |
| ≤ 480px (small phone) | Single-column everything, full-width buttons |

## Design System
Burgundy and gold accents on an ivory/ink palette, Playfair Display headings with Inter body text, a consistent spacing scale and card/button styles defined as CSS variables in `:root`.

## Screenshots
![Desktop](screenshot-desktop.png)

<img src="screenshot-mobile.png" alt="Mobile view" width="260">

## How to Run
1. Download or clone this repository.
2. Open `index.html` in any modern browser (double-click it).
3. Resize the browser window to see the responsive behaviour.

Optional: enable GitHub Pages (Settings → Pages → Deploy from branch `main`) and add the link here.

## Project Structure
```
index.html
style.css
images/        (SVG product illustrations, hero art, avatars)
screenshot-desktop.png
screenshot-mobile.png
README.md
```
