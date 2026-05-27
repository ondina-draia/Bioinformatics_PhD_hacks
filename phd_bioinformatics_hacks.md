# PhD Bioinformatics Hacks 🧬

> A living collection of tools, workflows, and tips for surviving and thriving in a bioinformatics PhD.

---

## Table of Contents

1. [Literature Management](#literature-management)
2. [Note-Taking & Knowledge Base](#note-taking--knowledge-base)
3. [Writing & Reading Papers](#writing--reading-papers)
4. [Coding & Reproducibility](#coding--reproducibility)
5. [Data & Pipeline Management](#data--pipeline-management)
6. [Productivity & Mental Health](#productivity--mental-health)
7. [Quick Reference Cheatsheets](#quick-reference-cheatsheets)

---

## Literature Management

### Research Rabbit — *Your literature discovery engine*
> [researchrabbit.ai](https://www.researchrabbit.ai/)

- **Why it beats Google Scholar**: builds interactive citation networks — see what a paper cites AND what cites it, visually.
- **Workflow**:
  1. Seed with 2–3 key papers in your topic.
  2. Use *"Similar Work"* to discover adjacent literature automatically.
  3. Sync collections directly with **Zotero** (native integration) or export to **Mendeley** via `.bib`.
  4. Set up **email alerts** on a collection to get notified when new related papers appear.
- **Pro tip**: Create one collection per thesis chapter. Research Rabbit will surface different neighbour papers for each context.

### Mendeley — *Preferred reference manager*
- **Browser Web Importer** saves papers + metadata in one click.
- Built-in **PDF reader** with highlights and sticky notes synced across devices.
- **Cite-O-Matic** Word plugin for in-text citations and bibliography formatting (APA, Vancouver, custom CSL, etc.).
- Organise with folders (one per chapter) + tags: `#to-read`, `#reading`, `#done`, `#cite-in-ch1`.
- Export `.bib` for LaTeX/Quarto/Pandoc via *File → Export* or the desktop app.
- **Pro tip**: use the *Suggest Articles* feed — Mendeley recommends papers based on your library.

### Zotero
- Use the **browser connector** to save papers in one click.
- Tag papers with status: `#to-read`, `#reading`, `#done`, `#cite-in-ch1`, etc.
- Store PDFs locally or with WebDAV (e.g., Proton Drive).
- Use **Better BibTeX** plugin → auto-exports a `.bib` file for LaTeX/Quarto/Pandoc.

---

## Note-Taking & Knowledge Base

### Obsidian — *Your second brain for research*
> [obsidian.md](https://obsidian.md/)

- **Why**: local-first Markdown notes with bidirectional linking — build a personal knowledge graph of your field.
- **Recommended vault structure**:
```
PhD_vault/
├── 00_Inbox/          # Quick captures, to be sorted
├── 01_Literature/     # One note per paper (use Zotero integration)
├── 02_Concepts/       # Key biological/computational concepts
├── 03_Projects/       # One folder per thesis chapter/project
├── 04_Lab_Notes/      # Daily notes (use the Daily Notes plugin)
├── 05_Writing/        # Thesis drafts, figure captions
└── 99_Templates/      # Note templates
```
- **Essential plugins**:
  - **Dataview** — query your notes like a database (e.g., list all papers tagged `#to-read`)
  - **Zotero Integration** — pull paper metadata + PDF annotations directly into Obsidian (Mendeley users: export `.bib` and use the Citations plugin)
  - **Templater** — dynamic templates with dates, prompts
  - **Canvas** — visual mind-mapping for thesis chapter planning
  - **Git** — auto-commit your vault to a private GitHub repo (backup + version history)

- **Paper note template** (save in `99_Templates/`):
```markdown
---
title: "{{title}}"
authors: {{authors}}
year: {{year}}
doi: {{doi}}
tags: [literature, {{topic}}]
status: to-read
---

## Summary

## Methods (relevant to my work)

## Key Results

## Critique / Limitations

## How I will cite this
```

- **Pro tip**: Link concept notes to paper notes with `[[wikilinks]]`. Over time, the graph view shows the architecture of your own understanding.

---

## Writing & Reading Papers

### SciSpace — *AI co-pilot for reading dense papers*
> [scispace.com](https://scispace.com/)

- **Best use cases**:
  - Upload a methods-heavy paper → ask *"explain this equation"* or *"what statistical test did they use and why?"*
  - Use the **literature review** feature to ask a research question and get a structured summary across many papers.
  - Extract tables and figures with AI explanation.
  - **Citation search**: find papers that support a specific claim you want to make.
- **Workflow with Obsidian**:
  1. Read/annotate in SciSpace.
  2. Copy key insights into your Obsidian paper note.
  3. Tag + link to relevant concept notes.

### Writing tips
- Write **results before discussion** — anchor interpretation in what you actually found.
- Use [Writefull](https://writefull.com/) for academic language suggestions in LaTeX / Word.
- Structure each paragraph: **claim → evidence → interpretation → link-forward**.

---

## Coding & Reproducibility

### Notebooks
- Use **Jupyter notebooks** for exploration; refactor reusable logic into `.py` modules.
- Always pin dependencies:
```bash
pip freeze > requirements.txt
# or
conda env export > environment.yml
```
- Add a **header cell** to every notebook:
```python
# Project: <name>
# Author: <you>
# Date: YYYY-MM-DD
# Description: <one sentence>
# Input: <file(s)>
# Output: <file(s)>
```

### Git discipline
```bash
# Commit after every meaningful unit of work
git add -p                   # stage hunks interactively
git commit -m "feat: add UniProt enrichment via mygene"

# Branch per experiment
git checkout -b exp/biogrid-v2-filter
```
- Keep raw data in `data/raw/` — **never commit it** (add to `.gitignore`).
- Commit processed outputs only if small; otherwise use DVC or just document paths.

### Project structure (cookiecutter-style)
```
project/
├── data/
│   ├── raw/          # immutable source files
│   └── processed/    # generated, reproducible
├── notebooks/        # exploratory analysis
├── src/              # importable modules
├── results/
│   ├── figures/
│   └── tables/
├── docs/
├── environment.yml
├── README.md
└── .gitignore
```

---

## Data & Pipeline Management

- **Snakemake / Nextflow**: use for multi-step bioinformatics pipelines (alignment, variant calling, etc.).
- **pandas best practices**:
  - `.copy()` after every filter to avoid `SettingWithCopyWarning`.
  - Assert shapes/null rates after every merge: `assert df.shape[0] > 0`.
  - Use `dtype=str` when loading IDs to avoid silent int-casting.
- **UniProt / mygene tips**:
  - Prefer Swiss-Prot (reviewed) accessions — always filter `reviewed=true`.
  - Use `mygene.querymany()` in batch (1000s at once) to avoid rate limits.

---

## Productivity & Mental Health

- **Time-box**: 90-min deep work blocks (Pomodoro variant). Use [Pomofocus](https://pomofocus.io/).
- **Weekly review**: every Friday, 20 min — update Obsidian tasks, commit notebooks, backup data.
- **Thesis progress tracking**: keep a simple `progress.md` in your repo root with a table of chapter status.
- **Vent file**: keep a private `frustrations.md` — externalising blockers prevents rumination.
- **Celebrate small wins**: a passing unit test is worth noting. Science is slow; small momentum matters.

---

## Quick Reference Cheatsheets

### Useful Python one-liners for bioinformatics

```python
# Check null rates
df.isnull().mean().sort_values(ascending=False)

# Deduplicate on canonical (alphabetical) gene pair
df['pair_key'] = df.apply(lambda r: tuple(sorted([r.ligand, r.receptor])), axis=1)
df = df.drop_duplicates('pair_key')

# mygene batch UniProt lookup
import mygene; mg = mygene.MyGeneInfo()
results = mg.querymany(gene_list, scopes='symbol', fields='uniprot', species='mouse')

# Quick figure save
fig.savefig('results/figures/fig01_name.svg', bbox_inches='tight', dpi=300)
```

### Keyboard shortcuts worth learning
| Tool | Shortcut | Action |
|------|----------|--------|
| Obsidian | `Ctrl+O` | Quick open note |
| Obsidian | `Ctrl+Shift+F` | Search vault |
| Obsidian | `[[` | Insert wikilink |
| JupyterLab | `Ctrl+Shift+C` | Command palette |
| VS Code | `Ctrl+Shift+P` | Command palette |
| Zotero | `Ctrl+Shift+C` | Copy citation |

---

*Maintained by: Ondina | PhD Bioinformatics*  
*Last updated: May 2026*
