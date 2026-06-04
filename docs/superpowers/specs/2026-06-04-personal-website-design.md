# Personal Website — Manish Yadav

**Date:** 2026-06-04
**Status:** Approved design, pending implementation plan

## Goal

Build a personal academic/professional website for Manish Yadav, hosted free on
GitHub Pages at **`ymanish.github.io`** (user's main GitHub Pages site). Purpose:
present professional background, research, publications, and skills — primarily
for job hunting and professional visibility. A detailed online complement to the
PDF resume.

## Owner / subject

- **Name:** Manish Yadav
- **Current role:** Postdoctoral Scientist, Physics of Life (PoL) cluster, TU
  Dresden — Helmut Schiessel group
- **Field:** Chromatin physics + machine learning; prior data-science industry
  experience
- **GitHub username:** `ymanish`
- **Contact:** manish20072013@gmail.com · +49 152 5655 9136 · Dresden, Germany
- **Links:**
  - LinkedIn: https://www.linkedin.com/in/manish-yadav-phd-191370a2/
  - GitHub: https://github.com/ymanish
  - Google Scholar: https://scholar.google.com/citations?user=uqXp1jAAAAAJ

## Technology decision

- **Generator:** Jekyll, using the **academicpages** theme
  (https://github.com/academicpages/academicpages.github.io).
- **Why academicpages (over Hugo Blox):** native GitHub Pages build (no GitHub
  Actions config), the academic sections the user wanted (About, Publications,
  Talks, Portfolio, CV) exist out of the box, content is edited as simple
  Markdown files, and it is beginner-friendly to maintain.
- **Migration note:** user may move to Hugo Blox later. Content is Markdown in
  both, so a later migration is manual re-entry of text — acceptable given the
  small content volume.

## Hosting

- Repository name: **`ymanish.github.io`** (special repo name → served at the
  root domain `https://ymanish.github.io`).
- GitHub Pages builds Jekyll automatically from the default branch. No Actions
  workflow required.
- Online repo does NOT exist yet; it must be created during implementation
  (user has only initialized a local directory, currently empty).

## Site structure (navigation)

A lean set matched to actual content (intentionally smaller than the example
site the user liked):

1. **About (home)** — profile photo, name, title/tagline, the bio (below),
   research-interest tags, and contact links (email, LinkedIn, GitHub, Scholar).
2. **Publications** — the three papers below, with venue, year, DOI/links.
3. **Research / Projects** — research highlights and industry data-science work
   as short project entries (academicpages `_portfolio` collection).
4. **CV** — page that links to / embeds a downloadable PDF of the CV.
5. **Gallery** — interests (basketball, mountaineering, cycling, rock climbing).
   Built now as page structure with placeholders; user adds photos later.
6. **Contact** — folded into About (footer links); no separate page.

## Content

### Bio (About page)
Two short paragraphs based on the user's supplied text:

> My name is Manish Yadav. I am a postdoctoral scientist at the Physics of Life
> cluster, TU Dresden, in the Helmut Schiessel group. I am interested in
> chromatin physics — specifically how chromatin compaction regulates gene
> expression and epigenetic information.
>
> I completed my PhD in the same group, supervised by Helmut Schiessel, where I
> developed the first scalable, genome-wide framework for sequence-dependent
> nucleosome energetics and built stochastic models of nucleosome–protamine
> competition during spermiogenesis. Prior to my PhD I worked as a Data Scientist
> (Sigmoid Analytics, Flynava Technologies), solving forecasting, recommendation,
> and lead-scoring problems. I finished my BT-MT dual degree in Biological
> Sciences and Bioengineering at IIT Kanpur, where I worked with Dr. R.
> Sankararamakrishnan. Outside research I enjoy basketball, mountaineering, and
> cycling — some photos are on the Gallery page.

(Wording finalized; PhD supervisor = Helmut Schiessel, IIT Kanpur advisor = Dr.
R. Sankararamakrishnan, both confirmed by the user.)

### Research interests (tags)
Chromatin physics · Nucleosome energetics · Statistical mechanics · Polymer
physics · Stochastic processes · Physics-informed ML · Genomics

### Publications (from publication.bib)
1. Skoruppa\*, Yadav\*, van Heesch, Vreede, Schiessel. *Theoretical framework
   for calculating sequence-dependent physical properties of nucleosomes.* PRX
   Life, 2026. DOI: 10.1103/rh7r-ysrf. (\*equal contribution)
2. Yadav, Zuiddam, Schiessel. *The role of transcript regions and amino acid
   choice in nucleosome positioning.* NAR Genomics and Bioinformatics 5(3),
   2023. DOI: 10.1093/nargab/lqad080.
3. Chatterjee et al. *The CBP KIX domain regulates long-term memory and circadian
   activity.* BMC Biology 18(1), 2020. DOI: 10.1186/s12915-020-00886-1.

### Research / Projects entries
- Genome-wide framework for sequence-dependent nucleosome energetics (rigid
  base-pair DNA model; PRX Life).
- Stochastic models of nucleosome–protamine competition, validated against
  high-throughput sequencing.
- Coding-constraint effects on nucleosome positioning via ML (NAR GAB).
- Industry: demand forecasting, recommender systems, RL lead-scoring (Sigmoid);
  dynamic pricing intelligence (Flynava/Flydubai).

### Skills (About / CV)
- ML & Data Science: predictive modeling, forecasting, recommender systems, RL,
  neural nets, PINNs, MLOps, A/B testing, model monitoring.
- Programming & Computing: Python, C, R, SQL, PySpark, NumPy, Pandas,
  scikit-learn, TensorFlow, AWS EMR, Bash, Git, HPC, Singularity.
- Modeling & Theory: statistical mechanics, stochastic processes, Monte Carlo,
  Markov chains, biophysical modeling, genomics (NGS).

### Education
- PhD, Physics (Biophysics), TU Dresden, 2021–2026.
- B.Tech & M.Tech, Biological Sciences & Bioengineering, IIT Kanpur, 2013–2018.

### Awards / achievements
Best Poster Award (Intl. Conf. of Biological Physics, Seoul 2023); Sigmoid
"Above & Beyond" (2020) and "Three Cheers" (2019); Summer Innovation Award (IIT
Kanpur 2016); National Merit Scholarship (ESSA, 2013); JEE Advanced rank 2505 /
1.4M (2013).

## Assets

- **Profile photo:** `profile.jpg` from
  `/home/pol_schiessel/maya620d/Personal/manish-resume/resume/industry/profile.jpg`.
- **CV PDF:** `cv-manish-yadav.pdf` from
  `/home/pol_schiessel/maya620d/Personal/manish-resume/pdf/cv-manish-yadav.pdf`.
- **Gallery photos:** provided by user later (placeholders for now).

## Out of scope (YAGNI)

- Blog / news feed (academicpages supports it; not enabled now — can add later).
- Talks page (no talk data yet).
- Custom domain (use default `ymanish.github.io`).
- Collaborators / Media / Academic Service pages from the example site.
- Heavy theme restyling — use academicpages defaults, light personalization only.

## Success criteria

- Site builds on GitHub Pages and is reachable at `https://ymanish.github.io`.
- About, Publications, Research/Projects, CV, and Gallery pages render with the
  real content above.
- Contact links work; CV PDF downloads.
- User can add a new publication/project/photo by copying a Markdown file and
  editing text (documented in a short README).
