# kyleliamwalker.github.io

Personal website, built with [Hugo](https://gohugo.io). Every push to `master` publishes it to GitHub Pages automatically (takes about a minute; progress is under the repo's **Actions** tab).

## Workflow

1. Edit or add a file (see below).
2. Preview (optional): run `hugo server` and open http://localhost:1313. The page reloads as you save.
3. Commit and push to `master`. That's it: the site rebuilds and goes live.

Quick edits also work straight from the GitHub website: open a file, click the pencil, edit, commit. The site updates the same way.

## Adding things

Run one of these from the project folder. It creates a file with all the fields ready to fill in:

```
hugo new content news/my-talk-name.md
hugo new content publications/journal-2025.md
hugo new content awards/award-name.md
hugo new content workshops/workshop-name.md
hugo new content research/project-name.md
```

The file name becomes the page address, and the title is pre-filled from it (edit as needed). Without Hugo, you can instead copy any existing file in the same folder and change it.

| Item | Where it shows | Notes |
|---|---|---|
| **News** (`content/news/`) | Home page (latest 5) and the full list at `/news/` | Leave the text below the `---` empty to list the item without its own page. |
| **Publication** (`content/publications/`) | Publications page, grouped by year | `K. L. Walker` in `authors` is bolded automatically. Put the abstract below the `---`. |
| **Award** (`content/awards/`) | About page, "Grants & Awards" | `weight` sets the order (1 = top). |
| **Workshop** (`content/workshops/`) | About page, "Workshops organised" | `link` points the title at the workshop's website. |
| **Research project** (`content/research/`) | Research page, "Selected research projects" | `weight` sets the order; `publications` lists related papers by file name (e.g. `icra2024`), shown in shorthand (e.g. "ICRA 2024") on the card; `tags` (optional) shows keyword chips. |

## Editing pages

| To change… | Edit |
|---|---|
| Home page intro and video clips | `content/_index.md` (clips: the `videos` list at the top) |
| Opportunities box on the home page | `content/opportunities/index.md` |
| About page bio, photo collage, logos and CV link | `content/about.md` (logos: the `logos` list at the top; CV: put the PDF in `static/files/` named as in `cv:`) |
| Research overview and topics | `content/research/_index.md` (topics: the `topics` list at the top) |
| Research projects | one file per project in `content/research/` (see "Research page" below) |
| Teaching page | `content/teaching.md` |
| Name, role, department, affiliation, location, photo | `hugo.toml` → `[params]` |
| Email and icon links in the sidebar | `hugo.toml` → `email` and `[[params.social]]` |
| Top menu | `hugo.toml` → `[menus]` |
| Number of news items on the home page | `hugo.toml` → `homeNewsCount` |

**Sidebar icons:** each `[[params.social]]` entry has a `name` (shown on hover), a `url` and an `icon`, which is the name of a file in `assets/icons/` without `.svg`. To add a new icon, drop an SVG into that folder (e.g. from [Font Awesome](https://fontawesome.com/search?ic=free)).

## Research page

The Research page has three parts, top to bottom:

1. **Overview:** the text below the `---` in `content/research/_index.md`.
2. **Research topics:** the `topics` list at the top of the same file. Each topic has a `title`, an `image` (shown as a small square; photos work best), a short `text` paragraph, and an optional closing `cta` line. Add, remove or reorder topics by editing the list.
3. **Selected research projects:** one file per project in `content/research/` (`hugo new content research/project-name.md`). `weight` sets the order. Projects are cards only: the text below the `---` is kept for later but not shown, and `build: render: never` stops a separate page being built. Venue shorthands are set in `layouts/research/section.html`.

## Images and files

- **Images:** put them in `assets/images/` and use `![description](/images/name.jpg)` in any page. Large photos are resized and compressed automatically.
- **Spare photos:** `assets/images/spare-photos/` holds photos that aren't used on the site yet (e.g. for news items). Use them as `/images/spare-photos/name.jpg`. (`.heic` files can't be shown on the web; convert them to `.jpg` first.)
- **Logos (About page):** put the file in `assets/images/logos/` and add it to the `logos` list in `content/about.md`. Logos are shown 40 px tall; if one looks too big or too small, add `height:` (in pixels). If an image has a wide white border, add `crop:` (e.g. `"596x210"`) to trim it.
- **Files (PDFs etc.):** put them in `static/files/`. They appear at `/files/name.pdf`.
- **Home page clips:** put video files (`.mp4`) in `static/videos/` and add the file names to the `videos` list in `content/_index.md`. Keep clips short and small (ideally under ~10 MB).

## Layout and design

Templates are in `layouts/`, styles in `assets/css/main.css`, and the templates for new content in `archetypes/`.

**Colours and fonts** are set at the top of `assets/css/main.css`: the light palette in `:root`, the dark palette below it, and the fonts in `--font-body` and `--font-head` (font files are in `static/fonts/`).
