# Abhishek weds Pranjal — wedding website

A static site with no build step. Open `index.html` through any web server, or upload the whole folder to a static host.

## Edit dates, times and venue
Everything lives in the `WEDDING` object at the top of `js/main.js`:
- `events[]`: the title, `start`/`end` (local time, `YYYY-MM-DDTHH:MM`), the label shown on the card, and the description.
- The event marked `main: true` drives the countdown and every date printed on the page (hero, save-the-date, envelope card).
- `venue.directionsUrl` / `venue.mapUrl`: paste your exact Google Maps share link here if you prefer it to the name search.

## Change text or layout
Edit `src/index.template.html`, then run:

```
python3 src/build.py
```

That writes `index.html`, with the Ganesha line art inlined so it can animate.

## Font
The card uses **Delfina Script**, which is a commercial font. The site uses **Kaushan Script**, the closest free match. If you own a Delfina web licence, put `DelfinaScript.woff2` in `assets/fonts/` and uncomment the `@font-face` block at the top of `css/style.css`.

## Music
`assets/music.mp3` is **"Indian Hindi" by Sub_Clair**, from Pixabay
(https://pixabay.com/music/india-indian-hindi-632690/), used under the Pixabay Content License:
free for use on a website, no credit required. Don't offer the MP3 itself as a download.
The web copy is trimmed of its silent ending, encoded at 128 kbps, and turned down to about -24 LUFS
so it stays soft in the background. The quietness is baked into the file because iPhones ignore
volume set by a web page. If you swap the song, lower it the same way, for example:
`ffmpeg -i song.mp3 -af volume=-12dB -b:a 128k assets/music.mp3`.

It starts when a guest taps the seal (browsers only allow sound after a tap), fades in, and loops.
The round button (top right on a computer, bottom right on a phone) pauses or resumes it and
remembers the guest's choice.
To change the song, replace `assets/music.mp3` with any MP3 you have the rights to use.

## Save-the-date scratch card
The date sits under gold foil drawn in `js/main.js` (the `scratch` block). Guests scratch it with a
finger or the mouse; once about 45% is cleared, the rest dissolves. Keyboard users can press Enter.

## Publish for guests
Drag this folder onto Netlify Drop (app.netlify.com/drop), or push it to GitHub Pages or Vercel. Any static host works.
