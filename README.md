# The wheel of the state

An interactive panorama of Ibn Khaldun's five stages of the state. Turn the gear and watch.

It is one `index.html` plus `assets/`. There is no build step.

Live at https://zgxed.github.io/five-stages/

## Deploy to GitHub Pages

The site is served from the root of the `main` branch. Push to `main` and it updates in a minute or so.

To host a copy elsewhere:

1. Push these files to a GitHub repository.
2. Open **Settings > Pages**, choose **Deploy from a branch**, then `main` and `/ (root)`, and save.
3. In the `<head>` of `index.html`, replace `https://zgxed.github.io/five-stages/` (3 places) with the new address. Link previews need the full URL.

To preview locally, run `python3 -m http.server` here and open http://localhost:8000.

## Edit the content

Everything is in the `STAGES` array at the top of the script in `index.html`.

- **Quotes:** replace `quote: "TODO"` with verified text, and optionally fill in `source`. Until then the page shows "Quote to be added".
- **Text, colours, meter levels:** edit them in the same place.

## Add your own images

1. Make each scene about 3000 x 1250 px (12:5) with a **transparent sky**. The page draws the sky, sun, moon and stars behind the image, so an opaque sky would hide them.
2. Keep the important parts in the middle half of the width. Phones crop the sides.
3. Keep the top third of the image empty, and stand the buildings about a quarter of the way up from the bottom. Let the lowest strip match the stage's `ground` colour.
4. Save three sizes per stage. With `cwebp`:
   ```sh
   for n in 1 2 3 4 5; do
     cwebp -q 80 -resize 3000 0 stage-$n.png -o assets/stage-$n.webp
     cwebp -q 80 -resize 1600 0 stage-$n.png -o assets/stage-$n-1600.webp
     cwebp -q 78 -resize 800 0  stage-$n.png -o assets/stage-$n-800.webp
   done
   ```
5. In `STAGES`, change `assets/stage-N.svg` to `assets/stage-N.webp`. You can swap one stage at a time.

`assets/og.jpg` (1200 x 630) is the link preview. Replace it with a new screenshot once your art is in.

## Fonts

Forum and Ysabeau Office, both under the SIL Open Font License, are served from `assets/fonts/`.
