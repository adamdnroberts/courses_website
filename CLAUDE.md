# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Multi-course Quarto website for political science courses. Each course lives in its own subfolder with sidebar navigation. Published to Quarto Pub at `adamdnroberts.quarto.pub`.

## Build Commands

- **Preview site locally:** `quarto preview`
- **Render full site:** `quarto render`
- **Render a single page:** `quarto render <file>.qmd`
- **Publish to Quarto Pub:** `quarto publish quarto-pub`

## Architecture

The site uses a **navbar + multi-sidebar** pattern defined in `_quarto.yml`:
- `website.navbar` — top-level nav linking to each course
- `website.sidebar` — list of sidebar configs, one per course, keyed by `id`

### Key directories
- `<course_folder>/` — one per course, each with an `index.qmd` and content pages
- `_documents/` — syllabus PDFs and LaTeX source files (not rendered by Quarto)
- `_site/` — generated output (gitignored, do not edit)
- `.quarto/_freeze/` — cached R execution results

### Current courses
- `intro_quant_analysis/` — R basics, data analysis, hypothesis testing; has `.rdata` files co-located with the `.qmd` pages that use them
- `elections_accountability/` — weekly reading pages (`week01.qmd`–`week12.qmd`) linked from the course index
- `intro_comparative_politics/` — landing page only

## Conventions

- **Naming:** all files and folders use snake_case
- **R code chunks:** Quarto syntax `` ```{r} `` with `#|` YAML-style chunk options
- **Editor:** `visual` mode set in `_quarto.yml` (RStudio visual editor)
- **Hardcoded paths:** some `.qmd` files have instructor-specific local paths in `knitr::opts_knit$set(root.dir = ...)` and `load()` calls — don't change these without checking with the instructor

## Adding a New Course

1. Create `<course_name>/index.qmd` with course landing page content
2. Add a navbar entry under `website.navbar.left` in `_quarto.yml`
3. Add a sidebar entry under `website.sidebar` in `_quarto.yml` with a matching `id`
4. Add a link to the course on the root `index.qmd`

## Gotchas

- **Stale freeze cache after renames:** if you rename `.qmd` files or data files, delete the old entries in `.quarto/_freeze/` and any `*_files/` directories next to the `.qmd`. Quarto caches execution results keyed by the old filename and will error on `readdir` if the cached path no longer exists.
- **`hypothesis_testing_workshop.qmd`** has `execute: eval: false` in its front matter because it loads a data file (`dog-Oct.rdata`) from a hardcoded local path that won't exist on other machines.
