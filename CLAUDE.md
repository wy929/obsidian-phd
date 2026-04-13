# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

An Obsidian vault for PhD research — paper management, reading notes, and research news tracking. No build steps, tests, or linting.

## Vault Structure

- **Papers/** — One .md per paper, flat structure, organized by frontmatter tags/keywords
- **Assets/PDFs/** — Paper PDF files
- **Assets/HTMLs/** — Paper HTML files
- **Notes/** — Personal research notes and ideas
- **Digests/** — Multi-paper summaries (arXiv, conferences, etc.)
- **News/** — Industry news, blog posts
- **Config/feeds.yaml** — Keywords, sources, conferences configuration
- **Templates/** — Obsidian templates (paper, digest, news)
- **Dashboards/** — Dataview query pages

## Core Workflows

### Adding a paper
1. Download PDF to `Assets/PDFs/{arxiv_id}.pdf` and/or HTML to `Assets/HTMLs/{arxiv_id}.html`
2. Read the paper content
3. Create `Papers/{arxiv_id}.md` using `Templates/paper.md` format
4. Fill all frontmatter fields including tags, arxiv_categories, keywords
5. Write Summary, Method, Key Results, Relevance sections

### Generating a digest
1. Read `Config/feeds.yaml` for keywords, sources, and categories
2. Search via WebSearch/WebFetch
3. Write to `Digests/{date}-{topic}.md` using `Templates/digest.md` format

### Fetching news
1. Read `Config/feeds.yaml` for blog/newsletter sources
2. Fetch via WebSearch/WebFetch
3. Write to `News/{date}-{source}-{topic}.md` using `Templates/news.md` format

## Conventions

- File names: arXiv ID (e.g., `2002.05709.md`) or `author-year-keyword.md`
- Obsidian wikilinks: `[[filename]]`
- All config, templates, and system files in English
- User notes may be in Chinese or English
- `citekey` field in frontmatter is reserved for future Zotero integration
- `status` field: `unread` → `reading` → `done`
- `rating` field: 1-5, set after reading
- All paper notes must be written in English
- Math formulas use LaTeX: inline `$...$`, display `$$...$$`

## Tags (custom research topics)

contrastive-learning, self-supervised, object-centric, weather-ml, remote-sensing, vision, time-series, foundation-model, domain-adaptation, representation-learning

## arXiv Categories

cs.CV, cs.LG, cs.AI, stat.ML, eess.IV, physics.ao-ph

## Remote HPC Access

- **Host alias**: `gara` (configured in SSH config)
- **User**: wenbo.yu@enpc.fr
- **Home**: `/profils_cerea/wenbo.yu`
- **Projects**:
  - `cl_nathan`: `/cerea_raid/users/wenbo.yu/Documents/Github/cl_nathan` — Contrastive learning project (6 experiment stages, src/, tests/, report/)
- **Usage**: Access via `ssh gara "command"` from Mac Claude Code
