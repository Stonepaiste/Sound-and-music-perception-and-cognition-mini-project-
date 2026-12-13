# Mini project report site

A one-page report site for GitHub Pages. Plain HTML and CSS, no build step.

## Files
- `index.html`: the report. Yellow "TO DO" boxes and `[brackets]` are placeholders.
- `style.css`: the look (colours at the top).
- `figures/`: put your plots here as PNG and change the `src` of each `<img>`.
- `audio/`: optional MP3 clips (only if you are allowed to share them).
- `.nojekyll`: tells GitHub to serve the files as they are.

## Preview on your computer
Just double-click `index.html`; it opens in your browser.

## Put it online (about 5 minutes)
1. On github.com click **New repository**. Name it e.g. `sleep-token-report`, set it to **Public**, click **Create repository**.
2. Click **uploading an existing file**, drag in everything from this folder (`index.html`, `style.css`, `README.md`, `.nojekyll`, `figures/`, `audio/`), then **Commit changes**.
   (On a Mac, `.nojekyll` is hidden in Finder: press Cmd+Shift+. to show it.)
3. Go to **Settings > Pages**. Under "Build and deployment" choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. Wait 1 to 2 minutes and reload. The link appears at the top: `https://<your-username>.github.io/sleep-token-report/`.

To update later: open the file on github.com, click the pencil, edit, **Commit changes**. The site updates in about a minute.

Note: GitHub Pages sites are public, even if the repository is private (on a free account the repository must be public).
