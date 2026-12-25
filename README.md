# ishwarvh.github.io

Personal website, built with [Quarto](https://quarto.org). Every push to `main` rebuilds and publishes the site through GitHub Actions (`.github/workflows/deploy.yml`).

## Add a post to "What I'm working on"

1. Copy a folder in `posts/`, rename it, and edit `index.qmd` (title, date, description, text). Remove the `aliases:` line from the copy.
2. Optional picture: put it in the folder and add `image: my-picture.png` at the top. Add it to the text too if you want it on the post's own page.
3. Preview with `quarto preview`, then push:

       git add -A && git commit -m "New post" && git push

The site updates a minute or two later. Edits made directly on GitHub go live the same way. If one does not show up, check the Actions tab.

This repository is public, so drafts can be read here too.

## Where things are

- `index.qmd`: bio, papers, talks and awards
- `custom.scss`, `light.scss`, `dark.scss`: colours and layout
- `images/`: headshot, paper figures and utricle microscopy panels

## Deprecated: HugoBlox version

This site is Quarto only. The earlier HugoBlox version is deprecated, no longer maintained, and not used by anything here. It is kept for reference at the tag `hugoblox-deprecated`.
