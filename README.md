# How to edit this website

This is the source for <https://ishwarvh.github.io>, built with [Quarto](https://quarto.org). Every push to `main` rebuilds the site automatically. It takes a minute or two.

**In short: edit a file, save, commit, push, wait two minutes, refresh the page.**

This repository is public. Anyone can read everything in it, including drafts and old versions.

## Which file to edit

| To change | Edit |
|---|---|
| Bio, education, papers, talks, awards | `index.qmd` |
| Job title, headshot, email and profile links | `index.qmd`, the block between the `---` lines at the top |
| "What I'm working on" posts | a folder in `posts/` |
| Menu, footer, description shown by search engines | `_quarto.yml` |
| Colours and layout | `light.scss`, `dark.scss`, `custom.scss` |
| Pictures | `images/` |

## Option A: small text edits, in the browser

1. Open [`index.qmd` on GitHub](https://github.com/ishwarvh/ishwarvh.github.io/blob/main/index.qmd) and click the pencil icon.
2. Make the change.
3. Click **Commit changes**, describe the change in a few words, and commit directly to `main`.
4. Check that it worked (see below).

## Option B: bigger edits, on your computer

1. In Positron, choose **File > Open Folder** and open `Documents/Personal/my_website/quarto-version`.
2. Open a terminal (**Terminal > New Terminal**) and get the latest version. Do this every time, in case you edited on GitHub:

   ```
   git pull
   ```

3. Edit the file and save it.
4. Click **Preview** at the top of the editor to see the site before anyone else does. If there is no Preview button, run this in the terminal and press Ctrl+C to stop it:

   ```
   /Applications/Positron.app/Contents/Resources/app/quarto/bin/quarto preview
   ```

5. Publish:

   ```
   git add -A
   git commit -m "Describe the change"
   git push
   ```

## Check that it worked

1. Open the [Actions tab](https://github.com/ishwarvh/ishwarvh.github.io/actions). The newest run should have a green tick.
2. Refresh the website. If it looks old, force a refresh with Cmd+Shift+R.

## Common edits

### Add a paper

1. Save the figure in `images/`, about 1400 pixels wide, as `.png`, `.jpg` or `.webp`. Check that the paper's licence allows reuse. "ND" licences mean the figure must be shown whole and unaltered.
2. In `index.qmd`, find `## Research articles` and paste this above the first `::: {.paper}` line. Replace the title, both DOI links, the authors, the picture name and the licence:

   ```
   ::: {.paper}
   ### [Paper title](https://doi.org/10.xxxx/xxxxx) {#smith-2027}

   Smith A\*, **Hosamani IV\***, Heller S (2027). *Journal* 1(2): 3–4.

   [![](images/smith-2027.png){fig-alt="One sentence describing the figure"}](https://doi.org/10.xxxx/xxxxx)

   [Figure 1 from the paper, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)]{.credit}
   :::
   ```

For a paper with no picture, leave out the last two lines before `:::`. Reviews and book chapters work the same way, under their own headings.

### Add a talk or award

Add a line at the top of the list in `index.qmd`:

```
- **Feb 2027.** Talk title. *Meeting, City*
```

### Change the bio or education

Change only the words. Keep the symbols around them: `[...]{.lead-in}`, `[...]{.pill}`, and the `\` at the end of a degree line, which starts a new line.

### Add a "What I'm working on" post

1. In `posts/`, make a new folder with a short name, such as `new-finding`. The name becomes part of the web address.
2. In it, make a file called `index.qmd`:

   ```
   ---
   title: "Title of the post"
   date: 2027-02-01
   description: "One or two sentences shown on the home page."
   image: my-picture.png
   ---

   Write the post here.

   ![Caption for the picture](my-picture.png)
   ```

3. Put the picture in the same folder, or delete both picture lines.
4. Publish as usual. The home page shows the three newest posts, and "All posts" shows the rest.

To hide a post from the website, add `draft: true` under the date. Its text can still be read in this repository.

### Replace the headshot or a microscopy panel

Save the new picture over the old one in `images/`, with exactly the same file name and type. Keep microscopy panels square. If you replace the first panel, its 20 µm scale bar will be wrong unless the new image also covers 91 µm across. The bar's width is set by `.bar` in `custom.scss`.

## If something goes wrong

- **The Actions run has a red cross.** The live site stays as it was. Click the run to read the error. The usual cause is a missing quotation mark or wrong indentation in the block between the `---` lines.
- **The run is green but the page looks wrong.** These mistakes don't stop the build, so use Preview to catch them. A picture that doesn't load usually means its name doesn't match the file exactly, including capitals. Sections boxed together usually mean a missing `:::`.
- **`git push` is rejected.** Run `git pull --no-rebase`, then `git push` again.
- **You want to undo the last published change.** This puts the site back and keeps the history:

  ```
  git revert --no-edit HEAD
  git push
  ```

## Deprecated: HugoBlox version

This site is Quarto only. The earlier HugoBlox version is deprecated, no longer maintained, and not used by anything here. It is kept for reference at the tag `hugoblox-deprecated`.
