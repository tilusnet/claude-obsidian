---
type: meta
title: "Lint Report 2026-05-29"
created: 2026-05-29
updated: 2026-05-29
tags:
  - meta
  - lint
status: developing
---

# Lint Report: 2026-05-29

## Summary

- Pages scanned: 16 (12 concepts, 3 entities, 1 source)
- Issues found: 5 categories
- Auto-fixable: 2 (filename alias, `_index.md` stubs)
- Needs review: 3 (frontmatter gaps, missing researcher pages, missing overview)

---

## 🔴 ERROR — Dead Link / Filename Mismatch

**All 7 links to `[[LLM Core Foundational Papers]]` are dead.**

The source page was saved as `LLM-Core-Papers-2026-05-29.md` but is linked everywhere as `[[LLM Core Foundational Papers]]`. Obsidian resolves wikilinks by filename, not by the `title:` frontmatter field, so every link in the vault (index, hot, log, all concept pages) is currently broken.

Affected pages: `wiki/index.md`, `wiki/hot.md`, `wiki/log.md`, `wiki/sources/LLM-Core-Papers-2026-05-29.md` (self-reference), plus all entity and concept pages.

**Fix (recommended):** Add an `aliases` field to the source page frontmatter:
```yaml
aliases: [LLM Core Foundational Papers]
```
This makes Obsidian resolve `[[LLM Core Foundational Papers]]` to the file without renaming it.

---

## 🟠 HIGH — Frontmatter Gaps

All 16 non-meta pages are missing `status`, `type`, and `updated` fields. Required schema per wiki conventions:

```yaml
type: concept | entity | source
status: seed | developing | stable
updated: YYYY-MM-DD
```

**Missing on concept pages (12):** `status`, `type`, `updated`
**Missing on entity pages (3):** `status`, `updated` (`type: organization` is present on entities)
**Missing on source page (1):** `status`, `type`, `updated`

Safe to auto-fix with placeholder values (`status: seed`, `type: concept|entity|source`, `updated: 2026-05-29`).

---

## 🟠 HIGH — Missing Researcher Entity Pages

10 researcher names are mentioned repeatedly across concept pages without their own entity pages. These are high-value nodes — the researchers appear at paper-to-paper junctions.

| Researcher | Mentions | Key papers |
|---|---|---|
| Kaplan et al | 7 | [[Scaling Laws]] |
| Hoffmann et al | 6 | [[Chinchilla Scaling Laws]] |
| Bahdanau | 6 | [[Attention Mechanism]] |
| Wei et al | 5 | [[Emergent Abilities]] |
| Raffel et al | 4 | [[T5]] |
| Ouyang et al | 4 | [[InstructGPT]] |
| Vaswani et al | 3 | [[Transformer Architecture]] |
| Radford et al | 3 | [[GPT-2]] |
| Devlin et al | 3 | [[BERT]] |
| Brown et al | 3 | [[GPT-3]] |

Suggest: create stub entity pages for each, linking to their primary papers and lab affiliation.

---

## 🟡 MEDIUM — Missing `_index.md` Sub-Indexes

`wiki/concepts/` and `wiki/entities/` have no `_index.md` files. These serve as lightweight navigation aids and are referenced by the cross-project wiki protocol (step 3: "read wiki/<domain>/_index.md").

**Fix:** Create `wiki/concepts/_index.md` and `wiki/entities/_index.md` listing pages in each folder.

---

## 🟡 MEDIUM — Missing `wiki/overview.md`

The vault has no `wiki/overview.md` executive summary. This is the entry point for the cross-project reference protocol and summarises the vault's purpose, scope, and key tensions at a glance.

**Fix:** Create a 200–400 word overview covering the vault's purpose, chronological arc (2014–2022), and the three key tensions (Scaling Laws vs Chinchilla, Emergent Abilities controversy, fine-tuning vs ICL).

---

## ✅ Address Validation (DragonScale)

All 16 post-rollout pages have addresses. Addresses c-000002 through c-000017 — all unique, all correct `c-NNNNNN` format.

Note: `allocate-address.sh --peek` cannot run (macOS missing `flock`). Counter consistency check skipped. Highest observed address: `c-000017`. Counter file should be set to `18`.

```bash
# Verify counter file
cat .vault-meta/address-counter.txt
```

---

## ✅ Semantic Tiling

Skipped — ollama not reachable (exit 10). Run `ollama serve` to enable embedding-based duplicate detection.

---

## Suggested Fix Order

1. **Now (2 min):** Add `aliases` to source page frontmatter — fixes all dead links at once
2. **Now (5 min):** Add `status`/`type`/`updated` to all 16 pages — closes frontmatter gaps
3. **Next ingest session:** Create `_index.md` files for concepts/ and entities/
4. **Next ingest session:** Create `wiki/overview.md`
5. **After more ingests:** Create researcher entity pages (Kaplan, Hoffmann, Bahdanau, Wei, Raffel, Ouyang, Vaswani, Radford, Devlin, Brown)
