# Architecture: Karunadotsava (Rajyotsava) microsite

Plain HTML + CSS + vanilla JavaScript, no build step, no server of our own.

## Pages (each pasted whole into a CMS page)

| File | Goes to |
|---|---|
| `index.html` | prajavani.net/karunadotsava (Kannada) |
| `index-en.html` | deccanherald.com/karunadotsava (English) |
| `exhibition-road.html` | a Prajavani CMS page (exhibition walk-through with subscriber wall) |
| `karunadotsava-banner.pv.html` | the prajavani.net home page: the entry-point strip that links to `/karunadotsava` |

## Shared code

- `css/` and `js/` are served by Cloudflare Pages (rajyothsava.pages.dev); the pages link them by full address.
- Content lives in `js/data.js` (Kannada) and `js/data-en.js` (English); `js/main.js` renders it.
- Stories, photo stories and archives are read live from the newspapers' collections API; videos from a CMS JSON page.
- Images are uploaded to the CMS media gallery and linked by address.

## Entry-point banner (`karunadotsava-banner.pv.html`)

A self-contained, standalone file (its own CSS and no scripts), modelled on the Deepawali banner: a 103px strip on desktop, 58px on phones. It does not share `css/` or `js/` with the site.

- Left: the Karunadotsava mark in two parts. The Gandaberunda is stacked copies in depth (CSS 3D) that sway and turn; the wordmark stays. Both are embedded in the file.
- Middle: headline and a line naming the content (stories, videos, photo stories, quotes, ಕುತೂಹಲ).
- Right: the Karnataka map (the shape the site's opening uses) filled with the flag; the red half waves. Then a gold button.
- All motion is CSS and stops for visitors who prefer reduced motion.
