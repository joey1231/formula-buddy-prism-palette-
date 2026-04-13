# Formula Buddy — Salon Manual Knowledge Base Schema

This document describes the structure of `salon-manual.csv` / `salon-manual.json`, the knowledge base that powers Prism & Palette's Formula Buddy AI Agent (n8n).

---

## 1. Column / Field Reference

| Column (CSV) | JSON Key | Type | Description |
|---|---|---|---|
| `ID` | `id` | string | Unique record identifier. Prefixed by category (see section 3). |
| `Category` | `category` | enum | One of: `Toner Ratio`, `Developer Selection`, `Processing Time`, `Patch Test`. |
| `Topic` | `topic` | string | Human-readable title of the entry (e.g. "Level 9 Pearl Toner"). |
| `Product_Brand` | `brand` | string | Manufacturer + product line (e.g. "Wella Color Touch", "Redken Shades EQ"). |
| `Hair_Type` | `hairType` | string | Target hair condition / porosity / texture. |
| `Mixing_Ratio` | `mixingRatio` | string | Product-to-developer ratio (e.g. `1:1`, `1:2`, `1:1.5`). |
| `Developer_Volume` | `developerVolume` | string | Developer strength. Valid values: `6 vol`, `10 vol`, `20 vol`, `30 vol`, `40 vol`, `1.9% (6 vol)`, `Processing Solution` (for Shades EQ). |
| `Processing_Time` | `processingTime` | string | Base processing time range in minutes. |
| `Porosity_Adjustment` | `porosityAdjustment` | string | How to modify the base time for low / medium / high porosity. |
| `Safety_Notes` | `safetyNotes` | string | Salon-floor safety warnings (scalp, damage, max times). |
| `Patch_Test_Required` | `patchTestRequired` | enum | `Yes`, `No`, or a duration such as `48 hours`. |
| `Keywords` | `keywords` | string (CSV) / array (JSON) | Lowercase terms for semantic retrieval. |

---

## 2. Valid Value Ranges

- **Developer_Volume:** `6`, `10`, `20`, `30`, `40` (plus `Processing Solution` for Redken Shades EQ acidic demi).
- **Mixing_Ratio:** typically `1:1` (Shades EQ, IGORA Vibrance), `1:1.5` (Blondme lightener), `1:2` (Wella Color Touch, Blondor).
- **Level range:** 1 (black) to 10 (lightest blonde). Toners usually sit at level 7–10.
- **Porosity:** `Low`, `Medium`, `High` (plus descriptive compounds like "High Porosity / Damaged").
- **Patch_Test_Required:** `Yes` / `No` / `48 hours`. Salon policy: 48-hour patch test for any lightener or high-lift product on a new client.

---

## 3. ID Numbering Convention

IDs are **prefix-category + dash + zero-padded sequential integer**.

| Prefix | Category | Next ID to use |
|---|---|---|
| `TR-` | Toner Ratio | `TR-09` |
| `DV-` | Developer Selection | `DV-06` |
| `PT-` | Processing Time | `PT-06` |
| `PK-` | Patch Test | `PK-04` |

When adding a new entry:
1. Pick the correct prefix for the category.
2. Increment the highest existing number in that prefix.
3. Never reuse or re-number an existing ID — downstream n8n workflows may cache references.

---

## 4. How the AI Agent Uses This Data

The n8n AI Agent follows this retrieval pattern:

1. **Intent classification.** The Agent parses the stylist's question and infers a category (e.g. "mix for level 9 pearl toner" -> `Toner Ratio`).
2. **Keyword / semantic match.** The Agent scores records against the question using the `keywords` array + `topic` + `brand`. Vector-embedding retrieval is also supported — embed `topic + brand + keywords + porosityAdjustment`.
3. **Filter by constraints.** Porosity, hair type, and brand are hard filters when mentioned in the question.
4. **Answer composition.** The Agent returns `Mixing_Ratio`, `Developer_Volume`, `Processing_Time`, `Porosity_Adjustment`, and ALWAYS surfaces `Safety_Notes` and `Patch_Test_Required` when non-default.
5. **Fallback.** If no row scores above the similarity threshold, the Agent responds: *"I don't have that formula in the manual — please check with a senior stylist."* It must never invent ratios.

### Example query flow

> **Stylist:** "What's the mix for a level 9 pearl toner on porous hair?"
>
> **Agent resolves:** Category=`Toner Ratio`, Level=9, Tone=pearl, Porosity=high.
> **Matches:** `TR-01` (Wella Color Touch, Level 9 Pearl).
> **Answer:** "Wella Color Touch Level 9 Pearl at 1:2 with 6 vol. On porous hair reduce to 5–8 minutes (vs. the standard 10–15). Avoid on compromised scalp."

---

## 5. Extending the Knowledge Base

To add a new entry:

1. Append a new row to `salon-manual.csv` AND a new object to `salon-manual.json`. Both files must stay in sync.
2. Use the next available ID for the category (see section 3).
3. Keep `keywords` lowercase, comma-separated (CSV) / array of strings (JSON). Include: brand, product line, tone, level, porosity, hair type, common synonyms.
4. Wrap any value containing a comma in double quotes in the CSV.
5. For any new lightener or high-lift product, `Patch_Test_Required` should default to `48 hours` and a corresponding `PK-` entry should be created.
6. After editing, run the CSV/JSON through the n8n workflow's validation node (checks unique IDs, enum values, required columns).

---

## 6. File Inventory

- `salon-manual.csv` — primary source of truth, Google Sheets compatible.
- `salon-manual.json` — machine-readable mirror for n8n Data Table / retrieval node.
- `knowledge-base-schema.md` — this document.
