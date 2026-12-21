# Metro Math

Static website for Metro Math ([pghmetromath.com](https://pghmetromath.com)). There is no build step for the pages: open `index.html` in a browser, or serve this folder with any static file server (for example `python -m http.server 8000`).

## Layout

```
index.html            Home (latest / upcoming competition at the top)
about.html            About
classes.html          Classes
pastcomps.html        Past competitions: flyers, winners, photos
questions.html        Past questions and answer keys
team.html             Team
css/
  style.css           Site styles (edit this one)
  bootstrap.min.css   Compiled Bootstrap, used for the grid, mobile menu and carousels
scss/                 Bootstrap source used to generate css/bootstrap.min.css
resources/
  brand/              Logo, favicons and hero image
  team/               Team photos, named firstname-lastname
  portfolio/          Portfolio slides shown on the About page
  workshops/YYYY-MM/  Workshop photos
  competitions/YYYY-MM/
    flyer.png         Competition flyer
    winners-N.png     Sponsor / winner slides (960x540)
    photo-N.jpg       Event photos, numbered in the order they were taken
    questions/        Original files as handed out (docx/pdf); kept for the record
  past-questions/YYYY-MM/
    grades-X-Y-sprint.pdf, grades-X-Y-target.pdf   Question papers, one pair per division
    answer-key.pdf                                 One page per division
```

The only script is Bootstrap's bundle, loaded from a CDN at the bottom of each page.

## Workflow

Make changes on a branch, open a pull request, and merge into `main`. The live site is served from `main`.

```
git switch main && git pull
git switch -c update/short-description
# ...edit, then commit...
git push -u origin update/short-description
gh pr create
```

## Styles

Colours, fonts and the corner radius are CSS variables at the top of `css/style.css`. The main building blocks:

- `.section` / `.section-white`: page sections, separated by a thin rule.
- `.label`: the small uppercase label with an orange bar above a heading.
- `.button`, `.button-outline`, `.button-small`: links styled as buttons.
- `.card-plain`: white card for classes and partners.
- `.frame`: image box with a fixed shape (see below).

## Images

Every photo sits inside a `.frame`, which has a fixed shape (`frame-wide` 16:9, `frame-square`, `frame-portrait` 4:5, `frame-flyer`, or 4:3 by default). The image is cropped to fill it, so you can replace any picture with one of a different size and the layout will not move. Images that contain text, such as winner slides and flyers, also use `frame-contain` so they are shown whole instead of cropped.

- Use lowercase file names with hyphens and no spaces, such as `jane-doe.jpg`. Hosts on Linux treat `Photo.jpg` and `photo.jpg` as different files.
- Use forward slashes in paths: `resources/team/jane-doe.jpg`.
- Give each image a short `alt` description of what it shows.
- Resize camera photos before committing (about 2000px wide, JPEG quality 85, which keeps each one around 400 KB). Full-size originals can sit in an `originals/` folder, which git ignores.

## Running a competition

**Before:** put the flyer in `resources/competitions/YYYY-MM/flyer.png` and update the hero section at the top of `index.html` (date, time, location, cost and the "Register now" form link).

**After:**

1. Close registration in the `index.html` hero: remove the "Register now" button, say the competition has taken place, and link to `pastcomps.html#comp-YYYY-MM`.
2. Add winner slides and photos to `resources/competitions/YYYY-MM/`. Slide 1 is the shared logo slide; each later slide lists two grades' top ten.
3. In `pastcomps.html`, copy one `<article class="competition">` block, put it at the top, and change the date, file paths, `id="comp-YYYY-MM"` and carousel id (`winners-YYYY-MM`).
4. Add the question papers and answer key to `resources/past-questions/YYYY-MM/` (see below).
5. Update the competition count in `about.html` and the donation total in `index.html` if they changed.

## Past questions

Each competition's files go in `resources/past-questions/YYYY-MM/`: `grades-3-5-sprint.pdf`, `grades-3-5-target.pdf`, `grades-6-8-sprint.pdf`, `grades-6-8-target.pdf` and `answer-key.pdf` (use the divisions that competition actually had, for example `grades-3-4-…`, `grades-5-6-…`, `grades-7-8-…` from December 2026). Keep the papers as they were handed out. The answer key is a plain list of answers, one page per division. To add a competition, copy one `<article class="competition">` block in `questions.html`, put it at the top, and change the date and folder in its links. If a round is missing, delete its `<li>` and say so in a `<p class="question-note">` under the list.

## Navigation and footer

Each page has its own copy of the navbar and footer, so make changes to them in all six HTML files. On each page, the current page's nav link has `class="nav-link active" aria-current="page"`.
