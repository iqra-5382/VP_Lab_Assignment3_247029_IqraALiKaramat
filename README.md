# Certo — Visual Programming Assignment 3
**Air University, Kharian Campus | CS-284L | Spring 2026**

## Project Overview
A pixel-perfect, responsive landing page conversion from Figma design (Certo template) using HTML5, custom CSS3, and Bootstrap 5. Zero JavaScript custom code — only Bootstrap's bundled JS for navbar collapse.

## Folder Structure
```
VP_Lab_Assignment3_<RollNo>_<Name>/
├── index.html              ← Main page
└── assets/
    ├── css/
    │   └── style.css       ← All custom styles
    └── images/             ← (Place exported Figma images here)
```

## Technologies Used
- HTML5 (semantic tags: header, nav, main, section, footer)
- Custom CSS3 (CSS variables, Flexbox, Grid, Media Queries)
- Bootstrap 5.3.3 via CDN
- Bootstrap Icons 1.11.3 via CDN
- Google Fonts: Syne + DM Sans

## Sections Built
1. **Navbar** — Sticky, blur backdrop, responsive collapse
2. **Hero** — Full dark gradient, stats, floating cards
3. **Brands** — Trusted company logos row
4. **Features** — 6 feature cards with hover effects
5. **How It Works** — 4-step process + kanban screenshot
6. **Testimonials** — 6 review cards (dark section)
7. **Pricing** — 3-tier pricing table (featured card)
8. **FAQ** — CSS-only accordion (no JavaScript)
9. **CTA** — Email signup call-to-action
10. **Footer** — 5-column links + social icons

## Responsive Breakpoints
| Breakpoint | Width     | Bootstrap Class |
|------------|-----------|-----------------|
| Mobile     | 360px+    | col-sm-*        |
| Tablet     | 768px+    | col-md-*        |
| Desktop    | 1200px+   | col-lg-*        |

## Design Variables (CSS Custom Properties)
See top of `assets/css/style.css` for all design tokens:
- Colors: --primary, --accent, --dark, --gray, --white
- Spacing/Radius: --radius-sm/md/lg/xl
- Typography: --font-display (Syne), --font-body (DM Sans)
- Shadows: --shadow-sm/md/lg

## Suggested GitHub Commit Plan (70+ commits)
- Initial project setup
- Add Bootstrap CDN + Google Fonts
- Add CSS variables / design tokens
- Add base reset and typography styles
- Build navbar HTML structure
- Style navbar with custom CSS
- Make navbar responsive (mobile toggle)
- Build hero section HTML
- Style hero background gradient
- Add hero badge + animated dot
- Style hero heading with gradient text
- Add hero CTA buttons HTML
- Style CTA buttons (primary + outline)
- Add hero statistics row
- Build hero SVG dashboard mockup
- Add hero floating cards
- Style hero image wrapper
- Add brands section HTML
- Style brands logos row
- Start features section HTML
- Add feature card component HTML (x6)
- Style feature cards with hover
- Add feature icon styling
- Build how-it-works section HTML
- Style step numbers (circles)
- Add how-it-works kanban SVG
- Style how-it-works layout
- Build testimonials section HTML
- Style testimonials dark background
- Style testimonial cards (glass effect)
- Add author avatar initials
- Build pricing section HTML
- Style pricing cards
- Style featured pricing card (blue)
- Add pricing badge (Most Popular)
- Style pricing feature list
- Style pricing CTA buttons
- Build FAQ section HTML
- Implement CSS-only accordion (checkbox trick)
- Style FAQ items with hover
- Build CTA section HTML
- Style CTA gradient background
- Style CTA email input form
- Build footer HTML (5 columns)
- Style footer brand and description
- Add footer social icon links
- Style footer navigation links
- Add footer divider and bottom bar
- Add back-to-top button
- Test mobile 360px layout
- Fix mobile hero heading size
- Fix mobile CTA form layout
- Fix mobile footer grid
- Test tablet 768px layout
- Fix tablet feature cards grid
- Fix tablet pricing cards layout
- Test desktop 1200px layout
- Fine-tune spacing and alignment
- Add CSS transitions throughout
- Add hover animation on feature cards
- Add hover animation on testimonial cards
- Add hover animation on pricing cards
- Optimize font loading (preconnect)
- Add meta description
- Fix semantic HTML structure
- Clean up CSS comments
- Final review and polish
- Update README
