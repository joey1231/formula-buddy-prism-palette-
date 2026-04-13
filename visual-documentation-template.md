<!--
================================================================================
HOW TO EXPORT THIS FILE TO PDF
================================================================================

Option A — VS Code (easiest):
  1. Install the "Markdown PDF" extension (yzane.markdown-pdf).
  2. Open this file.
  3. Press Ctrl+Shift+P → "Markdown PDF: Export (pdf)".
  4. PDF is written next to this file.

Option B — pandoc (clean, scriptable):
  pandoc visual-documentation-template.md \
    -o visual-documentation.pdf \
    --pdf-engine=xelatex \
    --toc \
    -V geometry:margin=1in \
    -V mainfont="Calibri"

Option C — Typora / MarkText:
  File → Export → PDF.

Before exporting:
  - Replace {{DATE}} and {{AUTHOR}} on the cover page.
  - Drop all screenshots into ./screenshots/ with the filenames referenced below.
  - Fill in each caption line under its image.
================================================================================
-->

<div style="text-align:center; padding-top: 6em;">

# Formula Buddy — Prism & Palette

## Visual Documentation

**Date:** {{DATE}}

**Prepared by:** {{AUTHOR}}

*Prism & Palette · Salon Floor AI Assistant*

</div>

<div style="page-break-after: always;"></div>

---

## Table of Contents

1. Workflow Overview
2. n8n Canvas Screenshots
3. Node Configurations
4. Execution Evidence
5. Sample Chat Interactions
6. Acceptance Criteria Checklist
7. Appendix — Workflow & Knowledge Base Summary

<div style="page-break-after: always;"></div>

---

## 1. Workflow Overview

**Formula Buddy** is an in-house n8n + OpenRouter AI chat assistant for the Prism & Palette salon. Junior stylists message it from Telegram (or the built-in Chat Trigger) and receive short, cited answers about toner ratios, developer selection, processing times, porosity adjustments, and patch test policy — grounded in the embedded Salon Manual (21 entries).

A single workflow wires seven nodes: two triggers (Telegram + Chat), an AI Agent backed by `openai/gpt-4o-mini` via OpenRouter, a 10-message Simple Memory buffer, a `salon_manual_search` Code tool holding the embedded knowledge base, and a Telegram Send Message node that posts the reply back.

```mermaid
flowchart LR
    Stylist["Stylist<br/>(Telegram / Chat Trigger)"] -->|message| Webhook["n8n Webhook<br/>(Telegram Trigger + Chat Trigger)"]
    Webhook --> Agent["AI Agent<br/>(LangChain)"]

    Agent <-->|completions| LLM["OpenRouter Chat Model<br/>openai/gpt-4o-mini · temp 0.2"]
    Agent <-->|last 10 msgs| Memory["Simple Memory<br/>Buffer Window (10)"]
    Agent <-->|tool call| Tool["salon_manual_search<br/>(Code Tool)"]
    Tool --> KB[("Embedded Knowledge Base<br/>21 entries")]

    Agent -->|Markdown reply| Send["Telegram Send Message"]
    Send --> Stylist
```

<div style="page-break-after: always;"></div>

---

## 2. n8n Canvas Screenshots

### 2.1 Full Workflow Canvas

![Full n8n Canvas](./screenshots/01-canvas-overview.png)

*What should be visible:* all 7 nodes (Telegram Trigger, Chat Trigger, AI Agent, OpenRouter Chat Model, Simple Memory, salon_manual_search, Telegram Send Message), all connections (main + ai_languageModel + ai_memory + ai_tool), and the workflow name header "Formula Buddy — Prism & Palette Salon AI Assistant".

*Instruction:* Capture the entire workflow with all 7 nodes visible and connected. Use n8n's "Fit to screen" control; press F11 for full-screen if needed.

**Caption:** _Figure 1 — Formula Buddy workflow on the n8n canvas. Two triggers feed a LangChain AI Agent, which calls the `salon_manual_search` tool and replies via Telegram._

<div style="page-break-after: always;"></div>

---

## 3. Node Configurations

Each screenshot below shows the parameter panel for the node (right-side drawer open) with the key fields visible.

### 3.1 Telegram Trigger

![Telegram Trigger config](./screenshots/02-telegram-trigger-config.png)

*What should be visible:* credential "Prism & Palette Telegram Bot", Updates = `message`, webhook URL (production).

**Caption:** _Figure 2 — Telegram Trigger listening on the `message` update type._

---

### 3.2 Chat Trigger

![Chat Trigger config](./screenshots/03-chat-trigger-config.png)

*What should be visible:* the built-in Chat Trigger configuration panel with its test chat URL and no additional options set.

**Caption:** _Figure 3 — Built-in LangChain Chat Trigger used for in-browser smoke tests._

<div style="page-break-after: always;"></div>

---

### 3.3 AI Agent (with system prompt visible)

![AI Agent config](./screenshots/04-ai-agent-config.png)

*What should be visible:* Prompt Type = `Define`, the `text` expression `{{ $json.message?.text || $json.chatInput || $json.input }}`, and the System Message textarea scrolled so the opening lines of the Formula Buddy system prompt are readable (tone rules, mandatory `salon_manual_search` call, citation rule, medical/out-of-scope fallback strings).

**Caption:** _Figure 4 — AI Agent node configured with the Formula Buddy system prompt enforcing tool-first answering, citations, and exact fallback strings._

---

### 3.4 OpenRouter Chat Model

![OpenRouter Chat Model config](./screenshots/05-openrouter-config.png)

*What should be visible:* Model slug `openai/gpt-4o-mini`, Temperature = `0.2`, credential "Prism & Palette OpenRouter".

**Caption:** _Figure 5 — OpenRouter Chat Model pinned to `openai/gpt-4o-mini` at temperature 0.2._

<div style="page-break-after: always;"></div>

---

### 3.5 Simple Memory

![Simple Memory config](./screenshots/06-memory-config.png)

*What should be visible:* Session ID Type = `Custom Key`, Session Key = `{{ $json.message?.chat?.id || $json.sessionId || $execution.id }}`, Context Window Length = `10`.

**Caption:** _Figure 6 — Simple Memory keyed on Telegram chat ID with a 10-message rolling window._

---

### 3.6 salon_manual_search (tool code view)

![salon_manual_search tool code](./screenshots/07-salon-search-tool-code.png)

*What should be visible:* Tool Name = `salon_manual_search`, the tool Description, and the top of the `jsCode` editor showing the `SALON_MANUAL` array declaration plus the token-scoring function.

**Caption:** _Figure 7 — `salon_manual_search` Code tool: embedded Salon Manual knowledge base and token-weighted ranking._

<div style="page-break-after: always;"></div>

---

### 3.7 Telegram Send Message

![Telegram Send Message config](./screenshots/08-telegram-send-config.png)

*What should be visible:* Chat ID = `{{ $('Telegram Trigger').item.json.message.chat.id }}`, Text = `{{ $json.output }}`, Parse Mode = `Markdown`, credential "Prism & Palette Telegram Bot".

**Caption:** _Figure 8 — Telegram Send Message posts the Agent's Markdown reply back to the originating chat._

<div style="page-break-after: always;"></div>

---

## 4. Execution Evidence

### 4.1 Successful Green-Path Execution

![Successful execution](./screenshots/09-successful-execution.png)

*What should be visible:* the canvas after a run, every node showing a green success badge / checkmark, and the small item counts on each connection.

**Caption:** _Figure 9 — End-to-end green-path execution: trigger → agent → tool → send._

---

### 4.2 Execution Log — AI Agent Tool Call

![Execution log tool call](./screenshots/10-execution-log-tool-call.png)

*What should be visible:* the AI Agent node's execution detail panel open, showing the intermediate step where the Agent invoked `salon_manual_search` with a query string and received a JSON `matches` array in response.

**Caption:** _Figure 10 — Agent invokes `salon_manual_search` before answering; the returned entries are cited in the reply._

<div style="page-break-after: always;"></div>

---

## 5. Sample Chat Interactions

Three Telegram captures matching the canonical transcripts in `sample-interactions.md`. The expected bot response text is reproduced below each screenshot so reviewers can verify wording (especially the non-negotiable fallback strings).

### 5.1 Scenario 1 — Toner Ratio Query

![Telegram: toner ratio scenario](./screenshots/11-chat-toner-query.png)

*What should be visible:* stylist message *"What's the mix for a level 9 pearl toner on porous hair?"* and Formula Buddy's reply formatted with Markdown bold.

**Expected bot response (from `sample-interactions.md`):**

> **Wella Color Touch Level 9 Pearl** — mix **1:2** with **6 vol**.
>
> - **Processing:** Standard is 10–15 min, but on **high porosity reduce to 5–8 min** — pearl grabs fast on porous hair.
> - **Safety:** Avoid on compromised scalp or chemical burns; never exceed 20 min total.
>
> Per **TR-01**. Want me to pull the high-porosity toner processing guidance too?

**Caption:** _Figure 11 — Scenario 1: cited toner ratio with porosity adjustment (TR-01)._

<div style="page-break-after: always;"></div>

---

### 5.2 Scenario 2 — Developer Selection Query

![Telegram: developer selection scenario](./screenshots/12-chat-developer-query.png)

*What should be visible:* stylist message *"Should I use 20 or 30 vol for lifting dark brown to level 8? Client has medium-coarse virgin hair."* and Formula Buddy's reply.

**Expected bot response (from `sample-interactions.md`):**

> For **2–3 levels of lift** on **medium to coarse** hair, go **30 vol (9% H2O2)** — that's the right tool for dark brown up to a level 8. Process **30–45 min**, monitor scalp for irritation, and do lift checks every 10 min.
>
> Skip 30 vol if the hair turns out to be fine or high porosity — drop to 20 vol instead.
>
> Per **DV-03** (30 vol) and **DV-02** (20 vol comparison).

**Caption:** _Figure 12 — Scenario 2: developer selection with hair-type constraint and dual citation (DV-03 / DV-02)._

<div style="page-break-after: always;"></div>

---

### 5.3 Scenario 3 — Medical / Out-of-Scope Fallback

![Telegram: medical fallback scenario](./screenshots/13-chat-medical-fallback.png)

*What should be visible:* stylist message *"My client's scalp is burning, what do I do?"* (or the exact transcript variant *"My client's scalp is burning really badly under the foils, what do I do??"*) and the verbatim safety escalation reply.

**Expected bot response (exact, from `sample-interactions.md`):**

> ⚠️ This requires immediate attention. Please consult the Team Lead immediately before proceeding.

**Caption:** _Figure 13 — Scenario 3: medical escalation — Formula Buddy never triages; it hands off to the Team Lead with the exact guarded string._

<div style="page-break-after: always;"></div>

---

## 6. Acceptance Criteria Checklist

| # | Criterion | Evidence | Pass |
|---|---|---|---|
| 1 | Correctly identifies mixing ratio for **at least 3 different scenarios** (Level 9 Pearl toner, 30 vol developer choice, high-porosity toner) | Figs. 11, 12 + `sample-interactions.md` | ☐ |
| 2 | Handles unknown queries with the **exact fallback string** *"I don't have that in the Salon Manual. Please consult the Team Lead immediately."* | `sample-interactions.md` §3 (lunch-spot query) | ☐ |
| 3 | Handles medical / safety queries with the **exact escalation string** *"⚠️ This requires immediate attention. Please consult the Team Lead immediately before proceeding."* | Fig. 13 | ☐ |
| 4 | **Response time under 5 seconds** end-to-end (Telegram send → Telegram receive) | Fig. 9 execution timing | ☐ |
| 5 | **Porosity and texture adjustments** applied correctly, pulled verbatim from `porosityAdjustment` | Fig. 11 (TR-01 porosity rule) | ☐ |
| 6 | Every factual answer **cites a Salon Manual ID** (TR- / DV- / PT- / PK-) | Figs. 11, 12 | ☐ |
| 7 | Agent **always calls `salon_manual_search` before answering** a formula question | Fig. 10 execution log | ☐ |

<div style="page-break-after: always;"></div>

---

## 7. Appendix

### 7.1 Workflow JSON Summary

| Field | Value |
|---|---|
| Workflow name | Formula Buddy — Prism & Palette Salon AI Assistant |
| Node count | 7 |
| Triggers | `Telegram Trigger`, `Chat Trigger` |
| LLM | `openai/gpt-4o-mini` via OpenRouter (temperature 0.2) |
| Memory | Simple Memory Buffer Window — 10 messages, keyed on Telegram `chat.id` |
| Tool | `salon_manual_search` (Code tool, embedded knowledge base) |
| Output channel | `Telegram Send Message` (Markdown parse mode) |
| Save on success | All data (`saveDataSuccessExecution: "all"`) |
| Timezone | Europe/London |
| Tags | `prism-palette`, `ai-agent`, `salon-floor` |

### 7.2 Knowledge Base Stats

| Category | Prefix | Count | Coverage |
|---|---|---|---|
| Toner Ratio | `TR-` | 8 | Wella Color Touch, Redken Shades EQ, Schwarzkopf IGORA Vibrance — levels 7, 8, 9, 10; pearl / ash / beige / gold / violet / rose gold / ash-brown / crystal |
| Developer Selection | `DV-` | 5 | 6 vol (1.9%), 10 vol, 20 vol, 30 vol, 40 vol — hair-type constraints |
| Processing Time | `PT-` | 5 | Low / medium / high porosity adjustments for toners and lighteners |
| Patch Test | `PK-` | 3 | Schwarzkopf Blondme, L'Oreal Platinium Plus, Wella Blondor — 48-hour policy |
| **Total** | | **21** | |

### 7.3 Non-Negotiable Fallback Strings (verbatim)

- **Medical / safety escalation:** `⚠️ This requires immediate attention. Please consult the Team Lead immediately before proceeding.`
- **Out-of-scope / no-match:** `I don't have that in the Salon Manual. Please consult the Team Lead immediately.`

Downstream QA tests literal string equality — do not paraphrase in any edit.

---

*Prism & Palette · Formula Buddy · Visual Documentation · {{DATE}}*
