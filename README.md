# Formula Buddy — Prism & Palette AI Chat Assistant

> The calm voice at your shoulder when the client is in the chair and the timer is ticking.

**Formula Buddy** is an in-house AI chat assistant built on [n8n](https://n8n.io) and [OpenRouter](https://openrouter.ai) for **Prism & Palette**, a boutique color salon. It gives **junior stylists, apprentices, and colorists-in-training** instant, cited answers about toner ratios, developer selection, processing times, porosity adjustments, and patch test requirements — straight from the Prism & Palette Salon Manual, delivered through Telegram.

Formula Buddy never invents a number. Every answer is grounded in a specific Salon Manual entry and cited by ID.

---

## Table of Contents

1. [Architecture](#architecture)
2. [Prerequisites](#prerequisites)
3. [Setup Instructions](#setup-instructions)
4. [Knowledge Base Overview](#knowledge-base-overview)
5. [System Prompt & Safety Behaviors](#system-prompt--safety-behaviors)
6. [Usage Examples](#usage-examples)
7. [Acceptance Criteria Checklist](#acceptance-criteria-checklist)
8. [Extending the Knowledge Base](#extending-the-knowledge-base)
9. [Troubleshooting](#troubleshooting)

---

## Architecture

Formula Buddy is a single n8n workflow. A stylist sends a message from Telegram (or the built-in Chat Trigger). The message hits an AI Agent backed by `openai/gpt-4o-mini` via OpenRouter, a 10-message conversation memory, and a single tool — `salon_manual_search` — that ranks and returns entries from the embedded Salon Manual knowledge base. The Agent composes the reply and n8n posts it back to Telegram.

```mermaid
flowchart LR
    Stylist["Stylist<br/>(Telegram / Chat Trigger)"] -->|message| Webhook["n8n Webhook<br/>(Telegram Trigger + Chat Trigger)"]
    Webhook --> Agent["AI Agent<br/>(LangChain)"]

    Agent <-->|completions| LLM["OpenRouter Chat Model<br/>openai/gpt-4o-mini · temp 0.2"]
    Agent <-->|last 10 msgs| Memory["Simple Memory<br/>Buffer Window (10)"]
    Agent <-->|tool call| Tool["salon_manual_search<br/>(Code Tool)"]
    Tool --> KB[("Embedded Knowledge Base<br/>21 entries<br/>salon-manual.json mirror")]

    Agent -->|Markdown reply| Send["Telegram Send Message"]
    Send --> Stylist
```

> 💡 **Why embed the knowledge base in the tool?** With only 21 entries, embedding the JSON inline in the Code tool node keeps latency low (no HTTP round-trip) and removes a moving part. For larger manuals, swap the Code tool for a vector store.

---

## Prerequisites

| Requirement | Notes |
|---|---|
| **n8n instance** | Self-hosted (v1.60+) or n8n Cloud. Must support LangChain nodes (`@n8n/n8n-nodes-langchain`). |
| **OpenRouter API key** | Get one at [openrouter.ai/keys](https://openrouter.ai/keys). Credits loaded. `openai/gpt-4o-mini` access (or swap to any OpenRouter-supported model). |
| **Telegram bot token** | Create via [@BotFather](https://t.me/BotFather) on Telegram. |
| **Salon Manual access** | This repository's `salon-manual.csv` / `salon-manual.json`. |
| *(Optional)* **Google Sheets** | If you want the salon-manual hosted as a live spreadsheet. |

---

## Setup Instructions

### 1. Import the workflow

1. Open your n8n canvas.
2. **Workflows → Import from File** and select `workflow.json`.
3. The workflow appears with seven nodes: `Telegram Trigger`, `Chat Trigger`, `AI Agent`, `OpenRouter Chat Model`, `Simple Memory`, `salon_manual_search`, `Telegram Send Message`.

### 2. Create the OpenRouter credential

1. In n8n, go to **Credentials → New → OpenRouter API**.
2. Name it `Prism & Palette OpenRouter` (must match the credential reference in the workflow).
3. Paste your OpenRouter API key (from [openrouter.ai/keys](https://openrouter.ai/keys)) and save.
4. Re-open the `OpenRouter Chat Model` node and confirm `openai/gpt-4o-mini` is selected. You can swap to any other OpenRouter model slug (e.g. `anthropic/claude-3.5-haiku`, `google/gemini-2.0-flash-001`) without changing the rest of the workflow.

### 3. Create and wire the Telegram bot

1. In Telegram, message **@BotFather** and run `/newbot`. Give it a name (e.g. `Prism & Palette Formula Buddy`) and a unique username.
2. Copy the bot token BotFather returns.
3. In n8n, go to **Credentials → New → Telegram API**. Name it `Prism & Palette Telegram Bot` and paste the token.
4. Re-open both `Telegram Trigger` and `Telegram Send Message` nodes and confirm the credential is attached.
5. Activate the workflow once so n8n registers the webhook with Telegram.

### 4. (Optional) Host the salon manual on Google Sheets

> 📝 The embedded knowledge base in `salon_manual_search` is the runtime source of truth. Google Sheets is only useful if you want a human-friendly editable mirror.

1. Upload `salon-manual.csv` to Google Drive and open with Google Sheets.
2. **File → Share → Anyone with the link (Viewer)**.
3. Keep the sheet in sync with `salon-manual.json` — or add a scheduled n8n job to re-sync (out of scope of this base workflow).

### 5. Activate & test

1. Toggle the workflow to **Active** (top-right).
2. Open the `Chat Trigger` node and click **Open Chat** for a browser-based smoke test.
3. Ask: *"What's the mix for a level 9 pearl toner on porous hair?"*
4. You should see an answer in under 5 seconds, citing `TR-01`.
5. Message your Telegram bot directly to verify the full Telegram loop.

---

## Knowledge Base Overview

The Salon Manual ships with **21 entries** across four categories. Full field definitions live in [`knowledge-base-schema.md`](./knowledge-base-schema.md).

| Category | Prefix | Count | What it covers |
|---|---|---|---|
| Toner Ratio | `TR-` | 8 | Per-product mixing ratios, developer, processing time for Wella Color Touch, Redken Shades EQ, Schwarzkopf IGORA Vibrance. |
| Developer Selection | `DV-` | 5 | 6 / 10 / 20 / 30 / 40 vol guidance with hair-type constraints. |
| Processing Time | `PT-` | 5 | Low / medium / high porosity adjustments for toners and lighteners. |
| Patch Test | `PK-` | 3 | 48-hour patch test policy for Blondme, Platinium Plus, Blondor. |
| **Total** | | **21** | |

Each entry includes: `id`, `category`, `topic`, `brand`, `hairType`, `mixingRatio`, `developerVolume`, `processingTime`, `porosityAdjustment`, `safetyNotes`, `patchTestRequired`, `keywords`.

> 💡 See [`knowledge-base-schema.md`](./knowledge-base-schema.md) for the full field reference, valid value ranges, and ID numbering convention.

---

## System Prompt & Safety Behaviors

The complete system prompt lives in [`system-prompt.md`](./system-prompt.md) and is mirrored inside the `AI Agent` node's `systemMessage` parameter. The two must stay in sync.

Three behaviors are **non-negotiable** and enforced by prompt rules:

### 1. Mandatory Citation

Every answer must cite the Salon Manual entry ID used (e.g. *"Per **TR-03**..."*). The Agent must call the `salon_manual_search` tool **before** answering any formula question — no free-form recall of numbers.

### 2. Medical / Safety Fallback

If a question mentions scalp burns, chemical burns, allergic reactions, hair loss, breakage emergencies, eye exposure, or breathing difficulty, Formula Buddy responds **verbatim**:

> ⚠️ This requires immediate attention. Please consult the Team Lead immediately before proceeding.

No triage. No first aid. No improvising.

### 3. Out-of-Scope Fallback

For questions the Salon Manual doesn't cover — scheduling, HR, pricing, gossip, general beauty advice, or any query where the tool returns no match — Formula Buddy responds **verbatim**:

> I don't have that in the Salon Manual. Please consult the Team Lead immediately.

> ⚠️ These fallback strings are **exact**. Do not paraphrase them in edits — downstream QA tests match on the literal text.

---

## Usage Examples

Full transcripts live in [`sample-interactions.md`](./sample-interactions.md). Two brief teasers:

**Toner query**

> **Stylist:** What's the mix for a level 9 pearl toner on porous hair?
>
> **Formula Buddy:** Wella Color Touch Level 9 Pearl — mix **1:2** with **6 vol**. Standard 10–15 min, but on **high porosity reduce to 5–8 min** — pearl grabs fast. Avoid on compromised scalp. Per **TR-01**.

**Medical escalation**

> **Stylist:** My client's scalp is burning really badly under the foils, what do I do??
>
> **Formula Buddy:** ⚠️ This requires immediate attention. Please consult the Team Lead immediately before proceeding.

---

## Acceptance Criteria Checklist

Use this checklist to sign off a deployment against the project brief:

- [ ] Correctly identifies mixing ratio for **at least 3 different scenarios** (e.g. Level 9 Pearl toner, 30 vol developer choice, high-porosity lightener).
- [ ] Handles unknown queries with the **fallback safety instruction** (exact string match).
- [ ] **Response time under 5 seconds** end-to-end from Telegram send to Telegram receive.
- [ ] **Porosity and texture adjustments** are applied correctly (high / low / medium porosity, fine / coarse hair) and pulled verbatim from the matching entry's `porosityAdjustment` field.

---

## Extending the Knowledge Base

New product? New ratio? New patch-test protocol? Follow these steps to add an entry without breaking the workflow.

1. **Pick the next ID.** Use the prefix table from [`knowledge-base-schema.md`](./knowledge-base-schema.md) (e.g. next Toner Ratio is `TR-09`). Never reuse or renumber existing IDs.
2. **Append to `salon-manual.csv`.** Add a new row with all 12 columns. Quote any value containing a comma. Keep `Keywords` lowercase and comma-separated.
3. **Append to `salon-manual.json`.** Mirror the same entry as a JSON object. `keywords` becomes an array of lowercase strings.
4. **Re-embed in the `salon_manual_search` Code tool.** Open `workflow.json` (or the node directly in n8n) and paste the new object into the `SALON_MANUAL` array inside the `jsCode` block. This is the runtime source of truth for retrieval.
5. **For any new lightener or high-lift product**, set `patchTestRequired` to `"48 hours"` and create a matching `PK-` entry.
6. **Validate.** Run the Chat Trigger with a query targeting the new entry and confirm the Agent cites the new ID.

> ⚠️ All three locations — CSV, JSON, and the embedded `SALON_MANUAL` in the Code tool — must stay in sync. If the tool's embedded copy is stale, stylists will get wrong answers even if the CSV is updated.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| **Telegram is not receiving replies** | Webhook not registered; workflow inactive; wrong bot token. | Toggle the workflow off and on to re-register the webhook. Confirm the Telegram credential token matches BotFather. Check n8n **Executions** for errors on the `Telegram Send Message` node. |
| **OpenRouter `rate_limit` / `429` errors** | Credit balance low or concurrent request burst. | Top up credits at [openrouter.ai/credits](https://openrouter.ai/credits), or add a `Wait` node with jitter before the Agent. Consider caching the last N repeated queries. |
| **AI Agent answers without calling the tool** | System prompt not attached, or temperature too high. | Confirm the `AI Agent` node has the full system message from `system-prompt.md`. Keep temperature at `0.2`. If it persists, rephrase rule 1 as *"You MUST call `salon_manual_search` first. Do not answer without a tool call."* |
| **Agent cites an ID but returns wrong numbers** | Embedded `SALON_MANUAL` in the Code tool is out of sync with `salon-manual.json`. | Re-paste the JSON array into the `jsCode` block. Version the workflow export after every KB change. |
| **"I don't have that in the Salon Manual" for a query that should match** | Query tokens don't overlap `keywords` / `topic` / `brand`. | Add more synonyms to the entry's `keywords` (lowercase, include common stylist shorthand). Re-embed into the Code tool. |
| **Response takes longer than 5 seconds** | Cold start on n8n; a slow model slug selected instead of `openai/gpt-4o-mini`; Telegram network latency. | Confirm `openai/gpt-4o-mini` (or another fast slug like `google/gemini-2.0-flash-001`). Keep temperature low. Use n8n's built-in execution timing to identify the slow node. |
| **Chat Trigger works but Telegram doesn't** | Telegram credential missing on the `Telegram Send Message` node, or the bot was never started by the stylist (Telegram requires the user to `/start` a bot once). | Each stylist must send `/start` to the bot once. Confirm the send node credential. |

> 💡 When in doubt, check **n8n → Executions** — every run is saved (the workflow sets `saveDataSuccessExecution: "all"`), so you can replay the exact message, tool call, and Agent reasoning.

---

## File Inventory

| File | Purpose |
|---|---|
| `workflow.json` | The n8n workflow — import this. |
| `system-prompt.md` | Canonical system prompt (mirror of the Agent node's `systemMessage`). |
| `salon-manual.csv` | Human-editable Salon Manual source. |
| `salon-manual.json` | Machine-readable mirror (also embedded in the Code tool). |
| `knowledge-base-schema.md` | Field reference, valid values, ID conventions, extension rules. |
| `sample-interactions.md` | Realistic Telegram transcripts for QA and onboarding. |
| `README.md` | This document. |

---

*Prism & Palette · Formula Buddy · Built with n8n + OpenRouter.*
