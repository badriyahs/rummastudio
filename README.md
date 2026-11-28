# rummastudio.com

The RUMMA Studio website, served by GitHub Pages at https://rummastudio.com.

The whole site is one file, `index.html` (layout, text, projects and client logos). Images are in `img/` and the star-map video is in `video/`.

## Changing the site

1. Edit `index.html`. Projects, client logos and the rising-star data are near the top of the `<script>`, under "CONTENT: edit here".
2. Preview it: double-click `index.html` to open it in your browser.
3. Publish it from this folder in Terminal:

   ```bash
   git add -A
   git commit -m "Describe the change"
   git push
   ```

The live site updates about a minute after the push.

## Things to leave alone

- `CNAME` holds the domain name `rummastudio.com`. Deleting it disconnects the domain.
- `favicon.ico` is the browser-tab icon, and `og-image.jpg` is the preview shown when the link is shared.
- The domain's DNS (website and Google Workspace email records for info@rummastudio.com) is managed at Namecheap.
