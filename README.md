# Academic website

A plain HTML/CSS site with five pages: Bio, CV, Research, Teaching, and Experience. There is nothing to install or build. GitHub Pages serves the files as they are.

## Publish it on GitHub Pages

1. Sign in to GitHub and create a new **public** repository named exactly `YOUR-USERNAME.github.io`, where `YOUR-USERNAME` is your GitHub username.
2. On the new repository's page, click **uploading an existing file**. Drag in everything from this folder (the five `.html` files and the `assets`, `images`, and `files` folders), then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*, choose the `main` branch and the `/ (root)` folder, and click **Save**.
4. After a minute or two, your site is live at `https://YOUR-USERNAME.github.io`.

The empty `.nojekyll` file tells GitHub to serve the files as they are. Because its name starts with a dot, your computer may hide it. The site works without it, so you don't need to upload it.

## Replace the placeholders

Text highlighted in yellow and shown in [brackets] is a placeholder. On GitHub, open a file, click the pencil icon, edit the text, and commit. Each placeholder looks like this in the code:

```html
<span class="todo">[University Name]</span>
```

Replace the whole span, including `<span class="todo">` and `</span>`, with your text. Your name, title, and university appear in the header and footer of every page, so update them in all five `.html` files.

- **Photo:** replace `images/profile.jpg` with your own photo, using the same file name. A square photo works best.
- **CV:** replace `files/cv.pdf` with your CV, using the same file name. The CV page and every "Download CV" button use this file.
- **Email and profile links:** on `index.html`, replace `you@university.edu` and the `#` links for LinkedIn, Google Scholar, and GitHub. Delete any line you don't need.
- **Adding a paper:** on `research.html`, copy one whole `<article class="entry"> ... </article>` block and edit the copy.

## Change the look

Colors and fonts are set at the top of `assets/style.css`. For example, `--accent` is the green used for links, buttons, and the active tab. The site switches to a dark theme automatically when a visitor's device is in dark mode.
