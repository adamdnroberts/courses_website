# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Quarto website** that hosts materials for multiple courses. Each course lives in its own subfolder with its own sidebar navigation. The site is published to Quarto Pub at `adamdnroberts.quarto.pub`.

## Build Commands

- **Preview site locally:** `quarto preview`
- **Render full site:** `quarto render`
- **Render a single page:** `quarto render <file>.qmd`
- **Publish to Quarto Pub:** `quarto publish quarto-pub`

## Architecture

- `_quarto.yml` — Site configuration: navbar for course switching, per-course sidebars, theme (cosmo + brand), and format settings
- `_publish.yml` — Quarto Pub deployment config
- `_site/` — Generated output directory (do not edit directly)
- `.quarto/_freeze/` — Cached R execution results so pages don't need to re-run R code on every render
- `_documents/` — Syllabus PDFs and LaTeX source files
- `styles.css` — Custom CSS overrides
- `index.qmd` — Site-wide landing page with links to each course
- `about.qmd` — About page

### Multi-Course Structure

Each course has its own folder with an `index.qmd` landing page and content `.qmd` files. Sidebar navigation for each course is defined in `_quarto.yml` under `website.sidebar` as a list of sidebar configs keyed by `id`. The top-level navbar (`website.navbar`) links to each course.

### Courses

#### `intro_quant_analysis/` — Intro to Quantitative Analysis
- `index.qmd` — Course landing page
- `basics_summary.qmd` — Section overview for R basics
- `intro_to_r_basic_functions.qmd` — R fundamentals: calculator, variables, vectors
- `intro_to_r_working_with_data.qmd` — Loading and exploring datasets in R
- `hypothesis_testing_workshop.qmd` — Hypothesis testing exercises (uses `tidyverse`)
- `pew_jan_15.rdata`, `euro_ir_data.rdata` — R datasets used by workshop/lecture files

Sidebar sections for "Data Literacy", "Linear Regression", and "Multiple Regression" exist in the nav but have no content pages yet.

#### `elections_accountability/` — Elections & Accountability
- `index.qmd` — Course landing page with linked weekly schedule
- `week01.qmd` through `week12.qmd` — Weekly reading pages

#### `intro_comparative_politics/` — Intro to Comparative Politics
- `index.qmd` — Course landing page

## Key Conventions

- All file and folder names use snake_case
- R code chunks use Quarto syntax: ` ```{r} ` with optional `#|` YAML-style chunk options (e.g., `#| label: prob1b`)
- The editor mode is set to `visual` in `_quarto.yml` (RStudio visual editor)
- Some .qmd files have hardcoded local file paths (e.g., `C:/Users/adamd/...`) in `knitr::opts_knit$set(root.dir = ...)` and `load()` calls — these are instructor-specific
- The project uses an RStudio `.Rproj` file for IDE integration
- When adding a new course, create a folder, add its sidebar config to `_quarto.yml`, and add a navbar entry
