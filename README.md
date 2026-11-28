# Arun & Sunita – Engagement and Wedding Invitation Websites

Two animated, single-page invitations:

- **Engagement invitation** (`index.html`): an interactive envelope, a short story, background music, a scroll cue and a Google Maps link.
- **Wedding invitation** (`wedding.html`): an envelope with a wax seal, a Ganesha blessing, an animated *saat phere* illustration, a photo gallery, a live countdown, the wedding schedule, the venue with a map and an "Add to calendar" button.

Neither page has a build step or server code, so both can be hosted on any static host (Vercel, Netlify, GitHub Pages).


## Files

| File | What it is |
|------|------------|
| `index.html` | The engagement invitation. The envelope, the story, the illustration and the music are all inside this one file (about 1.1 MB). |
| `wedding.html` | The wedding invitation (about 70 KB). All details are in one settings block near the bottom. |
| `photos/` | Photos shown in the wedding page gallery (`1.jpg` to `4.jpg`). |
| `wedding.backup.html` | An older copy of the wedding page, kept for reference. It is not linked from anywhere. |
| `vercel.json` | Tells Vercel to open the wedding page at the main address. |
| `og-image.png` | The preview picture WhatsApp shows when the engagement link is shared (1200 × 630). This file is not in the repository yet, so add it before deploying. |

All files must sit at the top level of the site, next to each other, with `photos/` as a folder beside `wedding.html`.

# Engagement invitation (`index.html`)

## How the experience works

1. **Envelope:** guests see a closed burgundy envelope with a gold "A&S" seal and tap it. The flap opens, the card slides up, and the music starts.
2. **Story:** the invitation then plays on the same page, one screen at a time:
   - "Some stories are written… but the most beautiful ones are chosen."
   - The proposal illustration with "One question… One moment… One beautiful forever."
   - A drawn diamond ring with "And she said Yes."
   - "Save the Date" with the date below it
   - The final invitation
3. **Final invitation:** the illustration, the families' line, names, date, time, venue, full address and a **View location on Google Maps** button. A bouncing "Scroll" arrow and a soft fade at the bottom show when there is more to read below, and disappear once the guest reaches the end.
4. **Controls:** a small speaker icon (top-right) mutes and unmutes the music. The music pauses when the guest switches to another app or tab and resumes when they come back.

## Layout on phones and laptops

- **Phones:** the page fills the screen.
- **Laptops and tablets (wider than about 700 px):** the invitation sits in a centred, phone-width column (about 440 px) on a dark background, so it looks the same as on a phone.
- All sizes inside the page are based on the width of that column, not the whole screen. Please keep this in mind when editing the styles: use `cqw` and `cqh` units (like the existing code), not `vw` and `vh`.

## Changing the details

Open `index.html` in any text editor and search for the text below.

| To change | Search for |
|-----------|------------|
| Names, date, time, venue, city (final screen) | `function apply()` near the bottom |
| Names, date and seal on the envelope card | `class="e-card"` and `class="e-seal"` |
| Date under "Save the Date" | `Save the Date` |
| Full address | `52MW+4FX` |
| Google Maps button | `class="map"` (change the link in `href`) |
| Page title and WhatsApp text | `og:title` and `og:description` near the top |
| Preview picture address | `og:image` near the top |
| Time each story screen stays (milliseconds) | `data-t=` on each `class="scene"` (current values: 5200, 6800, 5200, 4000) |
| Music volume | `VOL=0.9` and `muted?0:0.9` (1 is full volume) |
| Colours | the `:root{--bg: …}` block at the top of the style section |
| The ring drawing | `class="ring2"` (an inline picture you can edit or replace) |

After editing, upload the file again to your host.

### Replacing the illustration

The picture is stored inside the file as a very long text value in `--art:url(data:image/png;base64,…)`. To replace it, convert your image to base64 and paste it in place of that value.

- Mac: `base64 -i yourimage.png | tr -d '\n'`
- Linux: `base64 -w0 yourimage.png`

Use a high-resolution image, because small pictures look soft when enlarged.

**Warning:** do not run a find-and-replace across the whole file. The picture and music are long blocks of encoded text, and replacing letters or numbers inside them corrupts the image or the sound.

### Replacing the music

The music is stored in the page as `var B64='…'`, an MP3 encoded as text.

1. Use an MP3 you have permission to use. Keep it short (30–60 seconds) to keep the page light.
2. Convert it to base64 with the commands above (use `yourmusic.mp3`).
3. Paste the result between the quotes in `var B64='…'`.

The track loops while the guest stays on the page.

# Wedding invitation (`wedding.html`)

## How the experience works

1. **Envelope:** guests see "You are invited to a wedding" above a floating envelope with a red wax seal showing the couple's initials. Tapping it lifts the seal, opens the flap, raises the card and starts the music. Rose and marigold petals keep falling in the background.
2. **Invitation card:** a marigold toran swings at the top. Below it is an arch-shaped card with a line-drawn Lord Ganesha, "॥ श्री गणेशाय नमः ॥", the families' line, both names, the date, the baraat time and the venue.
3. **Saat phere:** an animated illustration shows the bride and groom, tied by the gathbandhan, walking seven rounds around the sacred fire. Seven diyas light up one by one, and the caption shows each of the seven promises. The animation pauses while it is off screen.
4. **Story:** three short lines from the `story` setting.
5. **Our moments:** a photo gallery. The first photo is shown large and the rest in pairs. Tapping a photo opens a full-screen viewer with next and previous buttons, swipe on phones, and the arrow and Escape keys on laptops.
6. **Countdown:** days, hours, minutes and seconds until the baraat. After that time it changes to "The celebrations have begun."
7. **Wedding schedule:** a timeline of every event over the two days, each with its own small animated icon. Key moments are highlighted.
8. **Where to find us:** the venue name, full address, a **View on map** button and an **Add to calendar** button. The calendar button downloads a file with all three events, which opens in Google Calendar, Apple Calendar or Outlook.
9. **Controls:** the speaker icon (top-right) mutes and unmutes the music. The music pauses when the guest switches app or tab.

Guests who have turned on "reduce motion" on their device see the page without the moving effects.

## Changing the details

Open `wedding.html` and search for `EDIT HERE`. Everything a guest reads comes from the `CONFIG` block there, so you rarely need to touch anything else.

| Setting | What it controls |
|---------|------------------|
| `groom`, `bride` | Full names. The initials on the seal, the page title and the footer are made from these. |
| `families`, `closing` | The opening line on the card and the closing line in the footer. |
| `baraat` | The baraat date and time (keep the `+05:30` India time zone). It drives the countdown and the date printed on the card and envelope. |
| `dateLabel`, `timeLabel` | The date read out to screen readers and the time line under the date. |
| `muhuratLabel` | The muhurat text. It is not shown on the page at the moment. |
| `venue`, `city`, `address`, `mapUrl` | The venue panel and the map button link. |
| `music` | Leave empty for the built-in soft instrumental, or set the path to your own MP3, for example `music/wedding.mp3`. |
| `photos` | The list of gallery photos. The first one is shown large. |
| `story` | The three story lines. The second line is shown in script. |
| `schedule` | The timeline. Each event has a time `t`, a `name`, a `note`, an icon `i` and an optional `key:1` to highlight it. |
| `cal` | The events written into the calendar file, each with a name, start and end. |

Icons available for the schedule: `dhol`, `door`, `thali`, `doli`, `garland`, `star`, `sun`, `kalash`, `heart`.

Colours are in the `:root{--mar: …}` block at the top of the style section.

### Photos

- Put photos in the `photos/` folder and list them in `photos`, for example `'photos/5.jpg'`.
- Portrait photos work best, because each one is cropped to a tall arch shape.
- A photo that is listed but missing is hidden automatically. The settings currently list `photos/5.jpg`, which is not in the folder, so only four photos show.
- If no photo loads, the whole gallery section is hidden.

### Music

The built-in music is generated live in the browser: a soft tanpura-style drone with gentle flute-like notes in a Yaman-style scale. It is original, so there are no copyright issues. If you set your own `music` file, use one you have permission to use, and upload it with the site.

## Link preview

The wedding page has a title and description for link previews but no preview picture yet. To add one, create a 1200 × 630 image, upload it, and add this line next to the other `og:` lines near the top:

```html
<meta property="og:image" content="https://your-site-address/wedding-og.png">
```

# Deploying and browser notes (both pages)

## Deploying

**Vercel**
1. Put `index.html`, `wedding.html`, `vercel.json`, `og-image.png` and the `photos/` folder in one folder.
2. Upload the folder to your Vercel project (or drag it into a new project on vercel.com).
3. Open the live link on your phone and on a laptop and test it.

**Which page opens first:** `vercel.json` tells Vercel to show the wedding page at the main address (`/`). The engagement page is still available at `/index.html`. To make the engagement page the main page again, delete `vercel.json`.

**Netlify and GitHub Pages** ignore `vercel.json` and always open `index.html` first. On those hosts, rename `index.html` to `engagement.html` and `wedding.html` to `index.html` to make the wedding page the main page.

If your web address changes, update the `og:image` line near the top of `index.html` so it points to the new address of `og-image.png` (it must be a full `https://` address).

## Sharing on WhatsApp

- Send your live link. WhatsApp shows the preview picture and title from `og-image.png` and the `og:` lines.
- WhatsApp remembers previews. If you change the picture or text after sharing the link once, try a new chat, or a slightly different link (for example `…/?v=2`).
- The preview picture only appears if `og-image.png` is uploaded and its address in `og:image` is correct.

## Browser notes

- **Sound needs a tap:** browsers block sound until the guest taps something. That is why the music starts when the envelope is tapped.
- **iPhone:** the silent switch can mute sound from web pages.
- **Fonts:** the engagement page uses Cormorant Garamond and Pinyon Script. The wedding page uses Cinzel, EB Garamond, Pinyon Script and Tiro Devanagari Hindi. All load from Google Fonts, and similar fallback fonts are used without an internet connection.
- **Audio:** both soundtracks were generated by code, not studio recordings, so there are no copyright issues. The engagement page plays a soft piano-style piece. The wedding page creates its music live in the browser.
- **Older browsers:** the engagement page uses container units (`cqw`), which need Chrome 105+, Safari 16+ or a similar recent browser.
- **Testing:** the page has been checked for script errors, but please test on a real phone (Chrome and Safari) and a laptop before sharing it widely.

## Privacy

Neither page has forms or tracking. They use no external services other than Google Fonts and the Google Maps links. The calendar file is created on the guest's own device.
