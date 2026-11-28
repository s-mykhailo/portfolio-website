# S-Mykhailo — Portfolio

Hey, this is my personal portfolio site — a single page where I show what
I'm learning and building as a Python developer. I kept it plain HTML, CSS
and JavaScript on purpose: no framework, no build step, no dependencies to
install. Anyone can open the files and see exactly how it works.

## What's on the page

- **About me** — a short, honest intro: I'm a student learning Python dev,
  currently focused on automation and data-scraping tools, and open for
  freelance work
- **Skills** — the stack I actually use: Python, Telegram bots (aiogram),
  web scraping (BeautifulSoup/Selenium), local LLMs, pandas, plus the
  supporting stuff — APIs, databases, task scheduling
- **Projects** — a few things I've built, with links to the actual repos
- **Contact** — Telegram and email, the fastest ways to reach me

## Running it locally

There's nothing to install. Pick whichever is easier:

- Just open `index.html` in your browser, or
- Run a tiny local server if you want it to behave exactly like the
  deployed version:

  ```bash
  python -m http.server 8000
  ```

  then visit `http://localhost:8000`.

## Project structure

```
portfolio-website/
├── index.html   # all the content and markup
├── style.css    # dark theme, animations, responsive layout
├── script.js    # mobile nav, scroll effects, particle background
└── README.md
```

## Deploying it

Two free options I'd actually use:

**GitHub Pages** — push this repo to GitHub, then in the repo's
**Settings → Pages** set the source to the `main` branch, root folder.
It'll be live at `https://<username>.github.io/<repo-name>/` within a
minute or two.

**Netlify or Vercel** — connect your GitHub account, import this repo,
skip the build step (there isn't one), and every push after that deploys
automatically.

## A note if you're a client looking at this

This site (and the code behind it) is a real, working example of how I
build things — not a mockup. If you want to see how I approach a project
you have in mind, my contact details are on the page, or just message me
on Telegram.

---

## Автооновлення та автор

Сервіси автооновлюються з GitHub.

- Репозиторій: https://github.com/s-mykhailo/portfolio-website
- Канал: https://t.me/s_mykhailo_dev
- Автор: https://t.me/savchenko_mykhailo
