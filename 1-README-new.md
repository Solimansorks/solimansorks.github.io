# solimansorks.github.io

The personal site of **Mohamed Soliman**, backend engineer and team lead: Laravel, multi-tenant SaaS, queues and databases.

Live at **https://solimansorks.github.io**

Hand-written HTML and CSS. No framework, no build step, no JavaScript, no analytics, no cookie banner. The whole site is two files you can open and edit: `index.html` and `style.css`.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site: header, the five sections, footer, metadata and structured data. |
| `style.css` | All layout and type. Design tokens (colors, fonts, gutter) are CSS variables in the `:root` block at the top. Breakpoints at 1000px and 760px. |
| `fonts.css` | `@font-face` rules for the self-hosted fonts. |
| `newsreader.woff2`, `public-sans.woff2`, `plex-mono-400.woff2`, `plex-mono-500.woff2` | The four font files, latin subset. Newsreader, Public Sans and IBM Plex Mono are under the SIL Open Font License. They live in the repo so no request goes to Google Fonts. |
| `shot-*.webp` | Project screenshots, two sizes per project: `shot-<name>-600.webp` (600px wide) and `shot-<name>.webp` (1000px wide). Wired through `srcset`, so a phone downloads the small one. |
| `og.png` | 1200x630 image used for link previews (`og:image`). |
| `mohamed-soliman-cv.pdf` | The one-page CV linked from the contact section. |
| `robots.txt`, `sitemap.xml` | Crawler rules and the single-URL sitemap. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are instead of running Jekyll. |
| `README.md` | This file. |

## Editing the content

Everything is in `index.html`. Search for the text you want to change, edit it, commit. The sections are anchored `#work`, `#experience`, `#training`, `#code`, `#contact`.

**Project cards.** Each card is one `<article class="proj">` block inside `#work`: the number in `proj-num`, the `<h3>` title, a `proj-meta` line (type, link, one fact), `proj-desc`, the `proj-list` bullets, and `proj-stack` for the stack line. To add a card, copy an existing block and change the contents, then bump the count in the section note above the list.

**Screenshots.** Put the two webp files in the repo root and update the `<figure class="proj-shot">` block: `src`, `srcset`, `sizes`, `alt`, `width` and `height`. The grid shows them at 336px wide, so 1000px is already more than enough; keep the 16:10 ratio (1000x625) or change `width`/`height` to match the file. The CSS renders them grayscale and returns the color on hover (`filter:grayscale()` in `style.css`), so the files themselves stay in color.

**Testimonials.** In `#training`, every quote is a `<figure class="quote">` with a `<blockquote>` and a `<figcaption>` holding the name and the role. Quotes are verbatim and are not edited for length. The Arabic one keeps `lang="ar" dir="rtl"` and carries its English rendering in the paragraph below it.

**Graduation photo.** `<figure class="training-photo">` at the end of `#training`. It is shown grayscale by CSS, not in the file.

**Experience.** `<ol class="jobs">`, one `<li>` per role: years, title, company and location, description. The line about the side business is `<p class="side">` right after the list; the degree is `<p class="edu">`.

**Code and writing.** Three columns inside `.code-cols` in `#code`.

**Contact.** `#contact` holds the one-line pitch and the links (email, LinkedIn, GitHub, CV).

**Colors, type, spacing.** The `:root` block at the top of `style.css`. Change a value there and it applies everywhere.

## Running it locally

There is nothing to install and nothing to compile.

```sh
python3 -m http.server 8000
```

Then open http://localhost:8000. A local server is worth the one line over opening the file directly, because browsers apply their own rules to `file://` pages and the self-hosted fonts may not load.

## Performance and accessibility

Lighthouse on the live site, mobile with simulated throttling, measured 7 December 2026:

| Category | Score |
| --- | --- |
| Performance | 100 |
| Accessibility | 100 |
| Best practices | 100 |
| SEO | 100 |

First Contentful Paint 1.0s, Largest Contentful Paint 1.0s, Total Blocking Time 80ms, Cumulative Layout Shift 0, total page weight 333 KiB.

To check it again:

```sh
npx lighthouse https://solimansorks.github.io/ \
  --only-categories=performance,accessibility,best-practices,seo \
  --chrome-flags="--headless=new" --view
```

What keeps the numbers there: no JavaScript to parse or hydrate, fonts served from the same origin with `preload`, one CSS file, images as webp through `srcset`, and `loading="lazy"` on everything below the fold.

## Contact

- Email: solimanmohamed653@gmail.com
- LinkedIn: https://www.linkedin.com/in/mohamed-soliman-laravel
- GitHub: https://github.com/Solimansorks
- Writing: https://dev.to/mohamed_soliman_76f3a0713
