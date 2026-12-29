---
title: Obsidian
created: 2026-12-26, 14:59:51
modified: 2026-12-29, 16:56:40
tags:
  - doc
  - markdown
---

# Obsidian

[Obsidian](https://obsidian.md/) is a proprietary personal knowledge base and note-taking application that operates on Markdown files.

## Install

**Windows**

```powershell
winget install -e --id Obsidian.Obsidian
```

**Ubuntu**

Download and install the [installer](https://obsidian.md/download).

## Plugins

See [Obsidian community](https://community.obsidian.md/) for available plugins.

Installed plugins and their options can be found in `<vault>\.obsidian` in JSON files.

- [Advanced tables](https://github.com/tgrosinger/advanced-tables-obsidian) : easy table generation
- [Calender Plus](https://github.com/mattmaiorana/calendar-plus) : daily notes on a calendar
- [Clearing Unused Images](https://github.com/ozntel/oz-clear-unused-images-obsidian)
- [Image Converter](https://github.com/xryul/obsidian-image-converter) : manage, compress, and resize images inside Obsidian
- [Latex Suite](https://github.com/artisticat1/obsidian-latex-suite) : math formulae
- [Linter](https://github.com/platers/obsidian-linter) : automatic formatting
- [Outliner](https://github.com/vslinko/obsidian-outliner) : list formatting
- [Tag Wrangler](https://github.com/pjeby/tag-wrangler)
- [TODOseq](https://github.com/scross01/obsidian-todoseq) : task management
- [Zotlit](https://github.com/aidenlx/zotlit) : collaboration with [[zotero|Zotero]]

### Linter

- Lint on save
- Format tags in YAML
- Move tags to YAML
- Body tag operation: remove whole tag
- YAML time step
- Time step format: `YYYY-MM-DD, HH:mm:ss` to be compatible with Obsidian's date and time format.

### LaTeX suite

- Snippets: disabled
- Conceal: disabled

## Writing literature notes with Zotero

See [[zotero|Zotero]] setup

- Use Zotero for literature metadata and citations in Word and Google docs.
- Sync PDF files on Koofr or in the obsidian vault (using Zotmoov to move attachments there).
- Annotate the PDF files with Zotlit.
- Write literature notes with Zotlit.
