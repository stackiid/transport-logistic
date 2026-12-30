# Transport Logistic

![HTML5](https://img.shields.io/badge/HTML-5-E34F26)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)
![GSAP](https://img.shields.io/badge/GSAP-ScrollTrigger-88CE02)
![License](https://img.shields.io/badge/license-MIT-green)

Transport Logistic is an eight-page marketing website for a fictional freight company. Visitors can explore road, ocean and air freight services, browse logistics case studies, compare shipping plans and try a quote request form.

The site uses HTML, Tailwind CSS and vanilla JavaScript. GSAP animates the home page route as you scroll. All eight pages share one stylesheet and one script, with no build step.

## Live Demo

[https://stackiid.github.io/transport-logistic/](https://stackiid.github.io/transport-logistic/)

## Table of Contents

- [Features](#features)
- [Pages](#pages)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [How the JavaScript Works](#how-the-javascript-works)
- [Design System](#design-system)
- [Accessibility](#accessibility)
- [SEO](#seo)
- [Performance Considerations](#performance-considerations)
- [Known Limitations](#known-limitations)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Features

- Sticky navigation with a mobile menu, scroll progress bar and back-to-top button
- A truck loader and a full-height home page hero with a sample shipment card
- Parallax photography and an SVG route marker that moves through the four shipping steps
- Project filters for road freight, ocean freight, air freight and warehousing
- Monthly and yearly billing for Starter and Growth, alongside custom Enterprise pricing
- An FAQ accordion that keeps at most one answer open
- A three-slide testimonial carousel with arrows, slide selectors and automatic advance
- Contact and newsletter forms with client-side validation
- Scroll-triggered reveals, counters, progress bars and button ripples

## Pages

| Page     | File                                           | Content                                                                                                         |
| -------- | ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Home     | [`index.html`](./index.html)                   | Freight overview, services, statistics, project highlights, four-step process, testimonials and newsletter form |
| About    | [`pages/about.html`](./pages/about.html)       | Company story, skill bars, statistics and four team profiles                                                    |
| Services | [`pages/services.html`](./pages/services.html) | Three freight modes, warehousing and six industries                                                             |
| Projects | [`pages/projects.html`](./pages/projects.html) | Nine case studies with category filters                                                                         |
| Pricing  | [`pages/pricing.html`](./pages/pricing.html)   | Starter, Growth and Enterprise plans with a billing toggle                                                      |
| FAQ      | [`pages/faq.html`](./pages/faq.html)           | Six questions about booking, tracking and delivery                                                              |
| Blog     | [`pages/blog.html`](./pages/blog.html)         | Six article previews and a newsletter form                                                                      |
| Contact  | [`pages/contact.html`](./pages/contact.html)   | Contact details, service selection and a quote request form                                                     |

The company details, prices, statistics, testimonials, personnel and articles are sample content.

## Tech Stack

| Category      | Technology                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Markup        | HTML5                                                                                                                    |
| Styling       | Tailwind CSS via the Play CDN script, plus a custom stylesheet using custom properties, `clamp()`, and `backdrop-filter` |
| Scripting     | Vanilla JavaScript (ES6) in `scripts/app.js`                                                                             |
| Animation     | GSAP with ScrollTrigger and MotionPathPlugin from cdnjs                                                                  |
| Fonts         | Plus Jakarta Sans for headings and Inter for body text, served by Google Fonts                                           |
| Icons         | Font Awesome from cdnjs                                                                                                  |
| Images        | Unsplash photographs, a local favicon and a local social preview                                                         |
| Build tooling | None                                                                                                                     |

## Project Structure

| Path                                                            | Purpose                                                                                                              |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| [`index.html`](./index.html) and [`pages/`](./pages/)           | Home page and seven internal pages                                                                                   |
| [`assets/`](./assets/)                                          | Browser icon and the shared social preview                                                                           |
| [`scripts/app.js`](./scripts/app.js)                            | Navigation, animation, filters, form handling and other interactions                                                 |
| [`styles/style.css`](./styles/style.css)                        | Design tokens, component styles, responsive rules and motion                                                         |
| [`sitemap.xml`](./sitemap.xml) and [`robots.txt`](./robots.txt) | Public URLs and crawler directives                                                                                   |
| [`docs/`](./docs/)                                              | [Editing content](./docs/CONTENT_MANAGEMENT.md), [testing](./docs/TESTING.md) and [deployment](./docs/DEPLOYMENT.md) |

Read the [contribution guide](./CONTRIBUTING.md) before submitting changes. For help with a problem, see [support](./SUPPORT.md) or [private security reporting](./SECURITY.md).

## Prerequisites

- A current browser with JavaScript enabled.
- Internet access for Tailwind CSS, GSAP, web fonts, icons and photographs.
- Python 3 for the local server below, or another static file server.

## Getting Started

Clone the repository and enter the project directory.

```bash
git clone https://github.com/stackiid/transport-logistic.git
cd transport-logistic
```

If you downloaded a ZIP, extract it and open a terminal in the folder containing `index.html`. Start the server from that folder.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, use `py -3` in place of `python3`. Open [the local site](http://127.0.0.1:8000/) and select **Projects** to try the filters. Press `Ctrl+C` in the terminal to stop the server.

## How the JavaScript Works

Each page loads [`scripts/app.js`](./scripts/app.js). On `DOMContentLoaded`, the script looks for the elements and data attributes below. A page only needs the markup for the features it uses.

| Feature                | Trigger in the markup                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------ |
| Header height variable | `#announce-bar` and `#site-nav` set `--header-h` so the hero fits the viewport                               |
| Page loader            | `#page-loader` starts to fade after about 1.1 seconds (0.15 seconds with reduced motion)                     |
| Scroll state           | `#site-nav`, `#scroll-progress`, `#back-to-top`                                                              |
| Mobile menu            | `#menu-toggle` and `#mobile-menu`                                                                            |
| Reveal animations      | `data-reveal` accepts `up`, `fade`, `scale`, `left`, `right` or `blur`. Use `data-stagger` to offset timing. |
| Hero load-in           | `data-hero-item`                                                                                             |
| Parallax               | `data-parallax`                                                                                              |
| Route animation        | `.route-line-path` and `data-route-node` inside an SVG                                                       |
| Counters               | `data-counter`, with optional `data-decimals` and `data-suffix`                                              |
| Skill bars             | `data-skill` with a percentage and a `.skill-fill` child                                                     |
| Accordion              | `.accordion-item`, `.accordion-trigger`, and a `data-accordion-group` container                              |
| Testimonial carousel   | `.testi-track`, `.testi-slide`, `data-testi-next`, `data-testi-prev`, `data-testi-dot`                       |
| Project filter         | `data-filter` on buttons and `data-category` on cards                                                        |
| Pricing toggle         | `#pricing-toggle`, `data-price-monthly`, `data-price-yearly`, `data-price-period`                            |
| Form validation        | `data-validate-form` on forms and `data-required` on fields                                                  |
| Button ripple          | `.btn`                                                                                                       |
| Footer year            | `data-year`                                                                                                  |

The project filter compares each button’s `data-filter` with the cards’ `data-category` values. For example, **Warehousing** uses `warehouse` on both the button and its cards. The [content guide](./docs/CONTENT_MANAGEMENT.md) lists all four values.

## Design System

Each page defines colors and fonts in `tailwind.config`. The shared stylesheet defines the matching CSS custom properties on `:root` and sets the heading and body fonts.

| Group          | Values                                                                                                                                |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Navy palette   | `navy-950` `#081a33`, `navy-900`, `navy-800`, `navy-700`                                                                              |
| Orange palette | `orange-600`, `orange-500` `#f2660f`, `orange-400`, `orange-100`                                                                      |
| Neutrals       | `inkgray` in Tailwind and `--gray-*` in CSS, using 50, 100, 200, 500 and 900                                                          |
| Fonts          | `display` (Plus Jakarta Sans), `body` (Inter)                                                                                         |
| Radii          | `--r-sm` to `--r-xl`                                                                                                                  |
| Shadows        | `--shadow-soft`, `--shadow-lift`, `--shadow-orange`                                                                                   |
| Fluid type     | `.text-fluid-hero`, `.text-fluid-h1`, `.text-fluid-h2`, `.text-fluid-h3`, `.text-fluid-body`, `.text-fluid-lg`, `.text-fluid-eyebrow` |

Responsive layout is handled mainly through Tailwind's responsive utility classes in the markup. The custom stylesheet adds fluid sizing with `clamp()` and a viewport-fitted hero using `100dvh`.

## Accessibility

- `lang="en"` on the root element
- A "Skip to content" link that becomes visible on focus
- `aria-label` on icon-only controls, and `aria-hidden` on decorative icons
- `aria-expanded` on the mobile menu button and FAQ triggers, updated by the script
- `role="status"` with `aria-live="polite"` on the page loader
- Visible `:focus-visible` styles for links, buttons, and form fields
- A `prefers-reduced-motion` rule in CSS and a script check that shortens the loader and skips the hero and scroll animation sequences
- Inline errors for required contact fields and a confirmation message on the contact form

The [testing guide](./docs/TESTING.md) includes keyboard and reduced motion checks.

## SEO

Every page has its own title, description and canonical URL under [the GitHub Pages site](https://stackiid.github.io/transport-logistic/). Open Graph and X cards share a 2400 × 1260 JPEG at `assets/social-preview.jpg`. The metadata is present in the HTML before JavaScript runs.

The [sitemap](./sitemap.xml) lists all eight canonical URLs. Each page also includes JSON-LD that identifies the site and the current page. See the [deployment guide](./docs/DEPLOYMENT.md) for the public paths and preview checks.

## Performance Considerations

- The Tailwind Play CDN generates utility styles in the browser on each page load.
- All pages request GSAP and both plugins, including pages without a route animation.
- Font requests use `preconnect` and `display=swap`. Photographs load directly from Unsplash.
- A passive scroll listener updates the header and progress bar. `IntersectionObserver` starts counters and skill bars when they enter the viewport.
- The loader starts to fade after 1.1 seconds, or 150 milliseconds with reduced motion.

## Known Limitations

- The shipment card shows fixed data. There is no tracking service, quote delivery or mailing list. Valid forms reset in the browser.
- The testimonial carousel advances every six seconds until the pointer enters it. The manual controls remain available.
- The announcement bar and footer show different sample addresses. The displayed phone number also differs from its `tel:` destination.
- Article links, social profiles and legal links use placeholders.
- The home page heading starts with `opacity-0` and relies on the GSAP entrance animation. It can stay hidden when reduced motion is enabled or GSAP is unavailable.

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 Ubaid Ahmad

## Acknowledgements

- Photographs from [Unsplash](https://unsplash.com)
- Animation by [GSAP](https://gsap.com)
- Plus Jakarta Sans and Inter from [Google Fonts](https://fonts.google.com)
- Icons from [Font Awesome](https://fontawesome.com)
- Styling utilities from [Tailwind CSS](https://tailwindcss.com)
