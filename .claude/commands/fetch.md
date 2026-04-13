Fetch an academic paper and create an Obsidian note for it.

Input: $ARGUMENTS (an arXiv ID like "2405.14527", or a full URL like "https://arxiv.org/abs/2405.14527")

## Steps

### 1. Parse the input
Extract the arXiv ID from the input. If a full URL is given, extract the ID from it (e.g., `https://arxiv.org/abs/2405.14527` → `2405.14527`).

### 2. Check if paper already exists
Check if `Papers/{arxiv_id}.md` already exists. If so, warn the user and ask before overwriting.
Check if `Assets/PDFs/{arxiv_id}.pdf` already exists — skip download if so.

### 3. Fetch metadata from arXiv API
Use WebFetch to get `https://export.arxiv.org/api/query?id_list={arxiv_id}`.
Extract from the Atom XML response:
- **title** (clean up whitespace/newlines)
- **authors** (list of names)
- **abstract** (summary)
- **published** year
- **primary_category** and all **categories**
- **links** (PDF link)

### 4. Download the PDF
Run:
```bash
curl -sL -o "Assets/PDFs/{arxiv_id}.pdf" "https://arxiv.org/pdf/{arxiv_id}.pdf"
```
Verify file size > 10KB. If download fails, report error but continue with note creation.

### 5. Download the HTML (optional, best-effort)
Run:
```bash
curl -sL -o "Assets/HTMLs/{arxiv_id}.html" "https://ar5iv.labs.arxiv.org/html/{arxiv_id}"
```
If it fails or file is too small (< 1KB), delete the file and skip. Not all papers have ar5iv versions.

### 6. Assign tags
Read `Config/feeds.yaml` to get the available tags and keywords list.
Based on the paper's abstract and categories, assign 1-3 tags from the existing tag list:
`contrastive-learning, self-supervised, object-centric, weather-ml, remote-sensing, vision, time-series, foundation-model, domain-adaptation, representation-learning`

Only use tags that genuinely match the paper's topic. Do NOT invent new tags.

### 7. Create the paper note
Create `Papers/{arxiv_id}.md` with this exact structure:

```
---
title: "{title}"
aliases: [{short_alias — typically the model/method name}]
citekey:
authors: [{author1}, {author2}, ...]
year: {year}
venue: ""
arxiv: "{arxiv_id}"
url: "https://arxiv.org/abs/{arxiv_id}"
pdf: "[[Assets/PDFs/{arxiv_id}.pdf]]"
html: "[[Assets/HTMLs/{arxiv_id}.html]]"
tags:
  - {tag1}
  - {tag2}
arxiv_categories:
  - {primary_category}
  - {other categories...}
keywords:
  - {3-5 specific technical keywords extracted from the abstract}
status: unread
rating:
date_added: {today YYYY-MM-DD}
---

## Summary

{2-3 sentence summary based on the abstract. Capture the core contribution.}

## Method


## Key Results


## Relevance


## Related Papers

```

Leave Method, Key Results, Relevance, and Related Papers empty — those are filled by `/read`.

### 8. Report result
Print:
- Paper title and authors
- Files created (PDF path, HTML path if any, note path)
- Tags assigned
- Suggest: "Run `/read {arxiv_id}` to fill in detailed sections."

## Rules
- All note content MUST be in English.
- Use only existing tags from Config/feeds.yaml.
- Use Obsidian wikilinks `[[...]]` for internal references.
- Dates in YYYY-MM-DD format.
- If the arxiv API returns an error or paper not found, report clearly and stop.
