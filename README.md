# ymanish.github.io

Personal website of Manish Yadav, built with the [academicpages](https://github.com/academicpages/academicpages.github.io) Jekyll theme and hosted on GitHub Pages at <https://ymanish.github.io>.

## How to update content

All content is Markdown. Edit a file, commit, and push — GitHub Pages rebuilds automatically (~30–60 s).

| To change / add a...        | Edit / add a file in...                                                  |
| --------------------------- | ------------------------------------------------------------------------ |
| Bio / home page             | `_pages/about.md`                                                        |
| Publication                 | add the entry to `markdown_generator/publication.bib`, then regenerate (see below) |
| Research / industry project | `_portfolio/` (copy an existing file, edit)                              |
| CV text                     | `_pages/cv.md`                                                           |
| CV PDF                      | replace `files/cv-manish-yadav.pdf`                                      |
| Gallery photos              | add images to `images/`, link them in `_pages/gallery.md`               |
| Navigation menu             | `_data/navigation.yml`                                                   |
| Site / author details       | `_config.yml`                                                            |

You can edit directly on github.com (open the file → pencil icon → commit) — no local setup needed.

### Adding a publication

Publications are driven by a single BibTeX file: `markdown_generator/publication.bib`.
The Publications page lists each entry with a link to the original (from the `url`
or `doi` field).

To add a paper:

1. Add the BibTeX entry to `markdown_generator/publication.bib`
   (don't use `%` comment lines — BibTeX doesn't support them and the parser will fail).
2. Regenerate the publication files:
   ```bash
   cd markdown_generator
   python3 pubsFromBib.py        # needs: pip install --user pybtex
   ```
   This rewrites the files in `_publications/` from the `.bib`.
3. Commit and push the changed `.bib` and `_publications/` files.

(Or just send me the new BibTeX entry and I'll regenerate it for you.)

### Visitor analytics (GoatCounter)

The site is wired for [GoatCounter](https://www.goatcounter.com) — a free,
privacy-friendly visitor counter (no cookie-consent banner needed). It shows how
many people visit, which pages, where they come from (referrers), and their
country.

To turn it on:

1. Create a free account at <https://www.goatcounter.com> and pick a site code
   (your dashboard lives at `https://YOURCODE.goatcounter.com`).
2. Put that code in `_config.yml`:
   ```yaml
   analytics:
     provider: "custom"
     goatcounter:
       code: YOURCODE
   ```
3. Commit and push. Stats appear in your GoatCounter dashboard within a minute
   of the next visit.

Until `code` is filled in, no analytics script is loaded (safe to leave blank).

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
