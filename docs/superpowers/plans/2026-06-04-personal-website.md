# Personal Website (academicpages) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish Manish Yadav's personal academic website at `https://ymanish.github.io` using the academicpages Jekyll theme, populated with his real bio, publications, research/projects, CV, and a gallery placeholder.

**Architecture:** Bring the academicpages theme into the existing local repo (`/home/pol_schiessel/maya620d/Personal/manish-website`, which already holds the design spec and its own git history). Customize `_config.yml`, the author sidebar, and Markdown content files. Verify the build locally with Bundler/Jekyll when possible; the authoritative build is GitHub Pages, which builds Jekyll automatically from the `ymanish.github.io` repo's default branch. Publish by creating that repo with the already-authenticated `gh` CLI and pushing.

**Tech Stack:** Jekyll, academicpages theme, Ruby 3.2.3, Bundler, GitHub Pages, `gh` CLI.

**Note on verification:** This is a content/configuration project, not application code, so "tests" are build-and-render checks (`jekyll build` succeeds; pages contain expected content) rather than unit tests. Commit after each task.

**Key paths:**
- Working repo: `/home/pol_schiessel/maya620d/Personal/manish-website`
- Source assets: `/home/pol_schiessel/maya620d/Personal/manish-resume`
  - Photo: `resume/industry/profile.jpg`
  - CV PDF: `pdf/cv-manish-yadav.pdf`
  - Publications: `resume/shared/publication.bib`
- Remote repo to create: `ymanish.github.io` (GitHub user `ymanish`)

---

### Task 1: Bring academicpages theme into the repo

**Files:**
- Create: all academicpages files at repo root (preserving existing `docs/` and `.git/`)

- [ ] **Step 1: Clone academicpages into a temp directory**

```bash
cd /tmp
rm -rf academicpages-src
git clone --depth 1 https://github.com/academicpages/academicpages.github.io.git academicpages-src
```
Expected: clone succeeds, `/tmp/academicpages-src` exists with `_config.yml`, `_pages/`, `_publications/`, `_portfolio/`, `Gemfile`, etc.

- [ ] **Step 2: Copy theme files into the working repo, excluding the theme's git history and its sample content we will replace**

```bash
cd /tmp/academicpages-src
rm -rf .git
# Remove sample collection content we will recreate with real content
rm -f _publications/*.md _portfolio/*.md _posts/*.md _talks/*.md
rsync -a --exclude='.git' /tmp/academicpages-src/ /home/pol_schiessel/maya620d/Personal/manish-website/
```
Expected: theme files now present in the working repo alongside `docs/`.

- [ ] **Step 3: Verify structure**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
ls _pages _data Gemfile _config.yml
```
Expected: `_config.yml`, `Gemfile`, `_pages/`, `_data/` all listed, no error.

- [ ] **Step 4: Commit**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
git add -A
git commit -m "chore: add academicpages theme base"
```

---

### Task 2: Configure `_config.yml` (site + author identity)

**Files:**
- Modify: `_config.yml`

academicpages keeps site metadata and the author sidebar in `_config.yml`. Edit the following keys (search each key by name; replace its value). Leave all other keys at their defaults.

- [ ] **Step 1: Set site-wide settings**

Set these top-level keys to exactly these values:

```yaml
locale: "en-US"
title: "Manish Yadav"
title_separator: "-"
name: "Manish Yadav"
description: "Postdoctoral scientist in chromatin physics and machine learning at the Physics of Life cluster, TU Dresden."
url: "https://ymanish.github.io"
baseurl: ""
repository: "ymanish/ymanish.github.io"
```

- [ ] **Step 2: Set the author sidebar block**

Find the `author:` block and set it to:

```yaml
author:
  name: "Manish Yadav"
  avatar: "profile.jpg"
  bio: "Postdoctoral scientist — chromatin physics & machine learning, PoL, TU Dresden."
  location: "Dresden, Germany"
  email: "manish20072013@gmail.com"
  googlescholar: "https://scholar.google.com/citations?user=uqXp1jAAAAAJ"
  linkedin: "manish-yadav-phd-191370a2"
  github: "ymanish"
```

(Remove or leave blank any other social keys in the block — `twitter`, `orcid`, etc. — so they don't render empty icons. Delete the lines you don't use.)

- [ ] **Step 3: Confirm the analytics/comments stay off**

Ensure `analytics:` provider is `false` (default) and `comments:` provider is `false` (default). No change needed unless they are set; if set, blank them.

- [ ] **Step 4: Verify YAML parses**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
ruby -ryaml -e "YAML.load_file('_config.yml'); puts 'YAML OK'"
```
Expected: `YAML OK` (no parse error).

- [ ] **Step 5: Commit**

```bash
git add _config.yml
git commit -m "config: set site identity and author sidebar"
```

---

### Task 3: Add profile photo

**Files:**
- Create: `images/profile.jpg`

- [ ] **Step 1: Copy the photo into the theme's images folder**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
cp /home/pol_schiessel/maya620d/Personal/manish-resume/resume/industry/profile.jpg images/profile.jpg
ls -la images/profile.jpg
```
Expected: file exists (~63 KB). The `author.avatar: "profile.jpg"` set in Task 2 resolves to `images/profile.jpg`.

- [ ] **Step 2: Commit**

```bash
git add images/profile.jpg
git commit -m "content: add profile photo"
```

---

### Task 4: About / home page content

**Files:**
- Modify: `_pages/about.md`

- [ ] **Step 1: Replace the body of `_pages/about.md`**

Keep the existing front matter keys (`permalink: /`, `layout: single`, etc.) at the top of the file. Replace everything BELOW the closing `---` with:

```markdown
My name is Manish Yadav. I am a postdoctoral scientist at the [Physics of Life (PoL)](https://physics-of-life.tu-dresden.de/) cluster, TU Dresden, in the [Helmut Schiessel group](https://tu-dresden.de/). I am interested in chromatin physics — specifically how chromatin compaction regulates gene expression and the transfer of epigenetic information.

I completed my PhD in the same group, supervised by Helmut Schiessel. During my PhD I developed the first scalable, genome-wide framework for sequence-dependent nucleosome energetics from a rigid base-pair DNA model, and built stochastic models of nucleosome–protamine competition during spermiogenesis. Before my PhD I worked as a Data Scientist (Sigmoid Analytics and Flynava Technologies), building forecasting, recommendation, and lead-scoring systems in production. I finished my BT-MT dual degree in Biological Sciences and Bioengineering at IIT Kanpur, where I worked with Dr. R. Sankararamakrishnan.

Outside research I enjoy basketball, mountaineering, and cycling — some photos are on the [Gallery](/gallery/) page.

## Research interests

- Chromatin physics and nucleosome energetics
- Statistical mechanics, polymer physics, and stochastic processes
- Physics-informed machine learning
- Genomics and high-throughput sequencing analysis

## Selected publications

See the full list on the [Publications](/publications/) page. Recent work:

- *Theoretical framework for calculating sequence-dependent physical properties of nucleosomes* — **PRX Life**, 2026.
- *The role of transcript regions and amino acid choice in nucleosome positioning* — **NAR Genomics and Bioinformatics**, 2023.
```

- [ ] **Step 2: Verify the file still has valid front matter**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
head -20 _pages/about.md
```
Expected: a `---` front-matter block at top with `permalink: /`, then the new body.

- [ ] **Step 3: Commit**

```bash
git add _pages/about.md
git commit -m "content: write About/home page"
```

---

### Task 5: Publications

academicpages renders each file in `_publications/` on the `/publications/` page. Create one Markdown file per paper. The filename convention is `YYYY-MM-DD-slug.md`.

**Files:**
- Create: `_publications/2026-04-01-nucleosome-physical-properties.md`
- Create: `_publications/2023-07-01-transcript-regions-nucleosome-positioning.md`
- Create: `_publications/2020-10-01-cbp-kix-memory.md`

- [ ] **Step 1: Create publication 1 (PRX Life 2026)**

File `_publications/2026-04-01-nucleosome-physical-properties.md`:

```markdown
---
title: "Theoretical framework for calculating sequence-dependent physical properties of nucleosomes"
collection: publications
permalink: /publication/2026-nucleosome-physical-properties
date: 2026-04-01
venue: "PRX Life"
paperurl: "https://link.aps.org/doi/10.1103/rh7r-ysrf"
citation: "E. Skoruppa*, M. Yadav*, T. van Heesch, J. Vreede, H. Schiessel. &quot;Theoretical framework for calculating sequence-dependent physical properties of nucleosomes.&quot; <i>PRX Life</i>, 2026. (*equal contribution)"
---
A theoretical framework for computing sequence-dependent physical properties of nucleosomes from a rigid base-pair DNA model. (\*Equal contribution.)

[Read it here](https://link.aps.org/doi/10.1103/rh7r-ysrf) — DOI: 10.1103/rh7r-ysrf
```

- [ ] **Step 2: Create publication 2 (NAR GAB 2023)**

File `_publications/2023-07-01-transcript-regions-nucleosome-positioning.md`:

```markdown
---
title: "The role of transcript regions and amino acid choice in nucleosome positioning"
collection: publications
permalink: /publication/2023-transcript-regions-nucleosome-positioning
date: 2023-07-01
venue: "NAR Genomics and Bioinformatics"
paperurl: "http://dx.doi.org/10.1093/nargab/lqad080"
citation: "M. Yadav, M. Zuiddam, H. Schiessel. &quot;The role of transcript regions and amino acid choice in nucleosome positioning.&quot; <i>NAR Genomics and Bioinformatics</i>, 5(3), 2023."
---
How coding constraints and transcript architecture shape nucleosome positioning across eukaryotes, using machine learning and statistical analysis of genome-wide sequence features.

[Read it here](http://dx.doi.org/10.1093/nargab/lqad080) — DOI: 10.1093/nargab/lqad080
```

- [ ] **Step 3: Create publication 3 (BMC Biology 2020)**

File `_publications/2020-10-01-cbp-kix-memory.md`:

```markdown
---
title: "The CBP KIX domain regulates long-term memory and circadian activity"
collection: publications
permalink: /publication/2020-cbp-kix-memory
date: 2020-10-01
venue: "BMC Biology"
paperurl: "http://dx.doi.org/10.1186/s12915-020-00886-1"
citation: "S. Chatterjee, ..., M. Yadav, et al. &quot;The CBP KIX domain regulates long-term memory and circadian activity.&quot; <i>BMC Biology</i>, 18(1), 2020."
---
Identification of differentially expressed genes in mouse hippocampus; contribution to a study of how the CBP KIX domain regulates long-term memory and circadian activity.

[Read it here](http://dx.doi.org/10.1186/s12915-020-00886-1) — DOI: 10.1186/s12915-020-00886-1
```

- [ ] **Step 4: Verify the publications page is enabled**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
ls _pages/publications.md && grep -n "permalink" _pages/publications.md
```
Expected: `_pages/publications.md` exists with `permalink: /publications/`. (It ships with the theme.)

- [ ] **Step 5: Commit**

```bash
git add _publications/
git commit -m "content: add three publications"
```

---

### Task 6: Research / Projects (portfolio collection)

academicpages renders `_portfolio/` files on the `/portfolio/` page as cards. Create one file per highlight.

**Files:**
- Create: `_portfolio/01-nucleosome-energetics.md`
- Create: `_portfolio/02-nucleosome-protamine.md`
- Create: `_portfolio/03-industry-data-science.md`

- [ ] **Step 1: Create research project 1**

File `_portfolio/01-nucleosome-energetics.md`:

```markdown
---
title: "Genome-wide nucleosome energetics"
excerpt: "First scalable, genome-wide framework for sequence-dependent nucleosome energetics from a rigid base-pair DNA model, capturing enthalpic and entropic contributions. Published in PRX Life."
collection: portfolio
---
First scalable, genome-wide framework for sequence-dependent nucleosome energetics, built from a rigid base-pair DNA model and capturing both enthalpic and entropic contributions. Published in *PRX Life* (2026).
```

- [ ] **Step 2: Create research project 2**

File `_portfolio/02-nucleosome-protamine.md`:

```markdown
---
title: "Nucleosome–protamine competition in spermiogenesis"
excerpt: "Stochastic models of nucleosome–protamine competition predicting sequence-dependent histone retention, validated against high-throughput sequencing data."
collection: portfolio
---
Stochastic models of nucleosome–protamine competition during spermiogenesis, predicting sequence-dependent histone retention and validated against high-throughput sequencing data.
```

- [ ] **Step 3: Create industry project 3**

File `_portfolio/03-industry-data-science.md`:

```markdown
---
title: "Industry data science: forecasting, recommendation, lead scoring"
excerpt: "Production ML at Sigmoid Analytics and Flynava: demand forecasting, recommender systems, reinforcement-learning lead scoring, and dynamic pricing intelligence on AWS EMR / PySpark."
collection: portfolio
---
Production machine learning delivered end-to-end at Sigmoid Analytics and Flynava Technologies: ensemble demand forecasting, recommender systems, a reinforcement-learning lead-scoring system, and a dynamic pricing decision-intelligence system (Flydubai), built on AWS EMR / PySpark.
```

- [ ] **Step 4: Verify the portfolio page exists**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
ls _pages/portfolio.md && grep -n "permalink" _pages/portfolio.md
```
Expected: `_pages/portfolio.md` exists with `permalink: /portfolio/`.

- [ ] **Step 5: Commit**

```bash
git add _portfolio/
git commit -m "content: add research and industry project cards"
```

---

### Task 7: CV page + downloadable PDF

**Files:**
- Create: `files/cv-manish-yadav.pdf`
- Modify or create: `_pages/cv.md`

- [ ] **Step 1: Copy the CV PDF into the site**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
mkdir -p files
cp /home/pol_schiessel/maya620d/Personal/manish-resume/pdf/cv-manish-yadav.pdf files/cv-manish-yadav.pdf
ls -la files/cv-manish-yadav.pdf
```
Expected: PDF present (~232 KB).

- [ ] **Step 2: Replace `_pages/cv.md` with a concise CV page that links the PDF**

Keep/recreate the front matter. Full file contents:

```markdown
---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

[Download my CV (PDF)](/files/cv-manish-yadav.pdf){: .btn .btn--primary}

## Education

- **PhD, Physics (Biophysics)**, TU Dresden, 2021–2026
- **B.Tech & M.Tech, Biological Sciences & Bioengineering**, IIT Kanpur, 2013–2018

## Experience

- **Postdoctoral Scientist**, Physics of Life (PoL), TU Dresden — Feb 2026–present
- **Doctoral Researcher**, Physics of Life (PoL), TU Dresden — Sep 2021–Feb 2026
- **Senior Data Scientist**, Sigmoid Analytics, Bengaluru — Apr 2019–Jul 2021
- **Data Scientist**, Flynava Technologies, Bengaluru — Jul 2018–Mar 2019

## Skills

- **ML & Data Science:** predictive modeling, forecasting, recommender systems, reinforcement learning, neural nets, PINNs, MLOps, A/B testing, model monitoring
- **Programming & Computing:** Python, C, R, SQL, PySpark, NumPy, Pandas, scikit-learn, TensorFlow, AWS EMR, Bash, Git, HPC, Singularity
- **Modeling & Theory:** statistical mechanics, stochastic processes, Monte Carlo, Markov chains, biophysical modeling, genomics (NGS)

## Awards

- Best Poster Award — 11th Intl. Conference of Biological Physics, Seoul (2023)
- Sigmoid "Above & Beyond" (2020) and "Three Cheers" (2019)
- Summer Innovation Award, IIT Kanpur (2016)
- National Merit Scholarship (ESSA), Indian Army (2013)
- JEE Advanced — Rank 2505 among 1.4 million candidates (2013)

## Publications

See the [Publications](/publications/) page.
```

- [ ] **Step 3: Commit**

```bash
git add files/cv-manish-yadav.pdf _pages/cv.md
git commit -m "content: add CV page and downloadable PDF"
```

---

### Task 8: Gallery placeholder page

**Files:**
- Create: `_pages/gallery.md`

- [ ] **Step 1: Create `_pages/gallery.md`**

Full file contents:

```markdown
---
layout: archive
title: "Gallery"
permalink: /gallery/
author_profile: true
---

A few photos from outside the lab — basketball, mountaineering, and cycling.

*Photos coming soon.*

<!--
To add photos later:
1. Put image files in the `images/` folder (e.g. images/climbing-1.jpg).
2. Add them below with Markdown image syntax:
   ![Climbing in the Alps](/images/climbing-1.jpg)
-->
```

- [ ] **Step 2: Commit**

```bash
git add _pages/gallery.md
git commit -m "content: add gallery placeholder page"
```

---

### Task 9: Trim navigation to the chosen pages

academicpages defines the top navigation in `_data/navigation.yml`. Reduce it to the chosen sections and drop unused ones (blog/posts, talks, teaching, guide).

**Files:**
- Modify: `_data/navigation.yml`

- [ ] **Step 1: Replace `_data/navigation.yml` contents**

Full file contents:

```yaml
main:
  - title: "About"
    url: /
  - title: "Publications"
    url: /publications/
  - title: "Research"
    url: /portfolio/
  - title: "CV"
    url: /cv/
  - title: "Gallery"
    url: /gallery/
```

- [ ] **Step 2: Remove leftover theme pages that are no longer linked (avoid stray/empty pages)**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
rm -f _pages/talks.md _pages/teaching.md _pages/talkmap.md _pages/talkmap.ipynb \
      _pages/year-archive.md _pages/404.md 2>/dev/null
ls _pages
```
Expected: remaining files are `about.md`, `publications.md`, `portfolio.md`, `cv.md`, `gallery.md` (plus possibly `category-archive.md`/`tag-archive.md` which are harmless). Keep `404.md` if you prefer a custom 404 — optional; removing it falls back to GitHub's default.

- [ ] **Step 3: Verify YAML parses**

```bash
ruby -ryaml -e "YAML.load_file('_data/navigation.yml'); puts 'NAV OK'"
```
Expected: `NAV OK`.

- [ ] **Step 4: Commit**

```bash
git add _data/navigation.yml _pages/
git commit -m "config: trim navigation to About/Publications/Research/CV/Gallery"
```

---

### Task 10: Local build verification (best effort)

Verify the site builds before publishing. If Bundler/native-gem installation fails in this environment, skip to Task 11 and rely on the GitHub Pages build (Task 12) — note the skip explicitly.

**Files:** none (build only)

- [ ] **Step 1: Install Bundler (user-local) and add webrick for Ruby 3**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
gem install --user-install bundler 2>&1 | tail -3
export PATH="$(ruby -e 'puts Gem.user_dir')/bin:$PATH"
bundle --version
```
Expected: a Bundler version prints. If `gem install` fails (permissions/network), record the failure and skip to Task 11.

- [ ] **Step 2: Install dependencies**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
bundle config set --local path 'vendor/bundle'
echo "vendor/" >> .gitignore
bundle add webrick --skip-install 2>/dev/null || true
bundle install 2>&1 | tail -15
```
Expected: `Bundle complete`. If native extensions fail to build, record the failure and skip to Task 11.

- [ ] **Step 3: Build the site**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
bundle exec jekyll build 2>&1 | tail -20
```
Expected: `done in ... seconds` with no `Error`/`Liquid Exception`. The `_site/` directory is generated.

- [ ] **Step 4: Sanity-check generated output**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
test -f _site/index.html && grep -q "Manish Yadav" _site/index.html && echo "HOME OK"
test -f _site/publications/index.html && grep -q "PRX Life" _site/publications/index.html && echo "PUBS OK"
test -f _site/cv/index.html && echo "CV OK"
test -f _site/files/cv-manish-yadav.pdf && echo "PDF OK"
```
Expected: `HOME OK`, `PUBS OK`, `CV OK`, `PDF OK`.

- [ ] **Step 5: Ensure build artifacts are ignored, then commit**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
grep -qxF "_site/" .gitignore || echo "_site/" >> .gitignore
grep -qxF ".jekyll-cache/" .gitignore || echo ".jekyll-cache/" >> .gitignore
git add .gitignore Gemfile Gemfile.lock 2>/dev/null
git commit -m "build: verify local Jekyll build; ignore build artifacts" || echo "nothing to commit"
```

---

### Task 11: Maintenance README

**Files:**
- Modify: `README.md` (academicpages ships one; replace it with site-specific instructions)

- [ ] **Step 1: Replace `README.md`**

Full file contents:

```markdown
# ymanish.github.io

Personal website of Manish Yadav, built with the [academicpages](https://github.com/academicpages/academicpages.github.io) Jekyll theme and hosted on GitHub Pages at <https://ymanish.github.io>.

## How to update content

All content is Markdown. Edit a file, commit, and push — GitHub Pages rebuilds automatically (~30–60 s).

| To change / add a... | Edit / add a file in... |
|----------------------|--------------------------|
| Bio / home page      | `_pages/about.md`        |
| Publication          | `_publications/` (copy an existing file, rename `YYYY-MM-DD-slug.md`, edit) |
| Research/industry project | `_portfolio/` (copy an existing file, edit) |
| CV text              | `_pages/cv.md`           |
| CV PDF               | replace `files/cv-manish-yadav.pdf` |
| Gallery photos       | add images to `images/`, link them in `_pages/gallery.md` |
| Navigation menu      | `_data/navigation.yml`   |
| Site/author details  | `_config.yml`            |

You can edit directly on github.com (click the file → pencil icon → commit) — no local setup needed.

## Local preview (optional)

```bash
bundle install
bundle exec jekyll serve
# open http://localhost:4000
```
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: site maintenance README"
```

---

### Task 12: Publish to GitHub Pages

The `gh` CLI is already authenticated as `ymanish`. A repo named `ymanish.github.io` is served at the root domain automatically.

**Files:** none (publish only)

- [ ] **Step 1: Confirm we are on a sensible default branch**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
git branch --show-current
```
Note the branch name (likely `master`). GitHub Pages for a user site builds from the repo's default branch.

- [ ] **Step 2: Create the remote repo and push**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
gh repo create ymanish.github.io --public --source=. --remote=origin --push
```
Expected: repo created at `https://github.com/ymanish/ymanish.github.io` and the current branch pushed. The pushed branch becomes the default branch.

- [ ] **Step 3: Ensure GitHub Pages is enabled on the pushed branch**

```bash
cd /home/pol_schiessel/maya620d/Personal/manish-website
BRANCH="$(git branch --show-current)"
gh api -X POST repos/ymanish/ymanish.github.io/pages -f "source[branch]=$BRANCH" -f "source[path]=/" 2>&1 | tail -5 \
  || gh api -X PUT repos/ymanish/ymanish.github.io/pages -f "source[branch]=$BRANCH" -f "source[path]=/" 2>&1 | tail -5
```
Expected: a JSON response describing the Pages site (or a message that Pages is already enabled). For a `*.github.io` user repo, Pages is often auto-enabled on first push; if the call says it already exists, that is success.

- [ ] **Step 4: Wait for the build, then verify the live site**

```bash
sleep 60
gh api repos/ymanish/ymanish.github.io/pages/builds/latest --jq '.status' 2>&1
curl -sSI https://ymanish.github.io | head -1
curl -sS https://ymanish.github.io | grep -c "Manish Yadav"
```
Expected: build status `built`; HTTP `200`; the grep count is `>= 1`. The first build can take a few minutes — if status is `building`, wait and re-run Step 4.

- [ ] **Step 5: Final report**

Confirm to the user: site is live at <https://ymanish.github.io>, list the pages (About, Publications, Research, CV, Gallery), and remind them to (a) add Gallery photos later and (b) edit content via the table in `README.md`.

---

## Notes for the implementer

- **Do not commit `_site/`, `vendor/`, or `.jekyll-cache/`** — Task 10 adds them to `.gitignore`.
- **If local build (Task 10) is skipped**, be extra careful with YAML/front-matter syntax since GitHub Pages is then the first build. The `ruby -ryaml` checks in Tasks 2 and 9 still run without Bundler and catch the most common breakage.
- **academicpages on Ruby 3** needs `webrick` (handled in Task 10). This only affects local serving, not the GitHub Pages build.
- **Links in `_config.yml`**: academicpages expects `linkedin` and `github` as handles (not full URLs), but `googlescholar` as a full URL — values in Task 2 follow that convention.
