# Vahagn Shahnazaryan: academic website

A plain HTML/CSS site with five pages: About Me, CV, Research, Teaching, and Experience. All files sit in one folder, with no subfolders. GitHub Pages serves them as they are, at https://vahagnshahnazaryan.github.io

## Publish or update the site

1. Go to https://github.com/vahagnshahnazaryan/vahagnshahnazaryan.github.io and click **Add file → Upload files**. If the repository is empty, click **uploading an existing file** instead.
2. Select **all** the files in this folder (Ctrl+A on Windows, Cmd+A on Mac) and drag them onto the page. You can also click "choose your files" and select them all. Files with the same names replace the old ones.
3. Scroll down and click **Commit changes**.
4. Wait a minute or two, then reload the site with a hard refresh: **Ctrl+Shift+R** on Windows or **Cmd+Shift+R** on Mac. A normal reload can show the old styling for a few minutes.

The files:

| File | What it is |
|---|---|
| index.html, cv.html, research.html, teaching.html, experience.html | The five main pages |
| econ1010.html, teaching-philosophy.html, teaching-reviews.html, teaching-certifications.html | The pages behind the four buttons on the Teaching page |
| teaching-philosophy.pdf | Your teaching philosophy statement, shown on the Teaching Philosophy page |
| syllabus.html, syllabus-econ1010-fall2026.pdf | The ECON-1010 syllabus page and the syllabus file it shows |
| practical-course-design-plan.docx | Your Practical Course Design plan (Word), downloaded from the Introduction to Microeconomics page |
| style.css | Colors, fonts, and layout for every page |
| background.jpg, background-small.jpg | The Yerevan and Ararat background (the smaller one is for phones) |
| profile.jpg | Your photo |
| cv.pdf | Your CV; replace it with your own, using the same name |
| favicon.svg | The small icon shown in the browser tab |

## Things still to fill in

Text highlighted in yellow and shown in [brackets] still needs your details. In the code it looks like `<span class="todo">[Years]</span>`. Replace the whole span, including `<span class="todo">` and `</span>`, with your text.

## Change the look

Colors and the font (Arial) are set at the top of `style.css`: `--accent` is the burgundy and `--purple` the purple. The site switches to a dark theme automatically when a visitor's device is in dark mode.
