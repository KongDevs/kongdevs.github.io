# Mario Ebromares — Personal Portfolio & Interactive CV

[![Live Site](https://img.shields.io/badge/Live-kongdevs.github.io-10b981?style=flat-square)](https://kongdevs.github.io/)
[![Deploy](https://github.com/KongDevs/kongdevs.github.io/actions/workflows/deploy.yml/badge.svg)](https://github.com/KongDevs/kongdevs.github.io/actions)

Source code for my personal and professional portfolio as a **Data Engineer & Security-Focused Python Developer** (UPIICSA - IPN).

## Architecture & Key Features
* **Dual Interface (Zero Friction):** Combines an interactive **Terminal Mode** (`root@ebromares:~$`) for technical reviewers with a one-click **Executive Mode** optimized for recruiters and fast scanning.
* **Semantic & Accessible HTML:** Core experience, certifications, and project summaries render directly in static HTML (no blank screen without JavaScript) for SEO and accessibility.
* **Evidence-Based Skills:** Replaces arbitrary skill percentages with verifiable context (production experience, certifications, and public repositories).
* **Automated CI/CD:** Validated and deployed automatically via GitHub Actions to GitHub Pages.

## Project Structure
```text
kongdevs.github.io/
├── .github/workflows/   # HTML validation & GitHub Pages deployment
├── assets/              # Icons, branding, and downloadable ATS-ready PDF resume
├── css/                 # Modular stylesheets (terminal theme + executive layout)
├── js/                  # Terminal emulator engine & view switcher
├── index.html           # Landing entry point
└── cv.html              # Dual-mode interactive CV

**Orgullosamente Politécnico** | *Custos Sub Deo*
