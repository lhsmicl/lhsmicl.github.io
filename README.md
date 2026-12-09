# Personal website

Source of Hesamedin Iravani's academic website: one hand-written page, no build step.

- `index.html`: the whole page, with its styles and scripts inline
- `photo.jpg`: portrait
- `banner.jpg`: the claymation banner
- `og.jpg`: the preview image shown when the link is shared (LinkedIn, Slack, ...)
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Publishing

The site lives at https://lhsmicl.github.io. GitHub Pages serves the `main` branch
(root folder) of the repository `lhsmicl/lhsmicl.github.io`; on a free GitHub plan the
repository must be public. If the GitHub username changes, the repository name and
the address in `index.html` (canonical and `og:` tags) must change with it.

## Editing

Edit `index.html` and push to `main`; the site updates within a minute or two.
