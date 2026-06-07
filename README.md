# Nelluri Uday Kiran — Portfolio

Personal portfolio website with a 3D looping Three.js animation in the hero section.

## Tech
- Pure HTML + CSS + vanilla JS
- [Three.js](https://threejs.org/) (loaded via CDN) for the 3D scene
- Zero build step required — just one `index.html`

## Local preview
Open `index.html` directly in any modern browser.

## Deploy

### Vercel
1. Push this repo to GitHub
2. Import the repo at [vercel.com/new](https://vercel.com/new)
3. Framework: **Other** — Vercel auto-detects `vercel.json`
4. Click **Deploy**

### Netlify
1. Push this repo to GitHub
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**
3. Choose your repo — Netlify reads `netlify.toml` automatically
4. Click **Deploy site**

## Structure
```
porti/
├── index.html      ← main portfolio (everything self-contained)
├── vercel.json     ← Vercel deployment config
├── netlify.toml    ← Netlify deployment config
├── .gitignore
└── README.md
```
