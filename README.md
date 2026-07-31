# 23rd

The landing page for **23rd, the company of open innovation** — currently dormant.

> sleeping for now. expected wake-up: 2031 q4.

Live at **[23rd.utku.space](https://23rd.utku.space)**.

## What this is

A single static page. No build step, no framework, no dependencies — open
`index.html` in a browser and that is the whole site.

It carries the same design system as [utku.space](https://utku.space) and
[news.utku.space](https://news.utku.space): pure black/white theming with a
day/night toggle, self-hosted Newsreader + Playfair Display, and the fixed
`assets/bg.png` artwork behind everything.

## Layout

```
index.html          the page — markup, styles and scripts all inline
CNAME               23rd.utku.space
.nojekyll           serve the files as-is, no Jekyll pass
robots.txt
assets/
  bg.png            fixed background artwork (shared with utku.space)
  favicon.svg
  fonts.css         @font-face declarations
  fonts/            Newsreader + Playfair Display woff2 subsets
MANIFESTO.md        the 22 milestones, in prose
LICENSE
```

## Hosting

GitHub Pages serves `main` at the repository root. `CNAME` pins the custom
domain; a DNS `CNAME` record points `23rd` at `mutkuoz.github.io`. Pushing to
`main` is the deploy.

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. Use a server rather than `file://` — the
font, background and favicon paths are absolute.

## License

MIT — see [LICENSE](LICENSE).
