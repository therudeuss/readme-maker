# README Maker

**Build a clean GitHub profile README in the browser.**

A single-page generator: fill in your details, watch the markdown build live, then copy it or download `README.md`. No signup, no server, nothing leaves your browser.

[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![No dependencies](https://img.shields.io/badge/dependencies-none-ff5b2e?style=for-the-badge)](https://github.com/therudeuss/readme-maker)

**Live site:** https://therudeuss.github.io/readme-maker/

---

## What it does

You fill the form on the left. The markdown on the right updates as you type, with a rendered preview so you can see exactly how it will look on GitHub.

| Section | What you get |
| --- | --- |
| Design | Template, badge style, accent colour |
| Header | Name, tagline, pronouns, avatar, typing text, open to work badge |
| About | Currently working on, learning, collaborating, ask me about, location, fun fact |
| Links | 16 places: GitHub, X, LinkedIn, website, email, YouTube, Instagram, Telegram, Dev.to, Hashnode, Medium, CodePen, Stack Overflow, Kaggle, LeetCode, Discord |
| Skills | Comma separated list, known names get their own logo and colour |
| Projects | Repeatable rows with name, link, description and stack |
| GitHub stats | Stats card, top languages, streak, trophies, profile views, 8 card themes |
| Extras | Random dev quote, activity graph, WakaTime stats |
| Support | Buy Me a Coffee, GitHub Sponsors, Ko-fi, Patreon |
| Custom section | Your own heading and markdown text |

## Features

- Four templates: **Classic** (centered header with badges), **Minimal** (plain markdown, no images), **Badges** (badge-heavy, every section on) and **Table** (about shown as a clean table)
- Badge style (for-the-badge, flat, flat-square, plastic, social) and an accent colour of your choice
- **Import from GitHub**: type a username and the name, bio, location and links fill themselves from the GitHub API
- Live rendered preview and a raw markdown tab
- Copy to clipboard, or download `README.md` directly
- 60+ skill names mapped to their logo and brand colour, anything else becomes a plain badge
- Your inputs are saved in `localStorage`, so a refresh keeps your work
- Move sections up and down with the arrows on each heading — the markdown follows the same order
- Dark and light theme, follows your system setting until you pick one
- Sample data and Reset buttons
- Single file, no build step, no external JavaScript library
- Works offline once loaded

## How to use

1. Open the [live site](https://therudeuss.github.io/readme-maker/)
2. Pick a template and fill in your details
3. Copy the markdown or download `README.md`
4. Create a repository named exactly like your GitHub username, add `README.md` to it and push

GitHub then shows that README on your profile page.

## Run locally

Download `index.html` and open it in a browser. That is the whole app.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site — markup, styles and script in one file |
| `og.png` | Social preview image |
| `robots.txt` | Search engine rules |
| `sitemap.xml` | Sitemap for search engines |
| `README.md` | This file |

---

Built by [therudeuss](https://github.com/therudeuss).
