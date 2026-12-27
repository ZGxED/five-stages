# The wheel of the state

Oil-painted scenes of Ibn Khaldun's five stages of the state. Turn the gear and watch.

It is one `index.html` plus `assets/`. There is no build step.

The page defaults to Arabic (RTL). The button in the top corner switches between Arabic and English, and the choice is remembered in the browser (`localStorage`). Translations live in the `STR` dictionary and the `ar:` field of each entry in `STAGES` in `index.html`.

Live at https://supbro-f1.github.io/five-stages/

## Deploy to GitHub Pages

The site is served from the root of the `main` branch. Push to `main` and it updates in a minute or so.

To host a copy elsewhere:

1. Push these files to a GitHub repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
3. In the `<head>` of `index.html`, replace `https://supbro-f1.github.io/five-stages/` (3 places) with the new address. Link previews need the full URL.

To preview locally, run `python3 -m http.server` here and open http://localhost:8000.

## Edit the content

Everything is in the `STAGES` array at the top of the script in `index.html`.

- **Quotes:** replace `quote: "TODO"` with verified text, and optionally fill in `source`. Until then the page shows "Quote to be added".
- **Text, colours, meter levels:** edit them in the same place.

## Change the paintings

The paintings dissolve in place, so all five need the same camera position and a 16:9 shape.

1. Put the source files in `assets/originals/`.
2. Export three WebP sizes per stage. With `cwebp`:
   ```sh
   for n in 1 2 3 4 5; do
     for w in 800 1600 2400; do
       cwebp -q 80 -resize $w 0 your-stage-$n.png -o assets/stage-$n-$w.webp
     done
   done
   ```
3. In `STAGES`, adjust `ground`, `tone` and `swatch` if the colours changed.

`assets/stage-N.svg` are the sketches shown while a painting loads, or if it is missing.

The current originals are 1344 x 756, so the 1600 and 2400 versions are enlarged. Replace them when you have higher-resolution files.

`assets/og.jpg` (1200 x 630) is the link preview.

## Fonts

EB Garamond and Ysabeau Office, both under the SIL Open Font License, are served from `assets/fonts/`.
