# PhD Research Vault

An Obsidian vault for managing research papers, notes, and staying up to date with the latest research — powered by Claude Code.

## Vault Structure

```
PhD/
├── Papers/         Paper notes (.md), flat structure, organized by tags
├── Assets/
│   ├── PDFs/       Paper PDF files
│   └── HTMLs/      Paper HTML files
├── Notes/          Personal research notes and ideas
├── Digests/        Multi-paper summaries from arXiv, conferences, etc.
├── News/           Industry news, blog posts, announcements
├── Config/         feeds.yaml — keywords, sources, conferences
├── Templates/      Obsidian templates for papers, digests, news
├── Dashboards/     Dataview-powered interactive pages
└── Backup/         Archived old files
```

## How to Use with Claude

### Add a paper
> "Download and summarize https://arxiv.org/abs/2002.05709"

Claude will:
1. Download PDF/HTML to `Assets/`
2. Read the paper
3. Create a note in `Papers/` using the template

### Search papers
> "Find all contrastive learning papers"
> "Which papers mention NT-Xent loss?"
> "List unread papers from 2024"

### Generate a digest
> "What are the latest arXiv papers on self-supervised learning?"
> "Check CVPR 2026 accepted papers on weather ML"

### Fetch news
> "What's new from DeepMind and Meta AI this week?"
> "Check latest ML news"

## Paper Note Format

Each paper note has YAML frontmatter:

```yaml
---
title: "Paper Title"
aliases: [ShortName]
citekey:                    # Reserved for Zotero integration
authors: [Author1, Author2]
year: 2024
venue: "NeurIPS"
arxiv: "2402.xxxxx"
url: "https://arxiv.org/abs/2402.xxxxx"
pdf: "[[Assets/PDFs/2402.xxxxx.pdf]]"
html: "[[Assets/HTMLs/2402.xxxxx.html]]"
tags:                       # Custom research topics
  - contrastive-learning
  - self-supervised
arxiv_categories:           # Official arXiv categories
  - cs.CV
  - cs.LG
keywords:                   # Specific technical terms
  - NT-Xent loss
  - data augmentation
status: unread              # unread → reading → done
rating:                     # 1-5 after reading
date_added: 2024-01-15
---
```

## Search System

Three layers of searchability:

| Layer | Purpose | Example |
|---|---|---|
| `tags` | Broad research topics | `contrastive-learning`, `weather-ml` |
| `arxiv_categories` | arXiv official classification | `cs.CV`, `cs.LG`, `physics.ao-ph` |
| `keywords` | Specific techniques/concepts | `NT-Xent loss`, `slot attention` |

- **Tags**: Use in Dataview queries and Obsidian tag search (`tag:#contrastive-learning`)
- **Keywords**: Found via Obsidian global search (fuzzy matching)
- **Dataview**: Automatic tables in `Dashboards/`

## Available Tags

```
contrastive-learning    self-supervised       object-centric
weather-ml              remote-sensing        vision
time-series             foundation-model      domain-adaptation
representation-learning
```

## arXiv Categories Tracked

```
cs.CV    cs.LG    cs.AI    stat.ML    eess.IV    physics.ao-ph
```

## Config

Edit `Config/feeds.yaml` to add/remove:
- arXiv categories
- Search keywords
- Blog/newsletter sources
- Conference lists

## Dashboards (requires Dataview plugin)

| Dashboard | Description |
|---|---|
| `Home.md` | Overview: recent papers, unread queue, latest digests/news |
| `all-papers.md` | Full paper list, grouped by year and venue |
| `by-topic.md` | Papers filtered by each research tag |
| `reading-queue.md` | Unread / reading / done with ratings |

## Prerequisites

- [Obsidian](https://obsidian.md/)
- [Dataview plugin](https://github.com/blacksmithgu/obsidian-dataview) — for Dashboards
- Claude Code — for paper management workflow

## Future Integrations

- **Zotero**: `citekey` field reserved in frontmatter
- **Obsidian CLI**: When officially available for free
