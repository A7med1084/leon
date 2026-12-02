# Leon — Creative Agency Template

A fully responsive, minimal agency website template built with pure **HTML & CSS** — no frameworks and no build step.

![Leon — landing page preview](preview.jpg)

## Live Demo

**[leon.ahmedanwar.site](https://leon.ahmedanwar.site/)**

## Sections

- **Header** — logo plus a CSS-only hamburger menu (checkbox toggle, no JavaScript)
- **Landing** — full-screen mountain hero: "Hello There! We are Leon — Super Creative & Minimal Agency Web Template"
- **Features** — three highlights: Tell Us Your Idea · We Will Do All The Work · Your Product Is Worldwide
- **Services** — Graphic Design, UI & UX, Web Design and Web Development
- **Portfolio** — three project cards
- **About** — the studio's story with a framed image composition
- **Contact** — "Feel free to drop us a line" with social links
- **Footer**

## Features

- Fully responsive layout — mobile, tablet and desktop
- The famous oversized section headings with a subtitle overlapping them
- CSS custom properties for the main color, section padding and backgrounds
- Smooth scrolling to sections from the menu
- Font Awesome icons and the Work Sans typeface

## Built With

- HTML5
- CSS3 — flexbox, grid, custom properties
- Font Awesome 6 (bundled locally in `css/all.min.css`)
- Normalize.css
- Google Fonts — Work Sans

## Run Locally

No build step needed — open `index.html` in your browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project Structure

```text
leon/
├── index.html       # the whole page (header, sections, footer)
├── preview.jpg      # screenshot used in this README
├── css/
│   ├── style.css    # main stylesheet
│   ├── normalize.css
│   └── all.min.css  # Font Awesome
└── images/          # logo, landing and section images
```

## License

Released under the MIT License — see [LICENSE](LICENSE).

## Author

**Ahmed Anwar** — front-end developer
Portfolio: [ahmedanwar.site](https://www.ahmedanwar.site/)
