# लग्नपत्रिका: how to edit

Live at https://amoldesai03.github.io/amol-shital/

## Folder layout

```
amol-shital/
  index.html      everything (CSS + JS inline)
  photos/         og.jpg (share preview) + your photos
    og.jpg        1200×630 share image
    hero.webp     portrait photo for the arch frame (optional)
    p01.webp      full-size gallery photo (~1600px long side)
    p01-800.webp  optional 800px thumbnail of p01.webp
```

## CONFIG (top of index.html)

Everything on the page comes from `const CONFIG`. Edit only that.

- `groom`, `bride`: `title`, `name`, `familyLines` (shown verbatim, one paragraph per line). `coupleOrder` decides who comes first.
- `invocation`: `top`, `opening`, `joiner`, `heading`, `muhuratLine` (shown in the gold box).
- `poem`: one string per line. `poemClosing` is shown in bold below it.
- `events`: one object per function. `start`/`end` are IST, `"YYYY-MM-DD"T"HH:MM"`. Add or remove entries freely; cards, calendar files and RSVP checkboxes all follow. `dressCode` + `dressColor` (e.g. `"#F4C430"`) show a chip; leave `""` to hide. `muhurat` is optional. `mainEventId` is the countdown target.
- `family`: groups in display order. `style`: `"memorial"` (diya, always open), `"blessing"` (Om, always open), `"kids"` (chips), or omit for a list that shows 4 names plus a "सर्व नावे पहा" toggle. `closing` is optional. Add a name by adding a string to `items`.
- `gallery`: see below.
- `rsvp.contacts`: `whatsapp` = `91` + 10 digits, no `+` or spaces. `googleFormUrl` adds a second RSVP button. `deadline`: `"YYYY-MM-DD"` or `""`.
- `notes`: extra footer lines.
- `share.pageUrl` / `share.ogImage`: the live URL and share image.
- `music.url`: an MP3 (local path or URL). Adds a 🔇/🎵 toggle; never autoplays.

A red **⚠ पत्रिका अपूर्ण** banner lists anything invalid (`[` placeholders, bad dates, end before start, unknown `mainEventId`, wrong WhatsApp numbers).

Also edit by hand in `<head>` (crawlers don't run JS): `og:url`, `og:image`, `twitter:image`, and the title/description lines if the date or venue changes.

## Photos and videos

Every `src` accepts any of:

| Source | Example |
| --- | --- |
| File in `photos/` | `"photos/p01.webp"` |
| Direct image URL | `"https://example.com/p01.jpg"` |
| Google Drive link | `"https://drive.google.com/file/d/<ID>/view?usp=sharing"` |
| Dropbox link | `"https://www.dropbox.com/s/…/p01.jpg?dl=0"` |

Google Drive: right-click the file → Share → General access **Anyone with the link → Viewer**, then Copy link. Drive images load through `lh3.googleusercontent.com` (fallback: Drive thumbnail endpoint).

- Hero: `gallery.hero.src` (portrait). Empty shows the अ ❤ शि monogram.
- `gallery.heroSlides`: more portraits that crossfade every 5 s behind the names.
- `gallery.story`: timeline items `{ src, caption, date }`. Empty hides it.
- `gallery.photos`: `{ src, alt, caption, orientation }`, orientation `"portrait"`, `"landscape"` or `"square"` (reserves space, prevents jumping). Remove an entry to remove a photo. A photo that fails to load is hidden quietly.
- Thumbnails: for `photos/p01.webp` the page first tries `photos/p01-800.webp`, then falls back to the full file. If you don't make `-800` files, set `gallery.thumbs: false` to skip that attempt. Drive links get an 800px thumbnail automatically.
- Videos: `gallery.video` and `gallery.videos[]` take `{ src, poster, caption }`. `src` may be an `.mp4` (≤ 8 MB, ≤ 30 s; plays muted while on screen, 🔊 button unmutes), a YouTube/Shorts link, or a Google Drive video link (embedded player).

Suggested export: WebP, quality ~80, 1600px long side for full images and 800px for `-800` thumbnails.

## Personalised links

Add `?g=<name>` to the URL. Marathi is fine, the browser encodes it:

```
https://amoldesai03.github.io/amol-shital/?g=राहुल दादा
```

The envelope shows "राहुल दादा, आपणांस सस्नेह निमंत्रण" and the RSVP name is pre-filled.

## Testing the calendar buttons

- **Android (Chrome)**: open an event → 📅 → Google Calendar opens a pre-filled event at the right IST time. "Apple / Outlook (.ics)" downloads a file; tap it to import.
- **iPhone (Safari)**: the .ics option shows the "Add All" calendar sheet. Google Calendar opens in the browser or the app.
- Inside WhatsApp/Instagram's built-in browser, downloads are often blocked: the page shows a hint to use ⋮ → Open in Chrome/Safari. The Google Calendar option still works there.
- "सर्व कार्यक्रम कॅलेंडरमध्ये जोडा" downloads one .ics with every event, each with reminders 1 day and 2 hours before.

## Publishing changes

The page lives in the portfolio repo at `public/amol-shital/`. After editing:

```bash
npm run deploy
```

That rebuilds the portfolio and pushes `out/` (including `amol-shital/`) to the `gh-pages` branch.
