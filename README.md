# kyleliamwalker.github.io

Personal website, built with [Hugo](https://gohugo.io) and published to GitHub Pages automatically whenever `master` is pushed.

## Preview locally

```
hugo server
```

Then open http://localhost:1313. The page reloads as you save files. Nothing goes live until you push.

## Common edits

| To change… | Edit |
|---|---|
| Name, role, affiliation, sidebar links | `hugo.toml` → `[params]` |
| Top menu (incl. CV link) | `hugo.toml` → `[menus]` |
| Homepage text | `content/_index.md` |
| Research page | `content/research.md` |

**Add a news item:** copy any file in `content/news/`, change the front matter, and write the post below it. Leave the body empty to list it without a page. The homepage shows the latest five automatically.

**Add a publication:** copy a file in `content/publications/` and edit `title`, `date`, `authors`, `venue` and `link`. Put the abstract below the `---`.

**Add an award:** copy a file in `content/awards/`; `weight` sets the order (1 = top).

**Add a workshop:** copy a file in `content/workshops/`; `link` points the title at an external site.

**Images:** put them in `assets/images/` and use `![description](/images/name.jpg)`. Large photos are resized and compressed automatically.

**Files (PDFs, CVs):** put them in `static/files/`; they appear at `/files/name.pdf`.

## Layout and design

Templates are in `layouts/`, styles in `assets/css/main.css`.
