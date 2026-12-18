# Kumaran Karthik - Personal Website

Static HTML/CSS/JS academic and robotics portfolio with Light and Dark modes. Ready for direct GitHub Pages deployment with no build step.

## Structure

```text
portfolio/
├── index.html                           # Home (Bio, Featured Projects, Publications, Experience, Skills)
├── README.md
├── assets/
│   ├── css/style.css                    # Theme color variables and responsive styles
│   ├── js/main.js                       # Theme toggle, category filter, expandable details, BibTeX copy, image modal
│   └── images/
│       ├── profile.svg                  # Avatar placeholder (replace with profile.jpg)
│       └── projects/                    # Experiment figures for ECE 285 and CSE 276A
├── files/
│   └── Kumaran_Karthik_CV.pdf           # Embedded CV PDF
├── cv/index.html                        # CV page
├── publications/index.html              # Publications page
└── projects/
    ├── index.html                       # 7-project visual card grid with filters
    ├── dppo-recovery/index.html         # Recovery-Aware DPPO (ECE 285)
    └── cse276-rover/index.html          # Autonomous Rover EKF-SLAM (CSE 276A)
```

## Customization

1. **Colors:** Edit CSS variables at the top of `assets/css/style.css` (`:root` for Light Mode, `html[data-theme="dark"]` for Dark Mode).
2. **Profile Photo:** Save a square photo to `assets/images/profile.jpg` and replace `profile.svg` in `index.html`, `projects/index.html`, `publications/index.html`, and `cv/index.html`.
3. **Links:** Update `https://scholar.google.com/` and `https://www.linkedin.com/` across the four main pages (GitHub links to `https://github.com/kumaran-3527`).
4. **CV PDF:** Replace `files/Kumaran_Karthik_CV.pdf` using the same filename.

## Local Preview

```bash
cd portfolio
python3 -m http.server 8000
```
