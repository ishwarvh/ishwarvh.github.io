# ishwarvh.github.io

Personal website, built with [Quarto](https://quarto.org). The source is on `main`; the published pages are on `gh-pages`.

## Add a post to "What I'm working on"

1. Copy a folder in `posts/`, rename it, and edit `index.qmd` (title, date, description, text). Remove the `aliases:` line from the copy.
2. Optional picture: put it in the folder and add `image: my-picture.png` at the top. Add it to the text too if you want it on the post's own page.
3. Preview with `quarto preview`, then publish from this folder:

       git add -A && git commit -m "New post" && git push
       quarto publish gh-pages

Changes made on GitHub do not go live until `quarto publish gh-pages` is run.

This repository is public, so drafts can be read here too.

## Where things are

- `index.qmd`: bio, papers, talks and awards
- `custom.scss`, `light.scss`, `dark.scss`: colours and layout
- `images/`: headshot, paper figures and utricle microscopy panels

## Deprecated: HugoBlox version

This site is Quarto only. The earlier HugoBlox version is deprecated, no longer maintained, and not used by anything here. It is kept for reference at the tag `hugoblox-deprecated`.
