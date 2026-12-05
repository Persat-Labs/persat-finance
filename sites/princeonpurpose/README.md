# princeonpurpose.com

Prince Michael's personal site. It is one file: `index.html`, with all CSS and JavaScript inline.
Images, fonts, audio and analytics load from external URLs, so the file works on its own.

## Deploy

Drag `index.html` (or this whole folder) into [Netlify Drop](https://app.netlify.com/drop).

## Where things live in `index.html`

| What | Where |
|---|---|
| Boot screen lines | `#bios-lines`, and the `lines` array in `#retro98-boot-script` (it retypes them) |
| Bio, connect links, featured projects | `#home-window` |
| Services | `#services` |
| How I Work | `#tools` |
| FAQ | `#faq` |
| Music player tracks | `#music-tracks-override` |

## Editing notes

- Change a boot screen line in **both** places listed above, or the typed text will overwrite your edit.
- Project cards are plain `<div class="project-card">` blocks. A card with a description has a `<p class="body-text">` under the title row.
- The Unmute, Persat Finance and Ignite Tomorrow card images are embedded as WebP data URIs so the file stays self-contained. To swap one, replace the whole `src="data:image/webp;base64,…"` value with a normal image URL.
- Project order is Unmute, Persat Finance, Ignite Tomorrow, Nigeria Tax Calculator, Stafflite, Beaconsmith Research. The cards are separate blocks in that order; to reorder, move whole blocks.
- The left sidebar is 310px wide because the connect links are long. If you shorten it, the links will wrap onto two lines (they no longer overlap, but they stop lining up).
- The site must stay reachable at the domain root, because the "Portfolio" tab and some links use `/#`.
