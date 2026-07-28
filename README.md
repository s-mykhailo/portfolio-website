# Portfolio Website

A simple, modern, dark-themed, single-page portfolio site built with plain
HTML, CSS and JavaScript — no framework or build step required.

## Sections

- **About me** — short introduction as a Python developer in training
- **Skills** — Python, Telegram bots (aiogram), web scraping, local LLM
  integration, data analysis (pandas)
- **Projects** — placeholder cards for 3 projects (update with real
  descriptions and GitHub links once ready)
- **Contact** — Telegram handle and email placeholders

## Project structure

```
portfolio-website/
├── index.html   # page content/markup
├── style.css    # dark theme + responsive layout
├── script.js    # mobile nav toggle + small UI behavior
└── README.md
```

## Before you publish

Update these placeholders in `index.html`:

- `Your Name` (page title, hero heading, footer)
- The 3 project cards under `#projects` (description, tech tags, GitHub link)
- Telegram handle and email under `#contact`

## How to run locally

No installation needed. Either:

1. Double-click `index.html` to open it in your browser, or
2. Serve it locally for a more realistic preview:

   ```bash
   # Python 3 built-in server
   python -m http.server 8000
   ```

   Then open `http://localhost:8000` in your browser.

## How to deploy (free options)

**GitHub Pages**

1. Push this repo to GitHub.
2. Go to the repo's **Settings → Pages**.
3. Under "Build and deployment", set source to `Deploy from a branch`,
   branch `main`, folder `/ (root)`.
4. Your site will be live at `https://<username>.github.io/<repo-name>/`.

**Netlify / Vercel**

1. Sign in with your GitHub account.
2. Import this repository as a new site/project.
3. No build command is needed — leave it empty or set the output/publish
   directory to the repo root.
4. Deploy — you'll get a live URL automatically on every push.
