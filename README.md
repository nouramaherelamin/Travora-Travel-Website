<div align="center">

# Travora — Multi-Page Travel & Tourism Web Platform

**A responsive, multi-page travel, tour, and hotel booking frontend built with HTML5, CSS3, Bootstrap 5.3.8, and Vanilla JavaScript.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5.3.8-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

</div>

---

<details>
<summary><strong>Table of Contents</strong></summary>

- [Project Overview](#project-overview)
- [Problem Statement & Objectives](#problem-statement--objectives)
- [Key Features](#key-features)
- [Application Screenshots](#application-screenshots)
- [Technology Stack](#technology-stack)
- [Architecture & System Workflow](#architecture--system-workflow)
- [Core Technical Implementation](#core-technical-implementation)
- [My Role & Contributions](#my-role--contributions)
- [Project Structure](#project-structure)
- [Installation & Local Setup](#installation--local-setup)
- [Usage](#usage)
- [Testing & Quality Assurance](#testing--quality-assurance)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Author & Contact](#author--contact)

</details>

---

## Project Overview

**Travora** is a 28-page responsive travel and tourism web platform developed collaboratively by **KO Squad** as the capstone project for the **NTI Web Design Training Program (120 Hours)**.

Rather than stopping at a single promotional landing page, Travora implements end-to-end frontend user journeys across regional destination catalogs, tour discovery and filtering, hotel room search and booking carts, dynamic URL-driven tour and blog detail pages, a multi-mode photo gallery, persistent multi-currency conversion, and validated client-side forms—all with zero build tooling or backend dependencies.

---

## Problem Statement & Objectives

### Problem Statement

Travelers planning trips often navigate fragmented interfaces for destination research, tour packages, accommodation comparison, and pricing. Designing a unified frontend experience across 28 pages requires consistent visual hierarchy, shared interactive behavior, and responsive layouts that scale cleanly across desktop, tablet, and mobile viewports.

### Objectives

- Deliver a cohesive, multi-page travel platform covering **Destinations**, **Tours**, **Rooms**, **Pricing**, **Blog**, **Gallery**, and **Support**.
- Implement client-side interactivity (multi-criteria search filtering, sorting, dynamic detail pages, currency conversion, carousels, and form validation) using pure Vanilla JavaScript.
- Maintain a centralized design system (CSS custom properties + Bootstrap 5.3.8) across a 5-person frontend team.
- Ensure zero-build static portability so the site runs directly in any browser or static hosting environment.

---

## Key Features

- **Regional Destination Catalog**: Dedicated overview (`destinations.html`) and 6 regional pages (Western Europe, South Africa, Scandinavia, Egypt, Asia, America) with interactive hover overlays and tour counts.
- **Interactive Tour Search & Filtering**: Filter 12 tour cards by destination, tour type, duration range (`1–3`, `4–7`, `8–14`, `15+` days), max price slider, minimum star rating, and feature checkboxes, with dynamic sorting by popularity, price, rating, or duration.
- **Interactive Room Search & Accommodation Suite**: Filter 6 room offerings by destination, price range, room category (Standard, Deluxe, Suite, Penthouse), amenities, and rating, paired with 6 dedicated room detail pages and a Room Cart checkout view.
- **Dynamic URL-Driven Detail Pages**:
  - `tour-details.html?tour=<slug>` dynamically renders any of 18 tours (gallery thumbnails, itinerary, inclusions, map link, FAQs, reviews, and rotating related tours).
  - `blog-details.html?post=<id>` dynamically loads any of 6 travel articles with tag lists, author metadata, previous/next navigation, and a validated comment form.
- **Persistent Multi-Currency Switcher**: Switch between `USD`, `EUR`, `GBP`, and `EGP` from the navbar; updates `[data-price-usd]` elements in real time and persists the user's preference in `localStorage`.
- **Multi-Mode Photo Gallery**: Features a custom mouse/touch draggable horizontal scrollbar, autoplay carousel, thumbnail switcher, and keyboard-accessible lightbox (`Esc`, `←`, `→`).
- **Comprehensive Form Validation & Toast System**: Shared Bootstrap 5 toast notifications and client-side validation for Login, Registration, Contact, Tour Booking, Service Enquiry, Room Cart, Newsletter, and Blog Comments.
- **Responsive Navigation & Micro-Interactions**: Sticky glassmorphism navbar with scroll shadow, viewport-adaptive multi-card carousels (1/2/3/4 cards), `IntersectionObserver`-driven animated stat counters, and smooth back-to-top scrolling.

---

## Application Screenshots

### Homepage & Hero Search
![Travora Homepage](docs/screenshots/homepage.png)
*Main landing page featuring the sticky navigation bar, currency switcher, hero showcase, overlapping quick-search bar, and animated statistics section.*

## Application Screenshots

<table>
  <tr>
    <td align="center" width="25%">
      <strong>Destinations Catalog</strong><br><br>
      <img src="docs/screenshots/destinations.png" width="100%" alt="Travora Destinations"><br>
      <sub>Regional destination directory with tour count badges and interactive card hover transitions.</sub>
    </td>
    <td align="center" width="25%">
      <strong>Tour Search & Multi-Criteria Filtering</strong><br><br>
      <img src="docs/screenshots/tour-search.png" width="100%" alt="Travora Tour Search"><br>
      <sub>Client-side tour discovery with sidebar filters and live sorting.</sub>
    </td>
    <td align="center" width="25%">
      <strong>Room Search & Accommodation Filtering</strong><br><br>
      <img src="docs/screenshots/room-search.png" width="100%" alt="Travora Room Search"><br>
      <sub>Accommodation search with price, category, amenities, and sorting filters.</sub>
    </td>
    <td align="center" width="25%">
      <strong>Photo Gallery</strong><br><br>
      <img src="docs/screenshots/gallery.png" width="100%" alt="Travora Photo Gallery"><br>
      <sub>Travel showcase with lightbox preview, draggable scrolling, and thumbnail navigation.</sub>
    </td>
  </tr>
</table>
---

## Technology Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Markup** | HTML5 | Semantic multi-page structure across 28 pages |
| **Styling** | CSS3 (`assets/CSS/Style.css`) | Design tokens (`:root` variables), custom components, hover transitions, responsive overrides |
| **UI Framework** | Bootstrap 5.3.8 (local bundle) | Responsive 12-column grid, navbar, modals, accordions, toasts, and form controls |
| **Interactivity** | Vanilla JavaScript (`assets/js/script.js`) | Dynamic routing/loaders, filtering/sorting, currency conversion, validation, carousels, lightbox |
| **Icons** | Bootstrap Icons 1.11.3 (CDN) | Consistent UI iconography |
| **Typography** | Google Fonts (`Neuton` & `Roboto`) | Editorial serif headings paired with clean sans-serif UI text |

---

## Architecture & System Workflow

Travora follows a **shared-asset, multi-page static frontend architecture**. All 28 HTML documents reference a unified CSS and JavaScript layer so styles and interactions remain consistent across pages while leveraging browser caching.

```mermaid
flowchart LR
    Home["index.html"] --> Dest["Destinations (7 pages)"]
    Home --> Tours["Tour Grid & Search"]
    Home --> Rooms["Room Grid & Search"]
    Home --> Content["Blog, Gallery, About, Services, Contact"]

    Dest --> TourDetail["tour-details.html?tour=slug"]
    Tours --> TourDetail
    Rooms --> RoomDetail["Room Detail Pages (6) & Room Cart"]
    Content --> BlogDetail["blog-details.html?post=id"]

    subgraph Shared["Shared Frontend Core"]
        CSS["bootstrap.min.css + Style.css"]
        JS["bootstrap.bundle.min.js + script.js"]
        LS["localStorage (tt-currency)"]
    end

    JS <--> LS
```

<details>
<summary><strong>View Detailed Architecture Breakdown</strong></summary>

- **Zero-Build Static Delivery**: Every page runs directly in the browser or on static hosts (GitHub Pages, Netlify, Vercel) without bundlers or backend APIs.
- **Five Functional Domains**:
  - **Core & Marketing** (`index.html`, `about-us.html`, `our-service.html`, `contact.html`, `gallery.html`)
  - **Destinations** (`destinations.html` + 6 regional catalogs)
  - **Tours** (`tour-grid.html`, `tour-search.html`, `tour-details.html`, `data-pricing.html`)
  - **Accommodation & Rooms** (`room-grid.html`, `room-search.html`, `room-cart.html` + 6 room detail pages)
  - **Editorial & Pricing** (`blog.html`, `blog-details.html`, `price-table.html`)
- **Progressive Feature Activation**: `assets/js/script.js` executes inside a single `DOMContentLoaded` listener and guards every page-specific module with DOM presence checks (`if (mainTourImg)`, `if (tsApplyBtn && tsCardsContainer)`, etc.), preventing null-reference errors on other pages.
- **Full Documentation**: See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the complete component matrix, CSS design tokens, sequence diagram, and design trade-offs.

</details>

---

## Core Technical Implementation

Travora combines a Bootstrap-first styling strategy with a single centralized Vanilla JavaScript controller (`assets/js/script.js`) that powers routing, filtering, currency conversion, and UI state across all 28 pages.

<details>
<summary><strong>View Technical Implementation Details</strong></summary>

- **Design System Tokens (`assets/CSS/Style.css`)**: Centralized CSS custom properties (`--tt-blue: #5c98f2`, `--tt-dark: #1e2d3d`, `--tt-text: #333333`) override Bootstrap primary states so brand styling propagates uniformly across all components.
- **URL Parameter Routing**: `URLSearchParams` powers both `tour-details.html?tour=<slug>` (18 tours with fallback defaults and slug aliases `paris-eiffel` / `paris-enquiry` → `paris`) and `blog-details.html?post=<id>` (6 posts with automatic Previous/Next pagination).
- **Client-Side Search & Sort Engine**: DOM `data-*` attributes (`data-dest`, `data-type`, `data-duration-days`, `data-price-usd`, `data-rating`, `data-features`, `data-amenities`, `data-popularity`) drive zero-latency filtering (combining exact matches, range sliders, OR-matched room types, and AND-matched amenities/features) and live DOM sorting.
- **Persistent Currency Conversion**: Selected currency (`USD`, `EUR`, `GBP`, `EGP`) is stored in `localStorage` under `tt-currency`, applied to `[data-price-usd]` elements on page load and after dynamic tour rendering, while skipping `.ts-card` and `.rs-card` metadata containers.
- **Reusable Validation & Toast Helper**: A shared `showToast(message, type)` utility dynamically creates and disposes Bootstrap 5 toasts for all 8 validated forms across the platform.

</details>

---

## My Role & Contributions

Travora was built by **KO Squad** (5 members) during the **120-hour NTI Web Design Training Program** (90 hours technical web design + 30 hours freelancing).

### Personal Contributions — Noura Maher Elamin (Team Leader & Web Designer)

- **System Architecture & Integration**: Defined the multi-page site structure, shared navigation system, relative path conventions, and unified integration of pages developed across the team.
- **Core Pages Developed**: Designed and implemented the **Home Page** (`index.html`), **Destinations** hub and regional pages, **Tour Search** (`pages/tour-search.html`), **Room Search** (`pages/room-search.html`), **Blog** (`pages/blog.html` & `pages/blog-details.html`), and **Contact** (`pages/contact.html`).
- **JavaScript Engineering**: Built and integrated the shared interactive layer in `assets/js/script.js`, including the multi-currency switcher with `localStorage`, multi-criteria tour and room search/sort engines, dynamic URL-based detail loaders, responsive multi-card carousels, `IntersectionObserver` counters, and client-side form validation with Bootstrap toasts.
- **UI Consistency & QA**: Enforced the shared color palette, typography (`Neuton` + `Roboto`), responsive breakpoints, and cross-page visual alignment while coordinating task ownership across teammates.

### Team Contributions (KO Squad)

| Member | Assigned Pages & Focus |
| :--- | :--- |
| **Ahmed Salah** | About Us (`about-us.html`), Our Service (`our-service.html`), Gallery (`gallery.html`) |
| **Lana Amr** | Room Grid (`room-grid.html`), Room Cart (`room-cart.html`), Price Table (`price-table.html`) |
| **Mariam Gamal** | Tour Grid (`tour-grid.html`), Date & Pricing (`data-pricing.html`) |
| **Nada Saad** | Project organization and team coordination support |

---

## Project Structure

<details>
<summary><strong>View Complete Project Structure</strong></summary>

```text
Travora-Travel-Website-main/
├── index.html                      # Main entry point (Homepage)
├── README.md                       # Project documentation
├── .gitignore                      # Git ignore rules
├── .vscode/
│   └── settings.json               # Live Server port configuration (5501)
├── assets/
│   ├── CSS/
│   │   ├── bootstrap.min.css       # Bootstrap 5.3.8 framework
│   │   └── Style.css               # Travora custom design system & page styles
│   ├── js/
│   │   ├── bootstrap.bundle.min.js # Bootstrap 5.3.8 JS + Popper
│   │   └── script.js               # Centralized interactive JavaScript controller
│   └── Images/                     # Static visual assets (destinations, tours, rooms, team, brand)
├── pages/
│   ├── about-us.html               # Company profile, team, and FAQ accordion
│   ├── our-service.html            # Travel services, video modal, and enquiry form
│   ├── contact.html                # Validated contact form and office details
│   ├── gallery.html                # Lightbox, carousel, and draggable horizontal gallery
│   ├── destinations.html           # All destinations overview
│   ├── america.html                # Regional destination pages (6)
│   ├── asia.html
│   ├── egypt.html
│   ├── scandinavia.html
│   ├── south-africa.html
│   ├── western-europe.html
│   ├── tour-grid.html              # Tour catalog grid
│   ├── tour-search.html            # Interactive tour filter & sort interface
│   ├── tour-details.html           # Dynamic URL-driven tour detail page (?tour=<slug>)
│   ├── data-pricing.html           # Tour departure dates & pricing schedule
│   ├── room-grid.html              # Accommodation catalog grid
│   ├── room-search.html            # Interactive room filter & sort interface
│   ├── room-cart.html              # Room booking cart & guest checkout form
│   ├── standard-room.html          # Individual room detail pages (6)
│   ├── standard-deluxe.html
│   ├── junior-suite.html
│   ├── grand-suite.html
│   ├── luxury-suite.html
│   ├── penthouse.html
│   ├── blog.html                   # Travel blog listing
│   ├── blog-details.html           # Dynamic URL-driven article view (?post=<id>)
│   └── price-table.html            # Comparative pricing plans
└── docs/
    ├── ARCHITECTURE.md             # Technical architecture documentation
    └── screenshots/                # Live application screenshots
        ├── homepage.png
        ├── destinations.png
        ├── tour-search.png
        ├── tour-details.png
        ├── room-search.png
        └── gallery.png
```

</details>

---

## Installation & Local Setup

Travora is a pure frontend application—no package manager, build step, or database is required.

<details>
<summary><strong>View Installation Instructions</strong></summary>

### Option 1: Open Directly in a Browser

1. Clone the repository:
   ```bash
   git clone https://github.com/nouramaherelamin/Travora-Travel-Website.git
   cd Travora-Travel-Website
   ```
2. Open `index.html` directly in any modern web browser.

### Option 2: Run with a Local HTTP Server (Recommended)

Using a local server matches production static hosting behavior and ensures clean URL query routing:

- **VS Code Live Server**: Open the folder in VS Code and click **Go Live** (configured for port `5501` in `.vscode/settings.json`).
- **Python**:
  ```bash
  python -m http.server 5501
  ```
- **Node.js**:
  ```bash
  npx serve -l 5501 .
  ```

Then visit `http://127.0.0.1:5501/index.html`.

</details>

---

## Usage

- **Switch Currency**: Use the currency dropdown in the top-right navbar (`USD`, `EUR`, `GBP`, `EGP`). Prices across pages update automatically and persist across reloads.
- **Filter Tours**: Navigate to **Search → Tour Search** (`pages/tour-search.html`), adjust destination, duration, price slider, rating, or feature checkboxes, and click **Apply Filters** or change **Sort by**.
- **Inspect Dynamic Tour Details**: Click any tour card or open `pages/tour-details.html?tour=austria` (or `paris`, `dubai`, `oahu`, `africa-safari`, `egypt-pyramids`, `argentina`, etc.).
- **Filter Rooms**: Navigate to **Search → Room Search** (`pages/room-search.html`) to filter accommodations by destination, price, room type, amenities, and rating.
- **Browse Dynamic Blog Posts**: Navigate to **Blog** (`pages/blog.html`) and select any article to load `pages/blog-details.html?post=1` through `?post=6`.

---

## Testing & Quality Assurance

Core static integrity, JavaScript syntax, and live browser rendering were verified across the repository.

<details>
<summary><strong>View Verification Summary</strong></summary>

- **JavaScript Syntax Check**: `node --check assets/js/script.js` passed with exit code `0`.
- **Internal Reference & Case-Sensitivity Audit**: Verified all 28 HTML files, `assets/CSS/Style.css`, and `assets/js/script.js` — **0 broken internal references** and **0 case mismatches** (safe for case-sensitive Linux/GitHub Pages hosts).
- **Live Browser Rendering**: Served locally on `http://127.0.0.1:5501` and rendered in headless Chrome across `index.html`, `destinations.html`, `tour-search.html`, `tour-details.html?tour=austria`, `room-search.html`, and `gallery.html` to confirm dynamic DOM injection, asset loading, and typography.

</details>

---

## Limitations

- **Frontend-Only Simulation**: Authentication modals, booking forms, room cart checkout, newsletter signups, and blog comments perform client-side validation and display confirmation toasts without persisting data to a backend or database.
- **Static Exchange Rates**: Currency conversion uses hardcoded client-side rates rather than a live FX API.
- **Hero Search Query Handoff**: Submitting the homepage hero search bar passes `?q=`, `?dest=`, and `?dur=` query parameters to `pages/tour-search.html`, but `tour-search.html` does not yet auto-populate its sidebar filters from those URL parameters on load.
- **External Icon & Font CDNs**: Google Fonts (`Neuton`, `Roboto`) and Bootstrap Icons 1.11.3 load from external CDNs and require internet connectivity for full visual fidelity.

---

## Future Improvements

- Connect tour, room, and blog catalogs to a REST/GraphQL backend with persistent booking and user authentication.
- Read URL query parameters (`q`, `dest`, `dur`) on `pages/tour-search.html` to pre-apply homepage hero searches automatically.
- Deduplicate shared navbar and footer markup via a lightweight templating tool or web components.
- Integrate a live currency exchange rate API and real-time room availability checks.
- Add automated end-to-end tests (e.g., Playwright) for search filtering, currency switching, and form validation flows.

---

## Author & Contact

<div align="center">

  **Noura Maher Elamin**

  <a href="https://www.linkedin.com/in/nouramaherelamin/">
    <img src="https://img.shields.io/badge/LinkedIn-Profile-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="https://github.com/nouramaherelamin">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>

</div>
