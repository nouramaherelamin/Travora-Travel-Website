# Travora — Technical Architecture Documentation

## 1. System Overview

**Travora** is a static, multi-page frontend web application for travel, tour, and hotel room discovery. It is built with semantic HTML5, modular CSS3 layered over Bootstrap 5.3.8, and vanilla JavaScript (`ES5/ES6`) with zero build tooling or backend runtime dependencies.

The application is composed of **28 HTML pages** (`index.html` at the repository root and 27 feature pages under `pages/`), unified by a single shared stylesheet (`assets/CSS/Style.css`), a local Bootstrap 5.3.8 bundle, and a centralized client-side controller (`assets/js/script.js`).

---

## 2. High-Level Architecture

```mermaid
flowchart TD
    Entry["index.html (Root Entry Point)"]
    Pages["pages/ (27 Feature Pages)"]
    CSS["assets/CSS/ (bootstrap.min.css + Style.css)"]
    JS["assets/js/ (bootstrap.bundle.min.js + script.js)"]
    Images["assets/Images/ (Static Visual Assets)"]
    CDN["External CDNs (Google Fonts + Bootstrap Icons 1.11.3)"]
    Storage["Browser localStorage (tt-currency)"]

    Entry --> CSS
    Entry --> JS
    Entry --> Images
    Entry --> CDN
    Entry --> Pages

    Pages --> CSS
    Pages --> JS
    Pages --> Images
    Pages --> CDN

    JS <--> Storage
```

### Architectural Characteristics

- **Zero-Build Static Delivery**: Can be opened directly in any modern browser or deployed to static hosting providers (GitHub Pages, Netlify, Vercel, Cloudflare Pages) without compilation.
- **Single-Bundle Shared Assets**: All 28 pages load the same `bootstrap.min.css`, `Style.css`, `bootstrap.bundle.min.js`, and `script.js` files, allowing browsers to cache core assets after the first page load.
- **Progressive Feature Activation**: `script.js` executes inside a single `DOMContentLoaded` listener and guards every feature block with DOM element presence checks (e.g., `if (mainTourImg)`, `if (tsApplyBtn && tsCardsContainer)`), ensuring page-specific logic runs only where its markup exists.

---

## 3. Page Organization & Domain Modules

The 28 HTML pages are organized into five functional domains:

| Domain | Pages | Responsibility |
| :--- | :--- | :--- |
| **Core & Marketing** | `index.html`, `pages/about-us.html`, `pages/our-service.html`, `pages/contact.html`, `pages/gallery.html` | Brand introduction, company profile, FAQ accordion, service overview with video modal, validated contact & enquiry forms, multi-mode photo gallery. |
| **Destinations** | `pages/destinations.html`, `pages/america.html`, `pages/asia.html`, `pages/egypt.html`, `pages/scandinavia.html`, `pages/south-africa.html`, `pages/western-europe.html` | Regional travel catalogs linking directly into parameterized tour detail views. |
| **Tours** | `pages/tour-grid.html`, `pages/tour-search.html`, `pages/tour-details.html`, `pages/data-pricing.html` | Tour browsing, multi-criteria filtering & sorting, dynamic `?tour=<slug>` detail rendering, and date/pricing schedules. |
| **Accommodation & Rooms** | `pages/room-grid.html`, `pages/room-search.html`, `pages/room-cart.html`, `pages/standard-room.html`, `pages/standard-deluxe.html`, `pages/junior-suite.html`, `pages/grand-suite.html`, `pages/luxury-suite.html`, `pages/penthouse.html` | Room catalog, interactive search/filter/sort by destination/price/type/amenities/rating, cart checkout form, and six room-type detail views. |
| **Editorial & Pricing** | `pages/blog.html`, `pages/blog-details.html`, `pages/price-table.html` | Travel blog listing, dynamic `?post=<id>` article loader with comment validation, and comparative pricing tiers. |

---

## 4. Client-Side JavaScript Architecture (`assets/js/script.js`)

`assets/js/script.js` acts as a unified, feature-guarded frontend controller organized into clear functional sections:

| Module / Section | Target Pages | Key Responsibilities |
| :--- | :--- | :--- |
| **Toast Notification Helper** (`showToast`) | Global | Dynamically creates and disposes Bootstrap 5 toast elements for consistent success/error user feedback. |
| **Currency Switcher** (`applyCurrency`) | Global | Converts elements tagged with `data-price-usd` across `USD`, `EUR`, `GBP`, and `EGP` using static exchange rates and persists the selection in `localStorage` under `tt-currency`. Skips `.ts-card` and `.rs-card` containers so card metadata stays intact. |
| **Navigation & Scroll UI** | Global | Toggles `.scrolled` shadow styling on `#mainNavbar` (`scrollY > 50`) and controls smooth-scroll `.back-to-top` visibility (`scrollY > 300`). |
| **Form Validation Suite** | Global, Contact, Booking, Blog, Services, Room Cart | Client-side validation (required fields, regex email check, password length/match, terms checkbox) for Login, Register, Contact, Tour Booking, Newsletter, Blog Comments, Service Enquiry, and Room Cart forms. |
| **Responsive Multi-Card Carousel** | Homepage & carousels | Computes visible card count dynamically by viewport width (`<768px`: 1, `<992px`: 2, `>=992px`: 3 or 4) with prev/next controls and hover-pausing autoplay. |
| **Animated Stat Counters** | Homepage | Uses `IntersectionObserver` (`threshold: 0.5`) and `requestAnimationFrame` to animate `.counter` values once when scrolled into view. |
| **Dynamic Blog Loader** | `pages/blog-details.html` | Reads `?post=<id>` via `URLSearchParams`, renders article metadata, body, images, tags, author initials, and Previous/Next navigation from an in-memory `blogPosts` array (6 articles). |
| **Dynamic Tour Loader** | `pages/tour-details.html` | Reads `?tour=<slug>` via `URLSearchParams`, resolves aliases (`paris-eiffel`, `paris-enquiry` → `paris`), and populates hero, breadcrumbs, gallery thumbnails, pricing (re-applying currency), itinerary, map query link, FAQs, review, and 3 rotating related tours from an 18-tour `tourData` catalog. |
| **Gallery Controller** | `pages/gallery.html` | Custom draggable horizontal scrollbar (mouse + touch), plain autoplay carousel, thumbnail switcher, and grouped keyboard-accessible lightbox (`Escape`, `ArrowLeft`, `ArrowRight`). |
| **Tour Search Engine** | `pages/tour-search.html` | Filters `.ts-card` elements by destination, tour type, duration bucket (`1-3`, `4-7`, `8-14`, `15+`), max price slider, minimum star rating, and AND-matched feature checkboxes; sorts DOM cards by popularity, price, rating, or duration. |
| **Room Search Engine** | `pages/room-search.html` | Filters `.rs-card` elements by destination, max price slider, OR-matched room types, AND-matched amenities, and minimum rating; sorts by popularity, price, or rating; supports full filter reset. |

---

## 5. Styling & Design System (`assets/CSS/Style.css`)

Travora uses a **Bootstrap-first** styling strategy: Bootstrap 5.3.8 handles layout grids, spacing utilities, dropdowns, modals, accordions, and forms, while `Style.css` defines brand tokens and custom UI components.

### CSS Custom Properties (`:root`)

```css
--tt-blue: #5c98f2;         /* Primary brand accent */
--tt-blue-hover: #4a85e0;   /* Interactive hover state */
--tt-blue-light: #e8f0fe;   /* Soft accent surfaces & badges */
--tt-dark: #1e2d3d;         /* Headings & dark banners */
--tt-text: #333333;         /* Primary body copy */
--tt-text-muted: #555b6d;   /* Secondary descriptions */
--tt-footer-bg: #1e2d3d;    /* Footer surface */
--tt-footer-bottom: #172536;/* Footer copyright bar */
--tt-footer-text: #aab4c0;  /* Muted footer links */
--tt-border: #e9ecef;       /* Subtle card & input borders */
```

### Typography Hierarchy

- **Display & Headings**: `Neuton` (serif, weights 200–800 + italic highlight spans)
- **Body & Interface**: `Roboto` (sans-serif, weights 300–700)

---

## 6. Data Flow: Dynamic Detail Pages & Filtering

```mermaid
sequenceDiagram
    participant User
    participant Page as HTML Page (DOM)
    participant Script as assets/js/script.js
    participant Storage as localStorage

    User->>Page: Navigates to tour-details.html?tour=austria
    Page->>Script: DOMContentLoaded
    Script->>Storage: Read 'tt-currency' (default: USD)
    Script->>Script: Parse URLSearchParams('tour') -> 'austria'
    Script->>Page: Populate title, gallery, itinerary, FAQ, related tours
    Script->>Page: applyCurrency(savedCurrency) on [data-price-usd]
    User->>Page: Selects EUR in navbar currency dropdown
    Page->>Script: Click event [data-currency="EUR"]
    Script->>Storage: Save 'tt-currency' = 'EUR'
    Script->>Page: Convert prices & display Bootstrap toast
```

---

## 7. Design Decisions & Trade-Offs

1. **Multi-Page Static HTML vs. SPA Framework**: Choosing semantic multi-page HTML with vanilla JavaScript keeps the codebase lightweight, framework-independent, and immediately runnable without Node.js tooling. The trade-off is duplicated navbar/footer markup across HTML pages.
2. **Client-Side Catalog in `script.js`**: Storing the 18 tours and 6 blog posts in JavaScript objects enables dynamic `?tour=` and `?post=` routing without a backend API or `fetch()` CORS issues when opened via `file://`.
3. **Preserving `assets/CSS`, `assets/js`, `assets/Images` Directory Casing**: All 28 HTML files, `Style.css`, and `script.js` reference these exact paths with zero case mismatches, guaranteeing compatibility across both Windows and case-sensitive Linux/GitHub Pages hosts.
