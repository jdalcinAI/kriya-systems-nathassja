# KRIYĀ Systems website

A copy of the live site at https://kriya.systems, downloaded on 4 December 2026.

It is a plain static site: HTML pages with their CSS and JavaScript inside them, plus images. There is no build step.

## Pages

| Path | Page |
|---|---|
| `index.html` | Home page |
| `concepts/` | Try-it samples (restaurant, gym, salon, vet clinic) with prices |
| `axiom/`, `kriya/`, `ludwig/`, `pawinbali/`, `pettycash/` | Case studies |
| `consent.js` | Cookie banner, shared by every page |
| `img/` | Screenshots used on the case study pages |
| `og/` | Preview images shown when a page is shared on social media |

## Run it locally

Serve the folder with any static web server, then open http://localhost:8000:

```
python -m http.server 8000
```

Use a server rather than opening `index.html` straight from disk, so links like `concepts/` open the right page.

## Loaded from other sites

These still come from the internet, the same way the live site loads them:

- Fonts from Google Fonts
- Sample photos on the Concepts page from Unsplash

## What isn't included

- The original source files and history. The live site's repository isn't public, so this copy is the published output.
- The password-locked proposal tool at proposal.kriya.systems, which is a separate site.

## Shared copy

This copy is published with GitHub Pages at https://jdalcinai.github.io/kriya-systems-nathassja/ so it can be shared. Every page has a `noindex` tag, so search engines leave it out, and a `canonical` link that points to the real site at kriya.systems. `.nojekyll` makes GitHub serve the files exactly as they are.
