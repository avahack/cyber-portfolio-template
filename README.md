# Cybersecurity & AI Security Portfolio Template

A fast, zero-build, multi-page static portfolio template for Application Security Engineers, Penetration Testers, and AI Red Teamers. Styled after [Dan-Duran/hak3r](https://github.com/Dan-Duran/hak3r) with `Anonymous Pro` monospace typography, stark black/white surfaces, sharp `0px` corners, green accents, and dark mode by default.

Works both when opened directly from disk (`file:///...`) and when hosted on GitHub Pages.

## Features

- **Multi-page structure**: Dedicated pages for Home, Research, Projects, Experience, Writing, Certifications, and Contact, plus a custom `404.html`.
- **Dark mode by default + Light toggle**: Persists preference in `localStorage`.
- **Zero build step**: Plain HTML, CSS, and vanilla JavaScript with `.nojekyll` included for instant GitHub Pages deployment.
- **Click-to-copy email**: Clicking the email link copies the address directly to the clipboard (`navigator.clipboard` with fallback for local `file://` preview).
- **Filterable projects**: Category filter pills (`All`, `AI Security`, `Offensive / AppSec`, `AI Systems`) on `projects/index.html`.
- **Certifications showcase**: Side-by-side featured certificate previews + badge cards with direct verification links.
- **Recruiter print view**: Clean `@media print` stylesheet and a **Print / Save PDF** button on `experience/index.html`.
- **Back-to-top button & responsive mobile nav**: Built in without frameworks or dependencies.

## Structure

```text
.
├── index.html                  # Home / Overview
├── research/index.html         # Research areas & active labs
├── projects/index.html         # Filterable projects list
├── experience/index.html       # Timeline, skills matrix & education
├── writing/index.html          # Articles, talks & community
├── certifications/index.html   # Featured certs & badge grid
├── contact/index.html          # Direct contact cards
├── 404.html                    # Custom 404 page
├── css/style.css               # Theme stylesheet
├── js/main.js                  # Theme toggle, nav, filters, copy & print
├── favicon.svg                 # Site icon
├── .nojekyll                   # Bypass Jekyll on GitHub Pages
└── assets/certs/               # Certificate previews & badges/
```

## Quick Start

1. Search and replace the placeholder identity across all `.html` files and `js/main.js`:
   - `Your Name` and `yourhandle`
   - `you@example.com`
   - `https://github.com/yourhandle`, `https://www.linkedin.com/in/yourhandle/`, `https://medium.com/@yourhandle`
2. Replace the placeholder images in `assets/certs/` and `assets/certs/badges/` with your own certificate screenshots and vendor badges, then update verification links in `certifications/index.html`.
3. Update work history, skills, projects, and articles across `experience/index.html`, `projects/index.html`, `research/index.html`, and `writing/index.html`.
4. Open `index.html` in a browser to preview locally, then push the repository to GitHub (`<username>.github.io` or enable GitHub Pages in repo settings).

## Credits

- Template created by [Bhanuprathap Reddy](https://avahack.github.io/) (MIT).
- Visual design inspired by [Dan-Duran/hak3r](https://github.com/Dan-Duran/hak3r) (MIT).
