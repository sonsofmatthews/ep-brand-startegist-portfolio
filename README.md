# Opeyemi Matthews — Portfolio Site

Personal portfolio site for **Opeyemi Matthews, EP & Brand Strategist**. Built as a single self-contained HTML file. No frameworks, no build tools, no dependencies to install.

---

## What's in this repo

```
/
├── index.html          ← The entire site (HTML + CSS + JS, all in one file)
└── README.md           ← This file
```

---

## How to view locally

Just open `index.html` in any browser. No server needed.

> **Note on videos:** YouTube thumbnails load from the internet, so you need an active connection to see them. The thumbnails link out to YouTube when clicked — this works everywhere, including locally.

---

## How to deploy on Vercel

This is the same workflow used for The Verse Project site.

### First time setup

1. Push this repo to GitHub (if not already there)
2. Go to [vercel.com](https://vercel.com) and log in with your GitHub account
3. Click **Add New > Project**
4. Select this repository from the list
5. Vercel will detect it as a static site automatically — no configuration needed
6. Click **Deploy**

Your site will be live at a `vercel.app` URL within about 60 seconds.

### Connecting a custom domain

1. In your Vercel project dashboard, go to **Settings > Domains**
2. Add your domain (e.g. `opeyemimatthews.com`)
3. Vercel will give you DNS records to add at your domain registrar (Namecheap, GoDaddy, etc.)
4. DNS propagation takes 5–30 minutes, then the site is live on your domain

### Updating the site

Every time you push a change to the `main` branch on GitHub, Vercel automatically redeploys. No manual steps.

```bash
# Make your edits to index.html, then:
git add index.html
git commit -m "Update portfolio copy"
git push
# Vercel picks it up automatically
```

---

## How to edit the site

Everything is in `index.html`. Open it in any code editor (VS Code recommended).

### Common edits

| What you want to change | Where to find it |
|---|---|
| Name / title in browser tab | `<title>` tag near the top |
| Nav logo | Search for `nav-logo` |
| Hero eyebrow text (e.g. location) | Search for `hero-eyebrow` |
| Hero subtitle paragraph | Search for `hero-subtitle` |
| Stats (15+, 6, MA) | Search for `hero-stat` |
| ONE Campaign copy | Search for `one-campaign` |
| Work card titles / descriptions | Each card has `data-title`, `data-desc`, `data-brand` attributes |
| YouTube video IDs | Each card has `data-vid="XXXXXXXXXXX"` — replace the ID |
| Capabilities section | Search for `cap-title` and `cap-body` |
| About / bio text | Search for `about-statement` and `about-body` |
| Contact email | Search for `mailto:` |
| Footer text | Search for `footer-name` and `footer-copy` |

### Changing a YouTube video

Find the work card you want to update. Each card looks like this:

```html
<div class="work-card large"
     data-vid="M1_bUKRrsCo"
     data-brand="Globacom"
     data-title="GLO Football Campaign"
     ...>
```

Replace the value in `data-vid` with the new YouTube video ID. The video ID is the part after `?v=` in a YouTube URL:

```
https://www.youtube.com/watch?v=M1_bUKRrsCo
                                ^^^^^^^^^^^
                                this part
```

### Colours

All colours are defined as CSS variables at the top of the `<style>` block:

```css
--gold: #c9a84c;
--gold-light: #e8c97a;
--black: #080808;
--white: #f5f0e8;
--muted: #6b6560;
```

Change these to retheme the entire site.

---

## Fonts used

Loaded from Google Fonts — requires internet connection to render correctly.

| Font | Used for |
|---|---|
| Cormorant Garamond | Headlines, display text, italic accents |
| Neue Haas Grotesk Display Pro | Body text, UI labels |
| DM Mono | Eyebrows, tags, metadata |

---

## Videos and thumbnails

All video thumbnails are pulled automatically from YouTube using the video ID:

```
https://img.youtube.com/vi/VIDEO_ID/maxresdefault.jpg
```

Clicking any thumbnail opens the video on YouTube in a new tab. There are no embedded iframes — this means the site works from `file://`, from Vercel, from any environment without YouTube embed restrictions.

---

## Performance notes

- The entire site is one HTML file with no external JS libraries
- Images load lazily (`loading="lazy"` on all thumbnails)
- Fonts are preconnected for faster load
- No tracking, no analytics, no cookies

---

## Browser support

Works in all modern browsers: Chrome, Safari, Firefox, Edge.

Custom cursor animations are desktop-only and are automatically hidden on mobile (screens under 960px wide).

---

## Contact

**Opeyemi Matthews**
sonsofmatthew@gmail.com
