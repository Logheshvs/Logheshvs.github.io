<div align="center">

# Loghesh Vijayakumar Santhi
### Data Analyst · Portfolio Website

**I turn messy operational data into dashboards people actually act on.**

[![Live site](https://img.shields.io/badge/LIVE-logheshvs.github.io-4fd1c5?style=for-the-badge&logo=githubpages&logoColor=white)](https://logheshvs.github.io/)
![Hosted on GitHub Pages](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-7c8cff?style=for-the-badge&logo=github&logoColor=white)
![No framework](https://img.shields.io/badge/stack-HTML%20%C2%B7%20CSS%20%C2%B7%20JS-0b1020?style=for-the-badge)
![No build step](https://img.shields.io/badge/build%20step-none-0b1020?style=for-the-badge)

[**View the live site →**](https://logheshvs.github.io/)

<img src="docs/hero.jpg" alt="Hero section: headline, photo and About me" width="100%">

</div>

---

## Contents
[What this is](#what-this-is) · [Screenshots](#screenshots) · [Features](#features) · [How it was built](#how-it-was-built) · [Design decisions](#design-decisions) · [Tech stack](#tech-stack) · [Run it locally](#run-it-locally) · [Project structure](#project-structure) · [Accessibility, privacy and compatibility](#accessibility-privacy-and-compatibility) · [Inspiration and credits](#inspiration-and-credits) · [Data and image sources](#data-and-image-sources) · [Licence and reuse](#licence-and-reuse)

## What this is
A single-page personal portfolio for a Data Analyst (MSc Business Analytics, University of Galway, Ireland). It shows who I am, the tools I use, what I have built, where I have worked and studied, and verified certificates, plus an interactive dashboard that demonstrates the way I present data.

It is one hand-written `index.html` with no framework, no bundler and no build step. Open the file and it works.

## Screenshots

| Skills, as logo tiles | Projects, each with a real image |
|---|---|
| <img src="docs/skills.jpg" alt="Skills grouped into logo tiles"> | <img src="docs/projects.jpg" alt="Project cards with photo thumbnails"> |

**Interactive dashboard: FIFA World Cup 2026** (real data; group explorer, 48-team scatter, Golden Boot race, and the SQL behind each view)

<img src="docs/dashboard.jpg" alt="World Cup 2026 interactive dashboard" width="100%">

**Experience and education timeline** (the glowing line fills as you scroll)

<img src="docs/timeline.jpg" alt="Image-led alternating timeline" width="100%">

**Certificates and letters** (sensitive details redacted)

<img src="docs/certificates.jpg" alt="Certificate gallery" width="100%">

**On a phone**

<img src="docs/mobile.jpg" alt="Mobile layout" width="260">

## Features
- **Claude Certifications tab** right under the hero: six verified Claude Academy completion badges (Claude 101, Claude Code 101, Claude Platform 101, Building with the Claude API, Introduction to Model Context Protocol, AI Fluency), each linking to its verification page.
- **Resume button** in the hero that opens a PDF copy of my resume in a new tab (phone number removed).
- **AI & Claude skills card** plus skills grouped into BI, languages, ML libraries and frameworks, cloud and notebooks, and business analysis.
- **Live Matrix-style code rain in dark mode** (the default light theme has none, for a cleaner professional look), drawn on a canvas, over a WebGL shader wallpaper whose four scenes morph into each other (flowing contours, aurora ribbons, a data-grid terrain and a dot-matrix radar). A cursor glow and a particle network sit on top.
- **Calm by default.** New visitors get the static page and a banner that offers "Motion on". The choice is remembered.
- **Interactive World Cup 2026 dashboard** built with plain SVG and JavaScript: group explorer, scatter plot with tooltip and team search, animated Golden Boot bars, count-up KPIs, and a "Show the SQL behind this view" panel.
- **Skills as logo tiles**, grouped by purpose, with a lift and brand-colour glow on hover.
- **Image-led experience timeline** with a scroll-driven progress line and lit-up nodes.
- **Project cards** with filters (All / Research / Analytics / Power BI) and expandable case studies.
- **Certificate gallery** with framed thumbnails and verification links.
- **Light theme by default and a dark theme**, labelled by the action ("Dark mode" / "Light mode"), remembered between visits.
- **Gmail, LinkedIn and GitHub** shortcuts. The email link opens a Gmail compose window, and there is also a normal mail-app link.
- **Responsive** from 320 px phones to large desktops, with a hamburger menu on small screens.

## How it was built
The site was designed and built step by step with an AI coding assistant ([Claude Code](https://claude.com/claude-code)) working in my local folder, with me setting direction, reviewing each result and supplying all facts. Every claim on the site comes from my own résumé, my own writing or the public sources listed below.

1. **Brief and content.** I chose the layout vision, supplied my résumé, About text and certificates, and set the rules: my full name everywhere, "Ireland" whenever Galway is mentioned, and nothing invented.
2. **First draft.** A single-page structure (hero, skills, projects, experience, contact) was drafted, then pushed much further after I asked for more depth and more flash.
3. **Merging ideas, not copying.** I looked at several portfolios for patterns (hero with a one-line pitch, About beside the headline, numbered sections, project case studies, a live demo) and combined them into an original design. See [Inspiration and credits](#inspiration-and-credits).
4. **Base point and experiments.** The first good version was tagged `base`; further changes went on an `experimental` branch, so I could always go back. When the result was good, it was merged and became the new `base`.
5. **Images for every section.** Certificates became framed thumbnails. The same visual formula (a large framed image, a consistent ratio, hover zoom, a clear title and link) was then applied to projects, education and the timeline.
6. **Live wallpaper.** A static background was replaced by a fragment-shader wallpaper, then a Matrix-style rain layer. Both pause in hidden tabs and render at reduced resolution to stay light.
7. **Readability pass.** Text was enlarged, panels were frosted, and contrast was checked against WCAG so the background never competes with the words.
8. **Privacy pass.** The phone number is not on the site. Certificate images are rendered and redacted (IDs, personal emails and phone numbers blacked out) rather than publishing the original PDFs.
9. **Testing.** Screenshots at many widths, a horizontal-overflow check at 14 viewport widths, a missing-file and filename-case check, JavaScript error scans, and contrast calculations. The checks found real bugs, including a nav that overflowed on laptops, no menu on phones, and a CSS typo that hid the SQL panel, and they were fixed.
10. **Publishing.** Pushed to a `username.github.io` repository and served by GitHub Pages.

## Design decisions
| Decision | Why |
|---|---|
| Single file, no framework | Nothing to install or break. Fast to load, easy to host anywhere. |
| Light theme by default, with a dark theme one click away | Light reads as clean and professional for first-time visitors; dark suits the tech look and the code rain. The choice is remembered. |
| Manrope, DM Serif Display, DM Mono | A clean sans for reading, a serif for personality, a mono for labels. |
| Numbered sections with big outlined numerals | Gives each section a clear entrance and a sense of progress. |
| Real photos and logos on thumbnails | Visual anchors make cards feel finished and keep attention. |
| Motion is opt-in | The page is complete and calm by default. Motion is an enhancement. |
| Real data in the demo | A World Cup dataset is something everyone can sanity-check. |

## Tech stack
- **HTML5, CSS3** (custom properties, `color-mix()`, grid, `backdrop-filter`) and **vanilla JavaScript**
- **WebGL** fragment shader for the wallpaper, **Canvas 2D** for the code rain and particle network, **SVG** for the charts
- **IntersectionObserver** for reveal-on-scroll and the count-up tiles
- **Google Fonts**, **GitHub Pages** hosting
- Python (PyMuPDF) to render and redact certificate PDFs; headless Edge for screenshots and tests

## Run it locally
```bash
git clone https://github.com/Logheshvs/Logheshvs.github.io.git
cd Logheshvs.github.io
# just open index.html, or serve it:
python -m http.server 8000     # then visit http://localhost:8000
```

## Project structure
```
.
├── index.html        # the whole site: markup, styles and scripts
├── resume.pdf        # resume (phone number removed)
├── logo.svg          # logo and favicon
├── photo.jpg         # profile photo
├── logos/            # skill and tool logos (SVG)
├── img/              # project and campus photos, university logos
├── certs/            # certificate and letter images (redacted)
├── docs/             # screenshots used in this README
└── README.md
```

## Accessibility, privacy and compatibility
- **Contrast:** text colours were calculated against WCAG 2.x (4.5:1 for body text). Both themes pass.
- **Keyboard:** visible focus outlines, a skip link, and an Escape-closable mobile menu. The dashboard tabs and chart dots are keyboard-reachable.
- **Motion:** the page is static by default, a toggle controls all animation, and animation pauses when the tab is hidden.
- **Privacy:** no phone number, and no analytics or cookies of its own (the page does load fonts from Google Fonts). The only things stored in the browser are the theme and motion preferences.
- **Compatibility:** tested in Chromium (Edge) at desktop and phone widths. It uses standard features supported by current Chrome, Edge, Safari and Firefox, with a CSS fallback if WebGL is unavailable. It has not been tested on every real device.

## Inspiration and credits
- **Portfolio patterns:** I studied the structure of several public data-analyst and developer portfolios for ideas (hero pitch, About beside the headline, project case studies, an interactive demo). One of them, [destinetheanalyst.github.io](https://destinetheanalyst.github.io/), was the starting reference. **No code, text or assets were copied from it.** The design here is my own.
- **Code rain:** an homage to the digital rain from *The Matrix* (1999). It is drawn from scratch with Canvas, using no film assets.
- **Skill-grid and timeline ideas:** common patterns such as brand-icon grids with colour on hover, and scroll-driven timelines. See, for example, this [guide to responsive skill icons](https://dev.to/chrisbenjamin/responsive-skill-icons-for-your-portfolio-tutorial-2270).
- **Built with** [Claude Code](https://claude.com/claude-code) (AI-assisted), under my direction and review.
- **Fonts:** [Manrope](https://fonts.google.com/specimen/Manrope), [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display) and [DM Mono](https://fonts.google.com/specimen/DM+Mono), via Google Fonts (SIL Open Font Licence).
- **Icons:** logos delivered through [Iconify](https://iconify.design/) from the *SVG Logos* (CC0), *vscode-icons* (MIT), *Material Design Icons* (Apache 2.0) and *Simple Icons* (CC0) sets. All product names and logos are trademarks of their respective owners and are used only to identify the tools.

## Data and image sources
**Dashboard data:** group tables, scorers and totals from the [2026 FIFA World Cup](https://en.wikipedia.org/wiki/2026_FIFA_World_Cup) article on Wikipedia (text under CC BY-SA 4.0), which sources them to FIFA.

**Photos** (from Wikimedia Commons):

| Used for | File | Author | Licence |
|---|---|---|---|
| Sugarcane project | *Sugarcane Field, Srirangapatna, Karnataka* | Timothy A. Gonsalves | CC BY-SA 4.0 |
| MSc card | *County Galway, NUI Galway Quadrangle* | Dieglop | CC BY-SA 4.0 |
| BSc card | *CHRIST (Deemed to be University) Pune Lavasa Campus, Central Block* | Albert p Francis | CC0 |
| HealthAI project | *US Navy 030423-N-6967M-090* (ICU monitoring) | U.S. Navy | Public domain |
| Analytics project | *Marketing dashboard* | HelicalInsight OpenSourceBI | CC BY-SA 4.0 |

The University of Galway and Christ University logos belong to those institutions and are shown only to identify them.

The profile photo, certificates and letters are mine and are published with sensitive details redacted.

## Licence and reuse
This is a personal portfolio. The **text, profile photo, certificates and personal details are © Loghesh Vijayakumar Santhi, all rights reserved**. You are welcome to take **inspiration** from the layout and ideas, but please build your own version with your own content rather than copying the site wholesale. Third-party images, logos and data keep their own licences, listed above.

---

<div align="center">

**Open to Data Analyst roles.** [Say hello on LinkedIn](https://www.linkedin.com/in/loghesh) · [GitHub](https://github.com/Logheshvs)

</div>
