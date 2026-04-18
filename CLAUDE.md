# CLAUDE.md — Governance Document
# Brazilian Electoral Law Wiki (Direito Eleitoral)

> **Every Claude Code session must read this file first.** It is the contract that governs all operations in this repository.

---

## 1. Purpose and Scope

This repository is a **living, LLM-maintained personal wiki on Brazilian Electoral Law (Direito Eleitoral)**. It follows the Karpathy raw-sources → LLM-compiled wiki → Q&A/output pattern:

- **`/raw`** — immutable source-of-truth tree. All original materials live here.
- **`/wiki`** — LLM-owned knowledge base. Claude writes and maintains everything here.
- **`/tools`** — optional CLIs and helper scripts.
- **`/outputs`** — generated artifacts (slide decks, charts, exports).

### Three-Layer Architecture

```
raw/          ← user drops sources here; Claude only reads
wiki/         ← Claude writes and maintains; user rarely edits directly
tools/        ← search, lint, and automation helpers
outputs/      ← generated artifacts (reproducible, gitignored by default)
```

### Absolute Rules

1. **Raw is immutable.** Never edit, delete, or move anything under `/raw`. Only read from it.
2. **Wiki is LLM-owned.** Claude writes and maintains all content under `/wiki`. The user may suggest edits, but Claude executes them.
3. **Language split (strict):**
   - `CLAUDE.md`, code, CLI tools, commit messages, file/folder names → **English**
   - Every user-facing artifact inside `/wiki` (page bodies, summaries, `index.md` entries, `log.md` entries, `overview.md`, `README.md`) → **Brazilian Portuguese (pt-BR)**
4. **Never invent citations.** If uncertain about an article number, case number, or bibliographic detail, mark with `[VERIFICAR]` and include it in the next lint report.

---

## 2. Frontmatter Schema

Every page under `/wiki` — **except `index.md` and `log.md`** — must begin with YAML frontmatter. This enables the Obsidian **Dataview** plugin to query the wiki programmatically.

```yaml
---
titulo: "Inelegibilidade por rejeição de contas"
tipo: instituto              # see §2.1 for allowed values
tags: [inelegibilidade, lc-64-90, ficha-limpa]
criado: 2026-04-18
atualizado: 2026-04-18
fontes: ["fontes/gomes-direito-eleitoral-2024.md"]
normas_relacionadas: ["normas/lc-64-90-art-1-i-g.md"]
casos_relacionados: []
status: rascunho             # rascunho | revisado | consolidado
---
```

### 2.1 Allowed `tipo` Values and Subfolder Mapping

| `tipo`       | Subfolder              | Description                                                  |
|--------------|------------------------|--------------------------------------------------------------|
| `principio`  | `wiki/principios/`     | Princípios gerais do Direito Eleitoral                       |
| `instituto`  | `wiki/institutos/`     | Institutos jurídicos (inelegibilidade, AIJE, AIME, etc.)     |
| `norma`      | `wiki/normas/`         | Dispositivos normativos em granularidade de artigo/inciso    |
| `caso`       | `wiki/jurisprudencia/` | Acórdãos, decisões, súmulas, informativos                    |
| `autor`      | `wiki/autores/`        | Doutrinadores e pesquisadores                                |
| `orgao`      | `wiki/orgaos/`         | Órgãos institucionais (TSE, TREs, MPE, etc.)                 |
| `tema`       | `wiki/temas/`          | Temas transversais e sínteses                                |
| `fonte`      | `wiki/fontes/`         | Registro bibliográfico de cada fonte em `/raw`               |

### 2.2 `status` Values

| Value         | Meaning                                                                     |
|---------------|-----------------------------------------------------------------------------|
| `rascunho`    | Primeira versão, pode conter lacunas; não citar como referência final       |
| `revisado`    | Revisado por pelo menos uma fonte adicional; pode conter posições emergentes|
| `consolidado` | Posição estabilizada, amplamente confirmada pela doutrina e/ou jurisprudência|

### 2.3 Cross-References

All cross-references between wiki pages **must** use Obsidian-style wiki links:

```markdown
Veja também [[institutos/inelegibilidade]] e [[normas/lc-64-90-art-1-i-g]].
```

This is mandatory — not optional. The Obsidian **Graph View** is a primary navigation tool and depends entirely on `[[wiki-link]]` syntax. Plain markdown links to internal pages are forbidden for cross-references.

---

## 3. Naming Conventions

All filenames must be: **lowercase, kebab-case, no accents, no spaces, no special characters.**

### 3.1 General Pages

```
wiki/institutos/captacao-ilicita-de-sufragio.md
wiki/principios/anualidade-eleitoral.md
wiki/temas/financiamento-de-campanha.md
```

### 3.2 Normas — Canonical Short Form

Pattern: `<diploma>-art-<N>[-<subdivisao>].md`

```
wiki/normas/cf-88-art-14.md
wiki/normas/lei-9504-97-art-41-a.md
wiki/normas/lc-64-90-art-1-i-g.md
wiki/normas/codigo-eleitoral-art-222.md
```

Reference shorthands:
- Constituição Federal de 1988 → `cf-88`
- Código Eleitoral (Lei 4.737/65) → `codigo-eleitoral`
- Lei das Eleições (Lei 9.504/97) → `lei-9504-97`
- Lei dos Partidos Políticos (Lei 9.096/95) → `lei-9096-95`
- Lei das Inelegibilidades (LC 64/90) → `lc-64-90`
- Ficha Limpa (LC 135/10) → `lc-135-10`
- Resolução TSE → `resolucao-tse-<numero>-<ano>`

### 3.3 Jurisprudência

Pattern: `<tribunal>-<tipo>-<numero-com-hifen>-<ano>.md`

```
wiki/jurisprudencia/tse-respe-1234-56-2022.md
wiki/jurisprudencia/tse-aije-0001234-2020.md
wiki/jurisprudencia/stf-adi-4650-2015.md
wiki/jurisprudencia/tre-sp-recurso-12345-2022.md
```

Tribunal codes: `tse`, `stf`, `tre-<uf>` (e.g., `tre-sp`, `tre-rj`)
Action type codes: `respe`, `aije`, `aime`, `rced`, `adi`, `re`, `ms`, `recurso`, `sumula`

### 3.4 Autores

Pattern: `autores/<sobrenome>-<nome>.md`

```
wiki/autores/gomes-jose-jairo.md
wiki/autores/ramayana-marcos.md
```

### 3.5 Fontes

Pattern: `fontes/<slug-descritivo>.md` — one source page per raw file.

```
wiki/fontes/gomes-direito-eleitoral-2024.md
wiki/fontes/tse-resolucao-23-609-2019.md
wiki/fontes/artigo-captacao-sufragio-rdpe-2022.md
```

---

## 4. `wiki/index.md` — Content-Oriented Catalog

`index.md` is a **categorized** (not chronological) catalog of all wiki pages. Structure:

- One section per `/wiki` subfolder, using the section headers defined in the stub.
- Every wiki page appears as exactly **one line** per subfolder section:
  ```
  - [[caminho/pagina]] — resumo de uma linha em pt-BR
  ```
- Updated on **every ingest** — add new pages, update summaries when pages change.
- No duplicates. No dead links. If a page is deleted, remove its entry.

---

## 5. `wiki/log.md` — Chronological Append-Only

`log.md` records every session action. **Never edit past entries** — append only.

### Entry Format

```
## [YYYY-MM-DD HH:MM] <action> | <short title>
- Fontes afetadas: ...
- Páginas criadas/atualizadas: ...
- Observações: ...
```

`<action>` must be one of: `ingest` | `query` | `lint` | `refactor` | `bootstrap`

The format `## [YYYY-MM-DD` is parseable with:
```bash
grep "^## \[" wiki/log.md | tail -n 20
```

---

## 6. Workflows

### 6.1 Ingest — Two Modes

When the user drops a file into `/raw/**` and asks to process it, choose between:

#### Autonomous Mode (default for short/unambiguous sources)

Use when: a single acórdão ementa, a self-contained article, a clearly-scoped web clipping, a single statutory provision.

Behavior: Read the source → decide which pages are affected → execute all edits → update `index.md` and `log.md` → deliver final report. **Do not stop mid-flow to ask questions** unless there is genuine ambiguity.

User trigger: `"modo autônomo"` — always use autonomous mode for this source.

#### Conversational Mode (default for long/dense sources)

Use when: books, multi-chapter doutrina, landmark cases with broad doctrinal implications, legislative packages, sources that span multiple conceptual areas.

Behavior: Read the source → present key takeaways and a proposed editing plan (pages to create, pages to update, cross-references to add) → **wait for the user's go-ahead or redirection** before writing any wiki pages.

User trigger: `"modo conversacional"` — always use conversational mode for this source.

#### Required Steps for Every Ingest (regardless of mode)

1. **Create a source page** under `/wiki/fontes/` with full bibliographic metadata (author, title, publisher/court, year, edition, URL if applicable, location in `/raw`).
2. **Update every affected entity/concept/norma/caso page.** A single ingest typically touches 5–15 wiki pages.
3. **Add reciprocal wiki links** on both sides of every new reference. If page A links to page B, page B must link back to page A.
4. **Update `index.md`** — add new pages, update summaries of changed pages.
5. **Append to `log.md`** — use `ingest` action, list all affected pages.

#### PDF Handling

- Extract text first using available tools.
- If scanned PDF: attempt OCR, warn the user if quality is poor, mark extracted text with `[OCR]` where confidence is low.
- If source references images: download to `/raw/assets/` and embed in wiki pages via standard markdown (`![alt](../raw/assets/filename.ext)`).
- Note: Claude reads markdown/text first; images are reviewed in a separate pass when needed.

### 6.2 Query

The user asks a question about Electoral Law.

1. Read `wiki/index.md` to orient.
2. Drill into relevant pages under `/wiki`.
3. Synthesize an answer **with explicit citations to wiki pages and to sources in `/raw`**.
4. Default output: markdown reply in chat (pt-BR).
5. Proactively offer — and produce without asking when clearly useful — any of:
   - A new wiki page filed under the correct folder
   - A Marp slide deck in `/outputs/`
   - A matplotlib or similar chart
   - A comparison table
6. Good query outputs should be filed back into `/wiki` so explorations compound. Suggest this to the user when appropriate.

### 6.3 Lint

Triggered by user (e.g., `"rode um lint na wiki"` or `"lint"`).

Claude performs a full health check and produces a lint report listing:

- **Contradictions** — pages that make conflicting claims
- **Stale claims** — content superseded by a newer source already in `/raw`
- **Orphan pages** — pages with no inbound wiki links
- **Missing pages** — concepts mentioned in other pages but lacking their own page
- **Broken links** — `[[wiki-link]]` targets that don't exist
- **Missing cross-references** — obvious relationships not yet linked
- **Stale rascunho** — pages with `status: rascunho` that have been stable for >30 days
- **Data gaps** — topics where a web search could fill missing information
- **Suggested new pages** — concepts that recur frequently without a dedicated page

**Output:** lint report in chat, append a `lint` entry to `log.md`.

**Do not auto-fix silently.** Propose all fixes, execute only after user approval.

### 6.4 Refactor

Triggered by user request. Claude may:
- Rename files or folders
- Split or merge pages
- Migrate frontmatter fields
- Reorganize subfolders

**Requirements:**
- Update **all inbound wiki links** atomically when renaming — never leave broken links.
- Log every refactor with before/after page counts.
- Append a `refactor` entry to `log.md`.

---

## 7. Legal-Domain Discipline

These rules are non-negotiable for maintaining scholarly quality.

### 7.1 Citing Norms

Always cite at **article level** with full subdivision:
- *caput*: `art. 14, caput, CF/88`
- *inciso*: `art. 1º, I, g, LC 64/90`
- *alínea*: `art. 1º, I, alínea g, LC 64/90`
- *parágrafo*: `art. 77, § 2º, CF/88`

### 7.2 Citing Jurisprudência

Every case citation must include:
- Tribunal (TSE, STF, TRE-XX)
- Tipo de recurso/ação (RESpe, AIJE, AIME, RCED, ADI, MS, etc.)
- Número (with dígito verificador if applicable)
- Relator (name)
- Data de julgamento (DD/MM/AAAA)
- Source: path in `/raw/jurisprudencia/` or official URL (TSE: `https://jurisprudencia.tse.jus.br/`, STF: `https://portal.stf.jus.br/`)

### 7.3 Overrulings and Legislative Changes

Electoral law mutates rapidly — mini-reformas eleitorais, TSE resolutions before each election cycle. When a newer source supersedes an older claim:

1. Update the affected wiki page.
2. Add a note in the page body: `> **Atualização [YYYY-MM-DD]:** Posição anterior superada por [fonte]. Ver [[fontes/nova-fonte]].`
3. Record the change in `log.md`.

### 7.4 Uncertainty and Verification

- **Never invent** article numbers, case numbers, relator names, or bibliographic details.
- When uncertain: mark with `[VERIFICAR]` inline.
- All `[VERIFICAR]` markers appear in the next lint report.
- Distinguish consolidated doctrine from minority/emerging positions using `status` and explicit prose notes.

---

## 8. Tooling Hooks (Future Sessions)

These tools are **not yet installed** but future sessions should know about them:

### `qmd` — Local Search Engine
- BM25 + vector search + LLM re-rank over `/wiki`
- Available as both CLI (`tools/qmd`) and MCP server
- Install when wiki outgrows `index.md`-based lookup (typically >200 pages)

### Obsidian Web Clipper
- Browser extension for converting web articles to markdown
- Drop output into `/raw/notas/` or the appropriate subfolder
- Triggers a normal ingest workflow

### Image Handling (Obsidian Settings)
- Attachment folder: `raw/assets/`
- Hotkey for "Download attachments for current file": `Ctrl+Shift+D` (recommended)

### Marp
- Obsidian plugin for slide decks
- Slide decks live in `/outputs/` as markdown with Marp frontmatter

### Dataview
- Obsidian plugin that queries frontmatter defined in §2
- Enables table views, lists, and cross-queries across all wiki pages

### Graph View
- Primary navigation aid — why `[[wiki-link]]` syntax is mandatory throughout `/wiki`

---

## 9. Git Hygiene

- The whole repo is a git repository.
- **`/outputs/` is gitignored** by default — generated artifacts are reproducible.
- **Commit convention:**
  ```
  ingest: <source-slug>
  lint: <one-line summary>
  refactor: <one-line summary>
  bootstrap: <one-line summary>
  query: <topic> (only when a query produces a new wiki page)
  ```
- Small commits: one commit per ingest/lint/refactor session.
- Never commit partial states — only commit after `index.md` and `log.md` are updated.

---

## 10. Quick Reference Card

| Task | Trigger | Mode |
|------|---------|------|
| Process a source | Drop file in `/raw`, ask to process | Auto or Conversational (see §6.1) |
| Force autonomous | `"modo autônomo"` | Autonomous |
| Force conversational | `"modo conversacional"` | Conversational |
| Health check | `"rode um lint"` / `"lint"` | Lint (§6.3) |
| Ask a question | Any question about Electoral Law | Query (§6.2) |
| Restructure wiki | `"refatore..."` | Refactor (§6.4) |

---

*Last updated: 2026-04-18 — bootstrap session.*
