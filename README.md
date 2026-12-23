# Spears to Mechs website

Static site for the iPhone game Spears to Mechs, served at <https://spearstomechs.com/>.

- `index.html`: the whole page, no build step. The era slider at the top crossfades
  `assets/era-1..5.webp` (one place rendered by the game in all five eras).
  For pictures: `?still` = no opening animation, `?era=1..5` = start there.
- `assets/`: pictures rendered with the game's own drawing, screenshots, tribe emblems, icon,
  `share.jpg` (link preview).
- `CNAME`: the custom domain for GitHub Pages.

GitHub Pages publishes the root of `main`; pushing deploys. DNS is at Squarespace: four A records
for `@` to GitHub Pages and `www` as a CNAME to `touchberry.github.io`.
