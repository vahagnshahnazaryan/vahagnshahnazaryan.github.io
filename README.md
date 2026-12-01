# Vahagn Shahnazaryan: academic website

A plain HTML/CSS site with five pages: About Me, CV, Research, Teaching, and Experience. There is nothing to install or build. GitHub Pages serves the files as they are, at https://vahagnshahnazaryan.github.io

## Publish or update the site

1. Go to https://github.com/vahagnshahnazaryan/vahagnshahnazaryan.github.io
2. If the repository is empty, click **uploading an existing file** on the Quick setup page. Otherwise, click **Add file → Upload files**.
3. Drag everything from inside this folder onto the page: the five `.html` files and the `assets`, `images`, and `files` folders. Drag them; the "choose your files" button can't select folders. Files with the same names replace the old ones.
4. Scroll down and click **Commit changes**.
5. The first time only: in **Settings → Pages**, check that the source is *Deploy from a branch* with `main` and `/ (root)`.

Changes appear on the live site within a minute or two.

## Things to replace

- **Email:** in `index.html`, replace `you@university.edu` in the `mailto:` link with your email address.
- **Photo:** replace `images/profile.jpg` with your photo, using the same file name. A square photo works best.
- **CV:** replace `files/cv.pdf` with your CV, using the same file name. The CV page and both "Download CV" buttons use it.
- **Placeholders:** text highlighted in yellow and shown in [brackets] still needs your details. In the code it looks like `<span class="todo">[Years]</span>`. Replace the whole span, including `<span class="todo">` and `</span>`, with your text.

## Change the look

Colors and fonts are set at the top of `assets/style.css`: `--accent` is the burgundy and `--purple` the purple. The background photo is `images/background.jpg` (with a smaller copy, `images/background-small.jpg`, for phones). The site switches to a dark theme automatically when a visitor's device is in dark mode.
