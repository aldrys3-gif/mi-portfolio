# leonardogarciar.com

Personal portfolio of **Leonardo Garcia R.** — Systems Administrator (Azure · Microsoft 365 · VMware · Active Directory), moving into DevOps.

🌐 **Live:** https://leonardogarciar.com

## Stack

- Static HTML + CSS + a few lines of vanilla JS — no framework, no build step
- Bilingual (EN default / ES), switched client-side with `body[data-lang]`; the visitor's choice is stored in `localStorage`
- Hosted on GitHub Pages, DNS on Cloudflare

## Structure

```
index.html      # single page, all content in EN + ES blocks
css/style.css   # styles
img/            # hero photo (WebP + JPEG fallback), Open Graph preview image
files/          # downloadable CV and portfolio (PDF)
favicon.svg
```

## Local preview

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## Adding content

Every visible text exists twice: once in `.lang-en` / `.lang-en-block` and once in `.lang-es` / `.lang-es-block`. Update both.
