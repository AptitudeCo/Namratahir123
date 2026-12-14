# English Course

A small static site: plain HTML, no build step, no external dependencies — every page opens from disk, offline.

**Full Windows path:** `C:\Users\Ahmed\Downloads\Hermes\Git_REPOS\Namratahir123\`
**Repository:** `github.com/AptitudeCo/Namratahir123` — public, published via GitHub Pages.
**Live site:** `https://aptitudeco.github.io/Namratahir123/`

The repository is named `Namratahir123` and the site it serves is the English Course. The repo name is the owner's handle; the site inside it is the course. Nothing in the pages depends on the name — every link is relative, so the site works under any path, on disk, or over HTTP.

## The rule

One rule, four parts:

- **The root holds HTML pages only** (plus this README and the dotfiles).
- **`index.html` is the index** — it lists the pages.
- **Every page links home.** A level page links back to `index.html`; a section page links back to its level page *and* to `index.html`.
- **Every page is reachable from `index.html` in at most two hops.** No orphans, no dead ends.

The site is three tiers deep and completely flat on disk — 16 files, no subfolders, no assets, no CSS, no JavaScript, no external URLs. All 41 hyperlinks are relative, so the whole thing works over `file://` as well as over HTTP.

## Pages

| Page | What it is | Links to |
|---|---|---|
| [index.html](index.html) | **The index** — "Choose your level". | The 4 level pages |
| [Beginner.html](Beginner.html) | Beginner level | `index.html` + 2 sections |
| [Elementary.html](Elementary.html) | Elementary level | `index.html` + 3 sections |
| [Intermediate.html](Intermediate.html) | Intermediate level | `index.html` + 3 sections |
| [Advanced.html](Advanced.html) | Advanced level | `index.html` + 3 sections |
| [beg-vid.html](beg-vid.html) | Beginner — Videos | `Beginner.html`, `index.html` |
| [beg-test.html](beg-test.html) | Beginner — Test | `Beginner.html`, `index.html` |
| [elem-vid.html](elem-vid.html) | Elementary — Videos | `Elementary.html`, `index.html` |
| [elem-vocab.html](elem-vocab.html) | Elementary — Vocabulary | `Elementary.html`, `index.html` |
| [elem-test.html](elem-test.html) | Elementary — Test | `Elementary.html`, `index.html` |
| [int-vid.html](int-vid.html) | Intermediate — Videos | `Intermediate.html`, `index.html` |
| [int-vocab.html](int-vocab.html) | Intermediate — Vocabulary | `Intermediate.html`, `index.html` |
| [int-test.html](int-test.html) | Intermediate — Test | `Intermediate.html`, `index.html` |
| [adv-vid.html](adv-vid.html) | Advanced — Videos | `Advanced.html`, `index.html` |
| [adv-grammar.html](adv-grammar.html) | Advanced — Grammar | `Advanced.html`, `index.html` |
| [adv-test.html](adv-test.html) | Advanced — Test | `Advanced.html`, `index.html` |

## Naming

Two tiers, two conventions — the shape of the site tells you which is which:

| Tier | Pattern | Examples |
|---|---|---|
| Level pages | PascalCase | `Beginner.html`, `Elementary.html`, `Intermediate.html`, `Advanced.html` |
| Section pages | level-prefixed kebab-case | `beg-vid.html`, `elem-vocab.html`, `int-test.html`, `adv-grammar.html` |

Prefixes: `beg-` · `elem-` · `int-` · `adv-`. Suffixes: `-vid` · `-vocab` · `-grammar` · `-test`.

## The section matrix — and its one asymmetry

| Level | Videos | Vocabulary | Grammar | Test |
|---|:---:|:---:|:---:|:---:|
| Beginner | ✅ | — | — | ✅ |
| Elementary | ✅ | ✅ | — | ✅ |
| Intermediate | ✅ | ✅ | — | ✅ |
| Advanced | ✅ | — | ✅ | ✅ |

1. **Advanced trades Vocabulary for Grammar.** It is the only level with a standalone grammar page; Elementary and Intermediate fold grammar into their video descriptions instead. Beginner is the only level with two sections.
2. **`Advanced.html` was once spelled without the `d`.** It was renamed on 2026-09-14, with all four inbound `href`s updated in the same commit. Every level page's filename now matches its display name exactly — `Beginner.html` → "Beginner", `Elementary.html` → "Elementary", `Intermediate.html` → "Intermediate", `Advanced.html` → "Advanced".

## Current state

The **navigation is complete and verified**: 41 links, 0 dead, 0 orphans, every page reachable from `index.html` within two hops.

The **content is not** — every section page is currently a one-paragraph placeholder. The structure is the skeleton; the lessons, word lists and tests are the work still to be done.

## Notes for GitHub Pages

- The landing page must be lowercase `index.html` — GitHub Pages matches it case-sensitively and will not pick up `Index.html`. It was renamed on 2026-09-14 (capital → lowercase) with all 15 inbound `href`s updated to match.
- Publish from **branch `main`, source `/`** (root).
- No `.nojekyll` file is needed — there is no Jekyll-specific syntax in these pages, so Jekyll passes them through untouched.
