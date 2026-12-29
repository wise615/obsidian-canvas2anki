# Canvas2Anki User & Setup Guide

This guide covers setup, all four export paths, Markdown and LaTeX conversion, nested group subdecks, color filtering, the Preview-Sync modal, batch folder sync, the Pro mini-map/QBank/cram tools, AnkiConnect Electron/CORS details, and privacy guarantees.

---

## 1. Prerequisites & AnkiConnect Setup

1. **Obsidian Desktop** v1.5.0 or newer (`isDesktopOnly: true`).
2. **Anki Desktop** running on the same machine:
   - **Anki 23.10+** is required for the built-in **Image Occlusion** note type (`native-io` and `native-io-hide-all` modes).
   - Earlier Anki versions still work for **Edge Cloze**, **Edge Basic**, **Highlight-to-Cloze**, and **Interactive click-to-reveal overlay** (`Canvas2Anki Occlusion`).
3. **AnkiConnect** add-on (AnkiWeb code `2055492159`):
   - In Anki: **Tools > Add-ons > Get Add-ons...**, enter `2055492159`, and restart Anki.
   - Default endpoint: `http://127.0.0.1:8765`.
   - Click **Test connection** in **Settings > Canvas2Anki** to verify reachability.

### AnkiConnect CORS & Electron Notes

- Obsidian runs inside Electron, where browser-style `fetch` requests originate from `app://obsidian.md` and can be blocked by CORS policies if an endpoint checks `Origin`.
- Canvas2Anki sends AnkiConnect requests through Obsidian's `requestUrl` API (Electron's main-process HTTP client), which avoids renderer CORS preflight blocks against `http://127.0.0.1:8765`.
- If you route AnkiConnect through a custom proxy or modify AnkiConnect's `webCorsOriginList` (**Tools > Add-ons > AnkiConnect > Config**), ensure `"http://localhost"` or `"app://obsidian.md"` is permitted if your proxy inspects origin headers.
- For **Canvas Image Occlusion**, Canvas2Anki renders pure vector SVG (without `<foreignObject>`) and rasterizes it via HTML5 `<canvas>` `toBlob("image/png")`. Avoiding `<foreignObject>` prevents Chromium/Electron from tainting the `<canvas>` during PNG export.

---

## 2. Export Paths

You can enable any combination of the four export paths in **Settings > Canvas2Anki**, or override them for a single run inside the **Preview-Sync** modal. Each path uses an isolated key namespace in `sync-state.json`, so multiple paths can export from the same canvas without colliding or duplicating notes.

| Export path | Default | Anki model | Sync key pattern | Notes |
| --- | --- | --- | --- | --- |
| **Edge Cloze** | On | `Cloze` | `<path>::edge::<edgeId>` | Directed edges `Source → Target` cloze the target node. |
| **Edge Basic** | Off | `Basic` | `<path>::edge::<edgeId>` (or `::edge-basic::` if Edge Cloze is also on) | `Front`: `Source → [label] → ?`; `Back`: rendered `Target`. |
| **Highlight-to-Cloze** | On | `Cloze` | `<path>::node-cloze::<nodeId>` | Turns `==highlighted==` spans in any text node into `{{c1::...}}`, `{{c2::...}}`, including isolated nodes with no edges. |
| **Canvas Image Occlusion** | Off | `Image Occlusion` or `Canvas2Anki Occlusion` | `<path>::image-occlusion::<nodeId>` (`-click` / `::canvas`) | Renders the canvas once to `c2a-<sha256>.png`, uploads via `storeMediaFile` only if absent, and occludes eligible text nodes. |

### Image Occlusion Modes

Choose the mode under **Settings > Canvas2Anki > Image occlusion mode**:

1. **Native Anki Image Occlusion per node (Hide One)** (`native-io`, default):
   - Creates one `Image Occlusion` note per eligible text node using Anki's built-in `{{c1::image-occlusion:rect:left=...:top=...:width=...:height=...}}` syntax.
   - Supports per-node group subdecks, AnkiMobile, and Anki's built-in mask editor.
   - Requires **Anki 23.10+**.
2. **Interactive click-to-reveal overlay** (`interactive-click`):
   - Automatically creates the `Canvas2Anki Occlusion` custom note type once via `createModel`.
   - Clicking the amber mask on the card front toggles reveal directly before showing the answer, and works on Anki versions prior to 23.10.
3. **Native Anki Image Occlusion per canvas (Hide All)** (`native-io-hide-all`):
   - Creates one `Image Occlusion` note for the whole canvas with numbered masks (`c1..cN`, `:oi=1`) in the base deck.

---

## 3. Markdown & LaTeX Fidelity

Canvas2Anki converts Obsidian Markdown to Anki-friendly HTML before syncing:

- **MathJax conversion**:
  - Inline `$...$` converts to `\(...\)`.
  - Display `$$...$$` converts to `\[...\]`.
  - Currency values like `$5` or `$10 to $20` are left untouched rather than misparsed as math.
- **Cloze brace safety**:
  - Closing double braces `}}` inside Cloze targets (for example `\frac{a}{\frac{b}{c}}`) are escaped to `} }` *after* LaTeX conversion so nested TeX braces never prematurely close `{{c1::...}}`.
- **Code & rich text**:
  - Fenced code blocks (` ``` `) and inline code (`` `...` ``) are preserved verbatim without interpreting inner Markdown, math, or `==highlights==`.
  - Headings, bold (`**...**`), italic (`*...*`), strikethrough (`~~...~~`), bullet/numbered lists, blockquotes, safe `http`/`https` links, `==highlights==` (`<mark>`), and line breaks render as clean HTML.
- **Duplicate first-field protection**:
  - If two distinct cards in the same deck share an identical first field (such as two unlabeled Basic edges starting from the same source node), Canvas2Anki appends a hidden `<!-- c2a:<edgeId> -->` comment and sets `allowDuplicate: true` so both distinct cards sync cleanly. Exact duplicates are skipped with a warning.

---

## 4. Deck Routing, Hierarchical Tags & Suspension

### Deck routing

- **Deck routing** in Settings chooses how cards land in Anki:
  - `Flat base deck` (default, Free): every card goes into the configured base deck (for example `Canvas2Anki`), matching AnKing-style broad decks. Switching from subdecks back to flat moves existing cards up via `changeDeck`.
  - `Group subdecks` (Pro): cards inside nested labeled groups route into `BaseDeck::Outer::Inner` subdecks (ordered outermost to innermost). Any `::` inside a group label is sanitized to ` - ` so group names do not split unexpectedly.
- Changing a group's label or moving a node between groups moves existing Anki cards to the new subdeck via `changeDeck` without duplicating notes.

### Hierarchical `::` tags

- Every card receives tags built as `<prefix>::<vault folders>::<canvas name>::<outer group>::…::<inner group>`, for example `#C2A::study::bio::metabolism::glycolysis`.
- **Tag prefix** (default `#C2A`) controls the leading segment; the `#` pins the whole tree above plain a-z tags in Anki's sidebar. Spaces, `::`, and punctuation inside folder, canvas, and group names are sanitized to `-`.
- **Legacy canvas/ tags** (off by default): also emits `canvas/<slug>` for the innermost labeled group so saved `canvas/` tag searches keep working.
- On updates, Canvas2Anki prunes only tags it manages (the configured `#C2A::` tree and `canvas/` legacy tags recorded in `sync-state.json`). Manual Anki tags (such as `high-yield`) and foreign tags (such as `c2a/cram`) are always preserved.

### Suspend new cards on sync

- **Suspend new cards on sync** (off by default) suspends the cards of newly created or healed notes after `addNote`, and—on updates—suspends only card ids that did not exist before `updateNoteFields` (newly spawned `{{c2::...}}`, `{{c3::...}}` cloze siblings).
- Cards you manually unsuspend are never re-suspended by later syncs, and the setting does not touch notes whose content is unchanged.

---

## 5. Color Filtering

Use **Color filter mode** and **Color filter values** to include or exclude draft or color-coded nodes:

- **Modes**:
  - `Off`: sync all colors.
  - `Include only listed colors`: sync only nodes whose color matches the list.
  - `Exclude listed colors`: skip nodes whose color matches the list.
- **Accepted values** (comma-separated):
  - JSON Canvas preset IDs `1`–`6` (e.g. `1` red, `4` green)
  - Hex colors (`#rrggbb` or 3-digit `#rgb`, normalized to lowercase 6-digit hex)
  - `none` for uncolored nodes
- An edge is excluded if either endpoint node is excluded or if the edge itself carries a disallowed color.

---

## 6. Preview-Sync Modal & Commands

By default (**Preview changes before syncing** enabled), standard Sync commands open the **Preview-Sync** modal before writing anything to Anki:

- **Single-canvas commands & menu**:
  - **Sync active canvas to Anki** (opens Preview modal by default, or syncs immediately if preview-before-sync is disabled in Settings)
  - **Quick sync active canvas to Anki** (always syncs immediately without opening the modal)
  - **Preview & sync active canvas to Anki** (always opens the Preview modal)
  - File Explorer context menu on a `.canvas` file: **Sync canvas to Anki**
- **Batch folder sync commands & menu**:
  - **Sync folder canvases to Anki** (opens the fuzzy folder picker, then Preview modal by default)
  - **Quick sync folder canvases to Anki** (opens the fuzzy folder picker and syncs immediately)
  - **Preview & sync folder canvases to Anki** (opens the fuzzy folder picker and Preview modal)
  - File Explorer context menu on a folder: **Sync folder canvases to Anki**

Inside the **Preview-Sync** modal:

- **Action counts**: shows `Create`, `Update`, `Heal` (note deleted in Anki and recreated), `Unchanged`, plus `Filtered` and `Model conflict` when applicable.
- **Per-run export toggles**: toggle Edge Cloze, Edge Basic, Highlight Cloze, or Image Occlusion for the current run without modifying saved Settings.
- **Per-card inspection**: view each card's resolved deck target (flat base deck or `BaseDeck::Outer::Inner` subdeck), hierarchical `::` tags, rendered Front/Back preview, and an inline SVG canvas thumbnail with the occluded node mask highlighted.
- **Routing & suspension summary**: the modal header shows the active deck routing mode, tag prefix, and whether new cards will suspend on sync; rows that will be suspended carry a **Suspends on sync** badge.
- **Selective sync**: check or uncheck individual actionable cards (`Create`, `Update`, `Heal`), then click **Sync N cards**.
- **Offline fallback & `.apkg` export (Pro)**: if AnkiConnect is unreachable, the modal still displays dry-run estimates from `sync-state.json` and disables the final sync button until Anki is running. Pro users can click **Export .apkg** (or run **Export active canvas to .apkg (Pro)** / **Export folder canvases to .apkg (Pro)**) to write a self-contained `.apkg` file directly into the vault for Anki Desktop or AnkiMobile import.

---

## 7. Card-Back Visual Mini-Map & Obsidian Links (Pro)

With **Canvas2Anki Pro** and **Card-back visual mini-map** enabled (on by default for Pro), every synced card back gains a compact **1-hop local graph**:

- A cropped inline SVG showing the card's anchor node plus its direct neighbours — the same vector style as the full-canvas export, but framed tightly around the local neighbourhood with the anchor highlighted by an amber `FOCUS` ring.
- An **`obsidian://` deep-link** back to the source: canvas cards link to `obsidian://open?vault=<vault>&file=<canvas>` to open the source canvas (the mini-map's amber `FOCUS` ring shows which node the card came from — Obsidian's URI handler cannot target a single canvas node); `file` nodes link to the note they point at, including `#heading` subpaths that jump straight to a heading or block.

The mini-map rides on the card's **Back Extra** field (or **Back** for Basic edge cards), needs no extra media upload, and is omitted entirely for free-tier syncs and for whole-canvas Image Occlusion (Hide All) notes, which have no single anchor node. Turn the toggle off in Settings to keep card backs text-only.

---

## 8. Direct `.apkg` Package Export (Pro)

- **Self-contained packages**: writes standard Anki `.apkg` ZIP archives containing a schema v11 `collection.anki2` SQLite database (`col`, `notes`, `cards`, `revlog`, `graves`), `media` JSON manifest, and deduplicated `c2a-<sha256>.png` files when Canvas Image Occlusion is enabled.
- **Exact AnkiConnect parity**: applies the same flat or nested subdeck routing, hierarchical `::` and optional legacy `canvas/<slug>` tags, initial card suspension, Markdown/MathJax rendering, Cloze ordinal card generation, duplicate-guard disambiguation, and card-back mini-maps as live AnkiConnect sync, with deterministic note GUIDs so repeated `.apkg` imports update notes in place.
- **No AnkiConnect needed**: generation runs fully offline in-memory, so `.apkg` export works even while Anki Desktop is closed — import the file into Anki Desktop or AnkiMobile yourself.
- **Configurable output folder**: configure **.apkg export folder (Pro)** in Settings, or leave it blank to save `<canvas>.apkg` alongside the source `.canvas` file (or `<folder>.apkg` inside the chosen folder).

---

## 9. QBank & Exam-Block Tagging, Card-Back Drawer & Cram Sessions (Pro)

The QBank tagging, card-back drawer and cram builder below are currently **unlocked in early access** — no license key is required yet. A future update will gate them behind Canvas2Anki Pro licensing; the settings toggles already carry a `(Pro)` label so the boundary is visible.

### QBank & exam-block markers

Write inline markers in any text node or edge label and Canvas2Anki turns them into Anki tags and a card-back drawer:

| Marker you write | Anki tag segment appended |
| --- | --- |
| `#UWorld::14203` | `::qbank::uworld::14203` |
| `#AMBOSS::Cardio::Exam` | `::qbank::amboss::cardio::exam` |
| `#AAMC::FL3`, `#NBME::31` | `::qbank::aamc::fl3`, `::qbank::nbme::31` |
| `#FA::p.312`, `#FirstAid::Cardio` | `::qbank::fa::p-312`, `::qbank::fa::cardio` |
| `#Block::Cardio::Exam1` | `::block::cardio::exam1` |
| `FA p.312` (plain text) | `::qbank::fa::p-312` |

- Tags nest under the same path as the card's canvas tags: `<prefix>::<vault folders>::<canvas name>[::<groups>]::qbank::<bank>::<ref>` — for example `#C2A::study::bio::glycolysis::qbank::uworld::14203`. Edge cards union the markers of both endpoint nodes plus the edge label; single-node cards carry only their own node's markers. All marker tags are managed tags recorded in `sync-state.json`, so re-syncs update and prune them like any other Canvas2Anki tag.
- Markers inside fenced code blocks, inline code, `$...$`/`$$...$$` math, link targets, and `\#` escapes are ignored — only what the card actually shows counts. `C#`, `#1`, `a#b`, and URL fragments never parse as markers.
- **Strip inline hashtags from stems (Pro)** (on by default) removes `#tag` and `#Bank::ref` tokens from card fronts/backs so stems stay clean; QBank markers remain listed in the card-back drawer. Non-tag hashes (`C#`, `#1`, `a#b`) and code/math content are untouched.

### Missed Questions & Resources drawer

When **QBank tags & card-back drawer (Pro)** is on (default), every card whose source text carries markers — or whose nodes connect to `file`/`link` canvas nodes — gets a collapsible section at the end of its back side (Back Extra for Cloze cards, Back for Basic cards, all four export paths):

```html
<details class="c2a-extra"><summary>Missed Questions & Resources</summary>…</details>
```

It lists each marker label (e.g. `UWorld 14203`, `FA p.312`, `Block: Cardio / Exam1`), `obsidian://open` links for connected file nodes (including `#heading` subpaths), and sanitized `http(s)` anchors for link nodes. `javascript:`/`data:`/`vbscript:` URLs never become links, all text is HTML-escaped, and cards with no markers or resources render no drawer.

### Filtered cram builder

The **Build cram session / filtered deck query** command opens a modal that tags the Anki cards you want to drill with `c2a/cram`, opens Anki's browser on that tag, and copies the Filtered Deck search query:

- **Scope**: all cards in the collection, one deck, a folder/tag prefix (every canvas under a vault folder shares the `<prefix>::<folder>` tag path, so picking `Study/Bio` matches `#C2A::Study::Bio::…` and nested folders), or a single canvas.
- **Filters**: extra Anki tags (comma-separated), minimum lapse count, leech cards only, card colors (red, orange, green, blue, pink, turquoise, purple), include suspended cards (off by default — suspended cards stay out), and replace previous cram tags (on by default).
- **What it does**: `findCards`/`cardsInfo`/`notesInfo` query live Anki state (lapses, leech, and color are filtered client-side because AnkiConnect v6 has no search fields for them), `removeTags` clears `c2a/cram` from notes outside the new match set (a build matching zero notes keeps the previous session and says so), `addTags` marks exactly the matched notes, `guiBrowse` opens `tag:c2a/cram`, and the modal shows the `tag:c2a/cram` query for copying.
- **Clear cram tag from Anki cards** removes `c2a/cram` everywhere in one step.
- `c2a/cram` is a foreign tag — `syncTags` never prunes it, so it survives every re-sync until you clear it or rebuild the session.

**Rebuilding a cram session for AnkiMobile or a Filtered Deck**: run the command again with your filters (replace mode makes the session exactly the new match set; a build matching zero notes keeps the previous one), then in Anki create or edit a Filtered Deck whose search is `tag:c2a/cram` — the copied query pastes straight into the Filtered Deck search box on both desktop and AnkiMobile. Choose *Resume* to keep the deck's scheduling or *Empty* for a fresh cram. Because AnkiConnect v6 has no `createFilteredDeck` action, Canvas2Anki deliberately stops at tag + browse + query copy rather than simulating deck creation. The same `tag:c2a/cram` search works inside AnKing-style workflows as an extra tag filter.

---

## 10. Batch Folder Sync Safety

- Folder sync recursively discovers all `.canvas` files under the chosen folder and sorts them deterministically by normalized vault path.
- `sync-state.json` is loaded once at the start of the batch and flushed safely whenever cards are created, updated, or healed—including partial flushes if a file fails mid-sync.
- Malformed `.canvas` files are reported per file without aborting valid canvases in the same batch, and an aggregated Obsidian Notice summarizes `succeeded/total` canvases and card counts.

---

## 11. Pro Licensing & Offline Grace

Canvas2Anki follows Obsidian's Optional Payments model:

- **Free Core**: single-canvas sync, Edge Cloze, Edge Basic, Highlight-to-Cloze, `#C2A::` hierarchical tags (plus optional legacy `canvas/<group>` tags), Flat base deck routing, Sync-as-Suspended, and the Preview-Sync modal work without any license key or external network requests.
- **Canvas2Anki Pro ($19 one-time, up to 3 devices)**: unlocks Canvas Image Occlusion, Group-to-Subdeck routing, Color-rule filtering, Batch folder sync, the Card-back visual mini-map & `obsidian://` deep-links, Soft-archive deletion safety, and Direct `.apkg` package export.
- **Activating a key**: open **Settings > Canvas2Anki > Pro license**, paste your `C2A-...` key from Polar, and click **Activate**.
- **Offline grace caching**: validated Pro licenses stay active offline for up to 14 days (`license-state.json`). When online, Canvas2Anki re-validates stale sessions (>24h old) once on startup; explicit revocations or deactivations from Polar lock Pro immediately.
- **Deactivate & Reset**: click **Deactivate** while online to release your device's activation slot on Polar (freeing one of the 3 activations), or **Reset locally** to clear the cached key from this device while offline.

---

## 12. Soft-Archive Deletion Safety (Pro)

With **Soft-archive removed cards** enabled and a valid Pro license, Canvas2Anki never leaves orphaned cards behind when your canvas changes:

- **Removed nodes**: deleting a node or edge from a `.canvas` file suspends its synced Anki cards and tags the note `c2a/archived` on the next sync.
- **Deleted canvases**: deleting a `.canvas` file archives its cards the next time you sync the folder (or vault root) it lived in. Cards for canvases outside the synced scope are never touched.
- **Recovery**: re-adding the node or canvas restores the cards on the next sync — the `c2a/archived` tag is removed and the cards are unsuspended.
- **Tag safety**: archiving only ever adds `c2a/archived`. Your manual Anki tags and `c2a/cram` tags are preserved, and archived cards keep all their other tags.
- **Idempotent**: repeat syncs never re-suspend or re-tag an already archived card, so a card you manually unsuspend in Anki stays as you left it.
- **Opt-out**: disabling the setting (or lacking Pro) restores the legacy behavior where removed cards simply stay in Anki untouched.
- **Only removals archive**: unchecking a card in the preview or excluding it with a color filter never archives it — archiving happens only when the node, edge or canvas actually leaves the `.canvas` file.

Archived cards are easy to find in Anki's browser with `tag:c2a/archived`, and you can unsuspend them there at any time.

---

## 13. Privacy & Data Handling

- **Desktop only**: `isDesktopOnly: true`; mobile Obsidian is not used.
- **Local-only sync**: Canvas2Anki sends Anki sync requests solely to your configured local AnkiConnect URL (`http://127.0.0.1:8765` by default). Direct `.apkg` generation runs completely offline in-memory and writes only inside the vault.
- **Optional license verification**: external HTTPS calls go strictly to `https://api.polar.sh/v1/customer-portal/license-keys/*` and only when a license key is saved or managed. Unlicensed users make zero external network requests, and clicking an `obsidian://` link on a Pro card opens Obsidian locally without making network requests.
- **Zero telemetry**: no analytics, personal identifiers, hostnames, or vault contents are transmitted.
- **Non-destructive sync**: Canvas2Anki never deletes Anki notes. Removed canvas content either stays untouched (default) or is soft-archived — suspended and tagged `c2a/archived` — when the Pro soft-archive feature is enabled. Mapping state is stored locally in `<Vault>/.obsidian/plugins/canvas2anki/` (`sync-state.json` and `license-state.json`).
- **Pro tools in early access**: the QBank/exam tags and drawer and the cram builder are unlocked in early access and add no network calls beyond the local AnkiConnect endpoint; `c2a/cram` is a local Anki tag like any other.
