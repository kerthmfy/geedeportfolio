# geedeportfolio

Personal portfolio site of **Kerth Michael Yadao** — the final requirement for Purposive Communication: a digital portfolio covering professional communication in writing, on paper, on video, and over the long term.

**Live site:** https://kerthmfy.github.io/geedeportfolio/

## Pages

| File | What it is |
|------|------------|
| `index.html` | Front page with the plugboard links |
| `letter.html` | Application letter (readable on the page, plus the PDF) |
| `cv.html` | Curriculum vitae |
| `video.html` | Self-introduction video |
| `roadmap.html` | Career roadmap |
| `404.html` | Custom not-found page for GitHub Pages |

## Assets

- `style.css` – the whole design system in one stylesheet (no build step)
- `photo.jpg` – portrait used in the hero and social previews
- `favicon.svg` – bold “K” favicon
- the signed application letter PDF at the repo root

## Development

Plain HTML and CSS, no dependencies. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

Then visit http://localhost:8000.

Deployed from `main` with GitHub Pages.
