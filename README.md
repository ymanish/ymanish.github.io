# ymanish.github.io

Personal website of Manish Yadav, built with the [academicpages](https://github.com/academicpages/academicpages.github.io) Jekyll theme and hosted on GitHub Pages at <https://ymanish.github.io>.

## How to update content

All content is Markdown. Edit a file, commit, and push — GitHub Pages rebuilds automatically (~30–60 s).

| To change / add a...        | Edit / add a file in...                                                  |
| --------------------------- | ------------------------------------------------------------------------ |
| Bio / home page             | `_pages/about.md`                                                        |
| Publication                 | `_publications/` (copy an existing file, rename `YYYY-MM-DD-slug.md`, edit) |
| Research / industry project | `_portfolio/` (copy an existing file, edit)                              |
| CV text                     | `_pages/cv.md`                                                           |
| CV PDF                      | replace `files/cv-manish-yadav.pdf`                                      |
| Gallery photos              | add images to `images/`, link them in `_pages/gallery.md`               |
| Navigation menu             | `_data/navigation.yml`                                                   |
| Site / author details       | `_config.yml`                                                            |

You can edit directly on github.com (open the file → pencil icon → commit) — no local setup needed.

### Adding a publication

Each file in `_publications/` needs `category: manuscripts` in its front matter to
appear under "Journal Articles" on the Publications page. Copy an existing file in
that folder as a template.

### Adding gallery photos

1. Put image files in `images/` (e.g. `images/climbing-1.jpg`).
2. Reference them in `_pages/gallery.md`:
   `![Climbing in the Alps](/images/climbing-1.jpg)`

## Local preview (optional)

Requires Ruby with development headers (`ruby-dev`) so native gems can build:

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```

If `bundle install` fails compiling native extensions, install the Ruby dev
headers for your system first (e.g. `sudo apt install ruby-dev build-essential`).
This is only needed for local preview — GitHub Pages builds the site remotely.
