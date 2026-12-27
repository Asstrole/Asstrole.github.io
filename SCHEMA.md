# Aporia Atelier — Open Plain-Text, YAML & Sync-Zone Specification (`SCHEMA.md`)

Aporia Atelier is built on a strict **Zero Vendor Lock-In** rule: every file created or modified across `L0 → L5` uses standard CommonMark Markdown, standard YAML frontmatter, standard HTML5 `<mark>` spans, and open exchange formats (**REFI-QDA 1.0 `.qdpx`/`.qdc`**, **BibTeX / CSL-JSON**, **Anki FSRS `.apkg`**, **Obsidian Bases `.base`**, and **CFF `1.2.0`**).

If you uninstall every Aporia Atelier plugin ten years from now, 100% of your notes, highlights, citations, and manuscripts remain readable in any plain-text editor, Obsidian, Zotero, VS Code, Pandoc, NVivo, ATLAS.ti, or MAXQDA.

---

## 1. Customizable YAML Frontmatter Schema (`aa-frontmatter-map-v1`)

Out of the box, Aporia Atelier writes **clean, plain-English YAML property names** (`reading_tier`, `thesis`, `cluster`, `audit_status`, etc.) rather than internal plugin prefixes.

### User Liberty: Rename Any Property to Match Your Vault
You are **never** locked into our default property names:
- Open **YAML Frontmatter Property Map…** from the **Aporia Orb Quick-Launch Bar** (right-click the Orb), any workspace **`⋮`** menu, or **Command Center → Cockpit** to map any of the 20 suite fields to your own vault's property conventions (for example, mapping `readingTier` → `status`, `cluster` → `theme`, or `auditStatus` → `verified`).
- Switch in **1 click** between three built-in presets:
  1. **`Clean Readable` *(Default)*:** Plain human-readable keys (`reading_tier`, `thesis`, `cluster`, `audit_status`).
  2. **`Namespaced (aporia_*)`:** Grouped alphabetically under `aporia_*` in Obsidian's Properties sidebar.
  3. **`Legacy (tpt_* / tct_*)`:** Pre-launch internal key names.
- **Dry-Run Vault Property Renamer:** Preview exact line-level diffs across existing Markdown notes (`--- ... ---` YAML headers only; body prose and sync zones are never touched) before applying any batch key rename.
- **Permanent Dual-Read Compatibility:** Regardless of which preset or custom key map is active, every Aporia Atelier reader automatically checks `[your_custom_key, clean_default, aporia_*, legacy_tpt_*/tct_*]` so older notes and shared colleague kits never break.

### Canonical 20-Field Property Reference

| Stage | Field ID | Clean Default *(Out-of-Box)* | Namespaced Preset | Legacy Alias(es) *(Always Readable)* | Value Type & Purpose |
|---|---|---|---|---|---|
| **L0** | `citekey` | `citekey` | `aporia_citekey` | `citationKey`, `citation-key`, `citation_key` | Better BibTeX / Pandoc citation key (without `@`). |
| **L0** | `zoteroKey` | `zotero-key` | `aporia_zotero_key` | `zotero_key` | 8-char Zotero item key preserving 2-way identity across file renames. |
| **L2** | `readingTier` | `reading_tier` | `aporia_reading_tier` | `tpt_reading_tier` | Triage reading priority (`1_Full_Read`, `2_Targeted_Skim`, `3_Parked`, or `Tier 1..3`). |
| **L2** | `thesis` | `thesis` | `aporia_thesis` | `tpt_thesis` | Central argument or research question extracted during triage. |
| **L2** | `methods` | `methods` | `aporia_methods` | `tpt_methods` | Study methodology, corpus, or analytical design summary. |
| **L2** | `findingsCount` | `findings_count` | `aporia_findings_count` | `tpt_findings_count` | Integer count of extracted findings. |
| **L2** | `verifiedCount` | `verified_count` | `aporia_verified_count` | `tpt_verified_count` | Integer count of page-anchored verbatim passages verified against source text. |
| **L2** | `slotsUsed` | `slots_used` | `aporia_slots_used` | `tpt_slots_used`, `tpt_slots_covered` | Number (`0–9`) of active 9-slot semantic categories populated in the note. |
| **L2** | `lensAlignment` | `lens_alignment` | `aporia_lens_alignment` | `tpt_lens_alignment` | Matched Research Objectives / alignment score. |
| **L2/L3** | `openGaps` | `open_gaps` | `aporia_open_gaps` | `tpt_open_gaps`, `tct_open_gaps` | Unresolved limitations or open research gaps surfaced in Triage / Constellation. |
| **L2** | `visualBook` | `visual_book` | `aporia_visual_book` | `tpt_visual_book` | Wiki-link (`"[[Paper - Visual Book.excalidraw.md]]"`) to companion Visual Book. |
| **L2** | `slideDeck` | `slide_deck` | `aporia_slide_deck` | `tpt_slide_deck` | Wiki-link to generated briefing slide deck Markdown. |
| **L3** | `cluster` | `cluster` | `aporia_cluster` | `tct_cluster` | Louvain thematic community cluster label from Taxonomy Constellation. |
| **L3** | `studyDesign` | `study_design` | `aporia_study_design` | `tct_design` | Inferred or curated research design class for `.base` Synthesis Matrix views. |
| **L3** | `sampleN` | `sample_n` | `aporia_sample_n` | `tct_sample_n` | Sample size (`N`) for methodological comparison tables. |
| **L3** | `maverick` | `maverick` | `aporia_maverick` | `tct_maverick` | Boolean (`true`/`false`) flagging structurally novel or dissenting bridge papers. |
| **L3** | `stance` | `stance` | `aporia_stance` | `tct_stance` | Synthesis Matrix epistemic stance (`Supporting`, `Contrasting`, `Methodological`, `Neutral`). |
| **L4** | `auditStatus` | `audit_status` | `aporia_audit_status` | `tct_audit`, `tpt_audit_health`, `audit_health` | Citation Provenance status (`pass`, `warn`, `concern`, `preprint-upgraded`, `retracted`). |
| **L4** | `auditScore` | `audit_score` | `aporia_audit_score` | `tct_audit_score` | `0–100` Citation Provenance verification score. |
| **L4** | `auditDate` | `audit_date` | `aporia_audit_date` | `tct_audit_date` | ISO `YYYY-MM-DD` date of the most recent Citation Provenance audit. |

### Vault Configuration File (`.obsidian/aporia-frontmatter-map.json`)
Custom property mappings are saved per-vault as human-editable JSON (zero API secrets, safe to commit to Git):

```json
{
  "schema": "aa-frontmatter-map-v1",
  "preset": "clean",
  "keys": {
    "citekey": "citekey",
    "zoteroKey": "zotero-key",
    "readingTier": "reading_tier",
    "thesis": "thesis",
    "methods": "methods",
    "findingsCount": "findings_count",
    "verifiedCount": "verified_count",
    "slotsUsed": "slots_used",
    "lensAlignment": "lens_alignment",
    "openGaps": "open_gaps",
    "visualBook": "visual_book",
    "slideDeck": "slide_deck",
    "cluster": "cluster",
    "studyDesign": "study_design",
    "sampleN": "sample_n",
    "maverick": "maverick",
    "stance": "stance",
    "auditStatus": "audit_status",
    "auditScore": "audit_score",
    "auditDate": "audit_date"
  }
}
```

---

## 2. Surgical Anti-Overwrite Sync Zones

Aporia Atelier never overwrites researcher-authored synthesis outside explicit HTML comment delimiters:

| Marker Pair | Owner | Behavior |
|---|---|---|
| `<!-- TNT_SYNC_START -->` … `<!-- TNT_SYNC_END -->` | `L0` Zotero Desk / `L1` Note-Taker | Updates synced Zotero PDF/note annotations while leaving all surrounding prose, headings, and `^block-id` anchors untouched. Mirror Zotero HTML notes use `<div data-tnt-sync-zone="1">…</div>`. |
| `<!-- TNT_META_START -->` … `<!-- TNT_META_END -->` | `L0` Zotero Desk | Optional bibliographic header refresh fence. |
| `<!-- AO_USER_START -->` … `<!-- AO_USER_END -->` | `L5` Atelier Organon | Hard user-prose shield inside AI workbench drafts — Organon refuses to overwrite content inside these markers. |
| `<!-- AA_CHRONICLE_START -->` … `<!-- AA_CHRONICLE_END -->` | `L2/L5` Study Chronicle | Updates structured `L0 → L5` telemetry tables inside `<Study> - Study Chronicle.md` while preserving manual narrative memos above and below. |

---

## 3. Semantic 9-Slot Highlighting & Open Exchange Formats

- **Inline HTML5 Highlights (`L1` / `L1.5` / `L2` / `L3`):**
  ```html
  <mark class="hl-slot-4" data-taxonomy="slot-4" data-tnt-subcode="methods/sampling">Verbatim coded passage</mark>
  ```
  *(AI-suggested candidate spans additionally carry `data-tnt-ai="1"` so human vs. `[AI]` passages can be filtered or stripped in 1 click.)*
- **Obsidian Callout Blocks:** `> [!tnt-1]` through `> [!tnt-9]` render natively as standard Markdown blockquotes in any non-Obsidian viewer.
- **Open Exchange Exports:**
  - **Qualitative CAQDAS:** Rotterdam Exchange Format Initiative **REFI-QDA 1.0** (`.qdpx` project archives and `.qdc` codebooks) for round-trip exchange with NVivo, ATLAS.ti, MAXQDA, Dedoose, and Quirkos.
  - **Manuscripts & Citations:** `.docx` (OOXML), `.odt` (OpenDocument), LaTeX `.tex`, Quarto `.qmd`, Typst `.typ`, BibTeX `.bib`, RIS, CSL-JSON, and `CITATION.cff` (`1.2.0`).
  - **Spaced Repetition:** Standard SQLite Anki `.apkg` decks with FSRS-4.5 scheduling parameters.
