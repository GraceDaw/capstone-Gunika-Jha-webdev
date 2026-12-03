# Learnify — Online Learning Platform (Lab Assignment 5)

## Project Title & Theme
- **Project Title:** Learnify — Online Learning Platform UI
- **Theme:** Online Learning Platform (Web Dev I Capstone Project)

## Sections Implemented
1. **Header & Navigation (`<header>`, `<nav>`):** Includes a keyboard-accessible "Skip to main content" link, Learnify brand logo, course search bar, internal section links, and Login/Sign Up buttons.
2. **Hero Banner (`<section>`):** Features a subtle `@keyframes` fade-and-slide entrance animation, headline, tagline, and course finder search bar.
3. **Popular Categories (`<section>`):** Responsive CSS Grid displaying 8 subject categories (Development, Design, Business, Languages, Academics, Music, Lifestyle, Science) with hover elevation effects.
4. **Featured Courses & Filters (`<section>`, `<aside>`, `<article>`):** Visual filter bar (Level, Price, Certificate) paired with a 3-column course card grid showing thumbnails, category badges, instructor names, ratings, and pricing.
5. **Learner Testimonials (`<section>`, `<article>`):** Student reviews highlighting learning outcomes.
6. **Pricing Plans (`<section>`, `<article>`):** Three-tier pricing comparison (Starter, Pro Learner, Teams) with a highlighted "Most Popular" plan.
7. **Inquiry / Contact Form (`<section>`, `<form>`):** Accessible contact form with explicit `<label>` elements, required validation attributes, and placeholders.
8. **Footer (`<footer>`):** Brand overview, quick navigation links, SVG social media icons, and copyright notice.

## Breakpoints & Layout Techniques
- **Layout Techniques:** CSS Flexbox is used for header navigation, search bars, card metadata alignment, and footer layout. CSS Grid is used for category tiles, course cards, testimonials, pricing tiers, and the contact layout.
- **CSS Architecture:** Built with `:root` custom properties for colors/spacing/shadows, relative units (`rem`, `%`), and smooth `0.25s ease` hover transitions.
- **Breakpoints:**
  - **Desktop (`≥ 1024px`):** Multi-column grids (6-column categories, 3-column courses/pricing) and horizontal navigation bar.
  - **Tablet (`≤ 768px`):** Stacks header elements vertically and collapses all content grids into a single-column layout.
  - **Mobile (`≤ 480px`):** Adjusts typography scale and stacks the hero search input and CTA button vertically.

## How to Open & View
1. **Local Viewing:** Clone or download the repository, open the project folder, and double-click `index.html` to launch it in any modern web browser.
2. **GitHub Pages (Optional):** Go to **Settings → Pages** in the GitHub repository, select the `main` branch (`/(root)`), and save to publish the live static site.