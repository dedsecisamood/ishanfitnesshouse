# Ishan Fitness House

Landing page for Ishan Fitness House, a premium gym in Barishal owned by Ishan Shikdar, a BABBF and international bodybuilding athlete.

Live: https://dedsecisamood.github.io/ishanfitnesshouse/

Built by Abdullah Al Siam.

## What's in here

```
index.html              The whole page: HTML, CSS and JavaScript in one file
404.html                Page shown for broken links
assets/img/             Photos (JPG + WebP), logo, social preview image
assets/js/              GSAP 3.12.5, ScrollTrigger and Lenis 1.1.13 (self-hosted)
assets/audio/           La A'oud by AL HAYBA, used with the artist's permission
favicon.ico, favicon-32.png, apple-touch-icon.png
robots.txt, sitemap.xml, .nojekyll
```

No build step and no framework. Open `index.html` in a browser to preview it.

## Common edits

All of these are in `index.html`.

- **Competition results:** the `REC` list near the bottom of the file. Each result is one line: event, class, placing, and `m: "b"` for bronze or `m: "s"` for silver. Newest year goes first. If you add a result, also update the numbers in the "Career in numbers" section (search for `data-count`).
- **Hours, phone, address:** search for `7:00 am`, `01703-658185` or `Chowmatha`. Update the matching values in the `application/ld+json` block in the `<head>` too, because that is what Google reads.
- **Photos:** replace the files in `assets/img/` and keep the same names. Save each one as both `.jpg` and `.webp`.
- **Song:** replace `assets/audio/la-aoud.mp3` and change the title and artist in the music player markup (search for `La A'oud`).

## Deploying on GitHub Pages

1. Go to the repo's **Settings > Pages**.
2. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click Save.
3. The site goes live at https://dedsecisamood.github.io/ishanfitnesshouse/ within a minute or two.

## Moving to a custom domain later

1. Buy the domain (for example `ishanfitnesshouse.com`).
2. In **Settings > Pages > Custom domain**, enter it and save. GitHub adds a `CNAME` file.
3. At the domain registrar, add the DNS records GitHub shows you, then tick **Enforce HTTPS** once it is available.
4. In `index.html`, `robots.txt` and `sitemap.xml`, replace `https://dedsecisamood.github.io/ishanfitnesshouse/` with the new address. In `404.html`, change `/ishanfitnesshouse/` to `/`.

## Notes

- The music starts the first time a visitor clicks, taps or presses a key. Browsers block sound before that on every website.
- Animations switch off for visitors who turn on "reduce motion" on their device.
- GSAP is used under its free standard license. Lenis is MIT licensed.
