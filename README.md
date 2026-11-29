# Wedding Invitation Template

A single-file, static wedding invitation page with a night-garden theme. No build step and no dependencies beyond Google Fonts.

The page lives at `samyak/index.html`, so on GitHub Pages it is served at `https://<username>.github.io/<repo-name>/samyak/`.

## Use it

1. Open `samyak/index.html` in a browser to preview it.
2. Replace every `[bracketed]` placeholder with your own text.
3. Set the wedding date and time in the script at the bottom of the file:

   ```js
   const WEDDING_DATE = new Date("2027-02-14T18:00:00+05:30");
   ```

4. Swap the photo placeholders (`<div class="photo">`) for real images, for example `<img src="photos/one.jpg" alt="...">`. Keep `max-width: 100%` on them.

## Host it free with GitHub Pages

The repo includes a GitHub Actions workflow (`.github/workflows/static.yml`) that deploys on every push to `main`. In Settings → Pages, set the source to **GitHub Actions**.

## Sections

Hero, welcome, families, feature story, story, countdown, gallery with lightbox, events timeline, venue with map link, RSVP form, closing, and footer.

## Not included

- **Background music:** remote audio is often blocked when framed.
- **Embedded Google Map:** many browsers block map embeds, so the venue links out to Google Maps.
- **RSVP delivery:** the form has no server. Guests use "Copy details" to send their reply.
