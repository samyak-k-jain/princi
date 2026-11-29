# Wedding Invitation Template

A single-file, static wedding invitation page. No build step and no dependencies beyond Google Fonts.

## Use it

1. Open `index.html` in a browser to preview it.
2. Replace every `[bracketed]` placeholder with your own text.
3. Set the wedding date and time in the script at the bottom of `index.html`:

   ```js
   const WEDDING_DATE = new Date("2027-02-14T18:00:00+05:30");
   ```

4. Swap the photo placeholders for real images, for example `<img src="photos/one.jpg" alt="...">`, and keep `max-width: 100%` on them.

## Host it free with GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root. The page then appears at `https://<username>.github.io/<repo-name>/`.

## Sections

Hero, welcome, families, feature photo, story, countdown, gallery, events timeline, venue with a map link, closing, and footer.

Not included: background music, an embedded Google Map (blocked by many browsers when framed), and an RSVP form.
