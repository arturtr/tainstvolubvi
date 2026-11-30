# tainstvolubvi.ru

Site of the parish church of the holy martyr Catherine Arskaya, served by GitHub Pages from this repository. It is the single source of truth for the parish page: on 30.11.2026 it replaced the Taplink page `taplink.cc/tainstvolubvi`, copied as is. Yulia redesigns it from here, with ChatGPT.

## Files

- `index.html` — the home page. Plain HTML with the styles and icons inside, no build step: what is in the file is what the site shows a minute after a push. It repeats the Taplink page block by block, with Taplink's sizes measured at 375 px width, so visitors from the QR codes see the same page as before. The Taplink footer ("Сделано на Taplink") is left out.
- `logo.png` — the parish logo, also the favicon and the preview image for shared links.
- `bg.jpg` — the forest background of the Taplink theme, 2048×450, shown at the top over the theme green `#374225`.
- `fonts/` — Raleway Bold (headings and buttons) and Lato Regular (Latin letters and digits in body text), both under the SIL Open Font License. Lato here has no Cyrillic, as on Taplink, so Russian body text uses the device's system font.
- `404.html` — any unknown path shows "page not found" and moves to the home page after 3 s. Until 30.11.2026 every path redirected to Taplink, so old links still lead somewhere.
- `yandex_ade0ff6af93bb9dc.html` — Yandex Webmaster ownership file (added 30.11.2026). Removing it drops the verification.
- `img/` — images added by editors.
- `AGENTS.md` — rules for AI editors (Codex reads it on its own). `docs/editing.md` — how Yulia edits the site through ChatGPT, in Russian. `_config.yml` keeps these notes and this README off the published site.
- `CNAME` — binds the domain to GitHub Pages. Do not delete or rename it: the site falls off `tainstvolubvi.ru`.
- `ikonostas/` — iconostasis fundraising board: 36 icons by tier, price, bought or waiting. Data lives in the `ICONS` object in `ikonostas/index.html`, one line per icon; totals and the progress bar are computed from it. To close an icon, set its third value to `true` and update the "as of" date in the footer. The page carries `noindex` until the parish approves it for search.

## Visit counting

Every page that people reach from a QR code carries the Yandex Metrika counter `114580701` in its `<head>`. Printed QR codes carry UTM tags in the link, e.g. `https://tainstvolubvi.ru/?utm_source=organic&utm_medium=banner&utm_campaign=hram`. The counter reads them from the address, so a redesign keeps the counter snippet and the QR codes keep working without reprinting. Outbound clicks (VK, MAX, 2GIS) are counted too (`trackLinks`).
