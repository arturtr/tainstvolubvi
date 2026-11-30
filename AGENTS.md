# Rules for AI editors (ChatGPT, Codex, Claude)

This repository is the website of the parish church of the holy martyr Catherine Arskaya, `https://tainstvolubvi.ru`. It is plain static HTML served by GitHub Pages from the `main` branch. There is no build step: a change merged into `main` is live about a minute later, for everyone. Yulia Trofimova edits the site through ChatGPT; she is not a developer. Reply to her in Russian and explain each change in plain words.

## Files

- `index.html` — the home page. Styles, icons (`<symbol>` elements) and the Metrika counter live inside the file.
- `404.html` — shown for unknown paths; moves the visitor to the home page.
- `ikonostas/index.html` — the iconostasis fundraising board. Its data is the `ICONS` object, one line per icon.
- `logo.png`, `bg.jpg`, `fonts/` — images and fonts used by the pages. Put new images in `img/`.
- `CNAME` — binds the domain. Never delete, rename or edit it: the site falls off `tainstvolubvi.ru`.
- `yandex_ade0ff6af93bb9dc.html` — proves to Yandex Webmaster that the parish owns the domain. Never delete, rename or edit it.
- `README.md`, `AGENTS.md`, `docs/` — notes for people and AI, excluded from the site by `_config.yml`.

## Must keep

1. **The Yandex Metrika counter `114580701`** — the `<script>` block with `ym(114580701, "init", …)` and its `<noscript>` image, in the `<head>` of `index.html` and of any new page people reach from a QR code. Printed QR codes on the church stand carry UTM tags, and this counter is the only way to see those visits. Do not change the counter number.
2. **The home page address.** `index.html` stays at the root. QR codes point to `https://tainstvolubvi.ru/?utm_…`; the page must work with any query string.
3. **Every link that exists now** (2GIS, VK, the MAX group, the MAX contacts for baptism) unless Yulia asks to remove one.
4. **`noindex` on `ikonostas/index.html`** until the parish approves the board for search. The home page must not carry `noindex`.

## How to change pages

- Return or commit whole files. Never shorten a file with "the rest is unchanged" or `...`: a pasted fragment replaces the whole page and breaks the site.
- Keep pages self-contained: no frameworks, no build tools, no external scripts or stylesheets other than Metrika. Fonts stay local in `fonts/`.
- Design for a phone first: the main audience scans a QR code at the church. Check the layout at 375 px width; no horizontal scrolling.
- Images: put them in `img/`, keep each under 300 KB (JPEG or WebP for photos), give every `<img>` a Russian `alt` text and `width`/`height`.
- Keep the text Russian. The church name stays as in the page title unless Yulia changes it.
- Never publish names of donors or amounts given by a person. The iconostasis board shows only which icons are bought.
- After a change, update the file list in `README.md` if files were added or removed.

## Typical requests

- "Сделай главную в стиле макета стенда" — Yulia attaches her stand mockups. Reuse their colors, typography and composition; keep every block of content from the current page unless she says otherwise.
- "Поменяй расписание / текст" — edit the text only; do not restyle.
- "Добавь страницу" — create `<name>/index.html` with the same `<head>` (charset, viewport, title, description, Metrika) and link to it from the home page.
