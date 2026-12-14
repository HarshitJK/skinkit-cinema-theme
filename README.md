# SkinKit – Cinema: Cinematic Experience

A cinematic frontend theme developed as part of my internship at Hashi Tech.

## Overview

Cinema is a responsive, single-page SkinKit theme inspired by independent filmmaking and cinematography. The sample website showcases FRAME, a fictional film production studio.

## Features

- Light and dark modes with persistent appearance preferences.
- Responsive layouts for desktop, tablet and mobile.
- Film category tabs and film detail dialogs.
- Interactive filmstrip gallery and SVG-based showreel.
- Production timeline and animated statistics.
- Contact form with local demonstration validation.
- Reusable SkinKit UI components.

## Technologies Used

HTML5, CSS3, vanilla JavaScript and SVG. No external frameworks or runtime dependencies are required.

## Theme Structure

```text
cinema-skinkit/
├── sample.html
├── README.md
├── AGENT.md
├── manifest.json
├── css/cinema.css
├── js/cinema.js
└── assets/
    ├── favicon.svg
    └── brand-mark.svg
```

## Run Locally

Open a terminal in the theme directory and run:

```bash
python -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000/sample.html in your browser.

The showreel is an illustrated slideshow, and the contact form does not send or store personal information.
