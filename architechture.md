# Architecture: Karunadotsava (Rajyotsava) microsite

Plain HTML + CSS + vanilla JavaScript, no build step, no server of our own.

## Pages (each pasted whole into a CMS page)

| File | Goes to |
|---|---|
| `index.html` | prajavani.net/karunadotsava (Kannada) |
| `index-en.html` | deccanherald.com/karunadotsava (English) |
| `exhibition-road.html` | a Prajavani CMS page (exhibition walk-through with subscriber wall) |
| `karunadotsava-banner.pv.html` | the prajavani.net home page: the entry-point strip for the Kannada-Kannadi exhibition; it links to `/karunadotsava#event` |

## Shared code

- `css/` and `js/` are served by Cloudflare Pages (rajyothsava.pages.dev); the pages link them by full address.
- Content lives in `js/data.js` (Kannada) and `js/data-en.js` (English); `js/main.js` renders it.
- Stories, photo stories and archives are read live from the newspapers' collections API; videos from a CMS JSON page.
- Page order on both editions: carousel, exhibition card (`#event`), subscription banner, poster, then the remaining sections.
- Images are uploaded to the CMS media gallery and linked by address.
- An address with a `#part` (e.g. `#event`) is kept in view while the page settles: `keepAddressedPartInView` in `js/main.js` re-scrolls to it as late-loading sections above it grow, and stops at the reader's first scroll, tap or key press (or after 8 seconds).

## Entry-point banner (`karunadotsava-banner.pv.html`)

A self-contained, standalone file (its own CSS, no script), modelled on the Deepawali banner: a 103px strip on desktop, 58px on phones. It does not share `css/` or `js/` with the site.

- Left: the Karunadotsava mark in two parts. The Gandaberunda is stacked copies in depth (CSS 3D) that sway and turn; the wordmark stays. Both are embedded in the file.
- Middle: the exhibition name, and a line with its dates and venue. A click scrolls the Karunadotsava page to its exhibition card (`#event`); the page skips its daily opening animation for any address with a `#part`.
- Right: the Karnataka map (the shape the site's opening uses) filled with the flag; the red half waves. Then a gold button.
- Behind the words: a faint gold lattice and a warm glow behind the bird.
- The button has a passing shine and a soft pulse.
- On phones it is kept calm: no lattice, a one-line call to action with the dates and a smaller map.
- All motion stops for visitors who prefer reduced motion.

## Exhibition invitation emails (`Exhibition Event/`)

- Standalone email campaign, separate from the site: `email/invite-en.html` (Deccan Herald readers) and `email/invite-kn.html` (Prajavani readers). Table layout with inline styles, so mail apps render them.
- Each has the top of the invitation poster as its header image (`email/images/header-*.jpg`, cropped from `DH.jpg` / `PV.jpg`), then live text, a red details box, and two buttons (Google Maps, Google Calendar).
- The header images are linked by file name for now; upload them to the CMS media gallery and swap in the gallery addresses before sending.
