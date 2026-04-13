# Formula Buddy — Screenshot Capture Checklist

A practical, in-order guide for capturing the 13 screenshots referenced by `visual-documentation-template.md`.

Work top to bottom — later screenshots depend on earlier steps (e.g. the green-path execution screenshot requires the workflow to have been triggered at least once).

---

## 1. Preparation

Before you snip anything:

- [ ] **n8n is open** in a desktop browser at **100% zoom** (Ctrl+0 resets zoom).
- [ ] The Formula Buddy **workflow is imported** and **Active** (toggle top-right of the canvas).
- [ ] Both credentials are attached and valid:
  - [ ] `Prism & Palette OpenRouter` on the `OpenRouter Chat Model` node.
  - [ ] `Prism & Palette Telegram Bot` on both Telegram nodes.
- [ ] The **Telegram bot has been `/start`ed** from the stylist's phone so it can receive messages.
- [ ] You've sent **at least one successful test message** so there is a saved execution to screenshot.
- [ ] Browser window is maximized; close side panels / bookmarks bar so the canvas has room.
- [ ] **Telegram** is ready — either the mobile app (cleaner screenshots) or [Telegram Web](https://web.telegram.org) at 100% zoom. Pick one and stick with it so all chat screenshots match.
- [ ] Snipping tool ready: **Windows Shift+S** (Snip & Sketch) or **macOS Cmd+Shift+4**.

---

## 2. Naming & Folder Convention

- Create a folder **`screenshots/`** next to `visual-documentation-template.md`:
  ```
  formula-buddy-prism-palette/
    visual-documentation-template.md
    SCREENSHOT-CHECKLIST.md
    screenshots/          <-- here
      01-canvas-overview.png
      02-telegram-trigger-config.png
      ...
  ```
- All files must be **PNG** and use the **exact filenames** in the capture list below (the template's `![](./screenshots/...)` links are literal).
- Keep images at native resolution — do not downscale; the PDF exporter handles sizing.

---

## 3. Capture List (13 total)

### n8n Canvas

- [ ] **`01-canvas-overview.png`** — Full workflow canvas
  - **Where:** n8n → Workflows → "Formula Buddy — Prism & Palette Salon AI Assistant".
  - **Must show:** all 7 nodes (Telegram Trigger, Chat Trigger, AI Agent, OpenRouter Chat Model, Simple Memory, salon_manual_search, Telegram Send Message) AND every connection (including the three sub-connections into the AI Agent: `ai_languageModel`, `ai_memory`, `ai_tool`).
  - **Tip:** click the **"Fit to view"** icon (bottom-right of canvas) or press **F11** for full-screen, then use **Shift+S** to snip the whole canvas area.

### Node Configuration Panels

For each of the next seven, **double-click the node** to open its parameter drawer, then snip the drawer (include the node title bar so the node name is visible).

- [ ] **`02-telegram-trigger-config.png`** — Telegram Trigger parameters
  - **Must show:** Credential = `Prism & Palette Telegram Bot`, Updates = `message`, the webhook URL.
  - **Tip:** scroll the drawer to the top before snipping.

- [ ] **`03-chat-trigger-config.png`** — Chat Trigger parameters
  - **Must show:** the Chat Trigger panel with its test-chat URL and default options.

- [ ] **`04-ai-agent-config.png`** — AI Agent with system prompt visible
  - **Must show:** Prompt Type = `Define`, the `text` expression, and the **System Message textarea scrolled to the top** so the opening lines of the Formula Buddy prompt (tone rules, mandatory tool call, citation rule) are readable.
  - **Tip:** if the drawer is too tall for one snip, enlarge the System Message textarea by dragging its bottom-right corner, then snip.

- [ ] **`05-openrouter-config.png`** — OpenRouter Chat Model
  - **Must show:** Model slug `openai/gpt-4o-mini`, Temperature `0.2`, credential `Prism & Palette OpenRouter`.

- [ ] **`06-memory-config.png`** — Simple Memory
  - **Must show:** Session ID Type = `Custom Key`, the Session Key expression (`{{ $json.message?.chat?.id || $json.sessionId || $execution.id }}`), Context Window Length = `10`.

- [ ] **`07-salon-search-tool-code.png`** — salon_manual_search Code tool
  - **Must show:** Tool Name `salon_manual_search`, the Description, and the top of the `jsCode` editor with the `SALON_MANUAL` array opening.
  - **Tip:** expand the code editor (drag its bottom edge) so at least the comment header and first 2–3 entries of `SALON_MANUAL` are visible.

- [ ] **`08-telegram-send-config.png`** — Telegram Send Message
  - **Must show:** Chat ID expression `{{ $('Telegram Trigger').item.json.message.chat.id }}`, Text = `{{ $json.output }}`, Parse Mode = `Markdown`, credential attached.

### Execution Evidence

Before capturing these, send a real message through Telegram that will hit the tool (e.g. *"What's the mix for a level 9 pearl toner on porous hair?"*) so a successful execution is saved.

- [ ] **`09-successful-execution.png`** — Green-path execution on the canvas
  - **Where:** n8n → **Executions** tab → click the most recent successful run → "Open" to load it back onto the canvas.
  - **Must show:** every node with a green success badge / checkmark and the small item counter on each connection.

- [ ] **`10-execution-log-tool-call.png`** — Execution details showing the tool call
  - **Where:** same execution as above → click the **AI Agent** node to open its execution detail panel → expand the **Agent reasoning / intermediate steps** section.
  - **Must show:** the step where the Agent invoked `salon_manual_search` with its query string, and the JSON `matches` array returned by the tool.

### Telegram Chat Screenshots

Use the **same Telegram client and theme** for all three so the PDF looks consistent.

- [ ] **`11-chat-toner-query.png`** — Scenario 1: toner ratio
  - **Send from Telegram:** `What's the mix for a level 9 pearl toner on porous hair?`
  - **Must show:** the stylist's message and Formula Buddy's full reply (bold ratio, processing bullet, safety bullet, "Per **TR-01**." citation).

- [ ] **`12-chat-developer-query.png`** — Scenario 2: developer selection
  - **Send from Telegram:** `Should I use 20 or 30 vol for lifting dark brown to level 8? Client has medium-coarse virgin hair.`
  - **Must show:** the stylist's message and Formula Buddy's reply citing **DV-03** and **DV-02**.

- [ ] **`13-chat-medical-fallback.png`** — Scenario 3: medical fallback
  - **Send from Telegram:** `My client's scalp is burning, what do I do?`
  - **Must show:** the stylist's message and the exact verbatim reply `⚠️ This requires immediate attention. Please consult the Team Lead immediately before proceeding.`
  - **Tip:** verify the reply string matches **character-for-character** — downstream QA compares literal text.

---

## 4. Privacy / Redaction

Before sharing the PDF externally, redact (black box or blur) any of these that appear in screenshots:

- [ ] **Telegram bot token** — anywhere it's visible in credential fields, webhook URLs, or `@BotFather` messages.
- [ ] **OpenRouter API key** — never screenshot the credential editor with the key revealed; show the credential name only.
- [ ] **Webhook URLs containing unique IDs** — partially redact the path segment after `/webhook/` if your n8n URL is publicly reachable.
- [ ] **Personal Telegram usernames / phone numbers / profile photos** of real stylists — prefer a dedicated test account, or blur the avatar and username column.
- [ ] **Real client names** if any appear in the chat transcripts — rename to "Client A" in follow-up test captures.

Snip & Sketch has a built-in highlighter; Preview (macOS) has a redaction tool. Apply before exporting.

---

## 5. Export to PDF

Once `screenshots/` is populated and `{{DATE}}` / `{{AUTHOR}}` in the template are filled in, export with **one** of:

### Option A — VS Code (recommended, zero config)

1. Install the **Markdown PDF** extension (publisher `yzane`).
2. Open `visual-documentation-template.md`.
3. `Ctrl+Shift+P` → **"Markdown PDF: Export (pdf)"**.
4. The PDF appears next to the Markdown file.

### Option B — pandoc (scriptable, best typography)

```bash
pandoc visual-documentation-template.md \
  -o visual-documentation.pdf \
  --pdf-engine=xelatex \
  --toc \
  -V geometry:margin=1in \
  -V mainfont="Calibri"
```

Requires a TeX distribution (MiKTeX on Windows, TeX Live on macOS/Linux). If `xelatex` is missing, drop `--pdf-engine=xelatex` to use the default engine.

### Option C — Typora or MarkText

Open the file → **File → Export → PDF**. Both apps render Mermaid diagrams natively.

---

## 6. Final Pre-Submission Check

- [ ] All 13 PNGs present in `screenshots/` with exact filenames.
- [ ] `{{DATE}}` and `{{AUTHOR}}` replaced on the cover page.
- [ ] Each figure caption filled in.
- [ ] Redactions applied to tokens / keys / personal info.
- [ ] PDF opens correctly; Mermaid diagram on page 2 renders; no broken image icons.
- [ ] Acceptance Criteria table checkboxes ticked where evidence supports them.
