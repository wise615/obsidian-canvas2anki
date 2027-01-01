# Canvas2Anki User & Setup Guide

This guide covers setup, all five export paths, Markdown and LaTeX conversion, nested group subdecks, color filtering, the Preview-Sync modal, batch folder sync, the Pro mini-map/QBank/cram tools, the Pro AnkiMobile media optimizer and orphaned-media sweep, AnkiConnect Electron/CORS details, and privacy guarantees.

---

## 1. Prerequisites & AnkiConnect Setup

1. **Obsidian Desktop** v1.5.1 or newer (`isDesktopOnly: true`).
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

### Updating from 0.2.4 or earlier

Up to 0.2.4 the plugin's folder was `<Vault>/.obsidian/plugins/canvas2anki/`; it is now `<Vault>/.obsidian/plugins/canvas-to-anki/`. To update:

1. Install the new one from Obsidian's plugin directory (**Settings > Community plugins > Browse**), without enabling it yet. Or put `main.js`, `manifest.json` and `styles.css` in the new folder, `canvas-to-anki`, and restart Obsidian.
2. Under **Settings > Community plugins**, switch the old **Canvas2Anki** off. It is the one with the older version number. Do not uninstall it yet: that deletes its folder, and your record with it.
3. Switch the new one on.
4. Delete the old folder only after a sync looks right.

Once the new one has taken over, do not switch the old one on again: what it syncs then is missing from the new record.

The new folder takes over your settings (`data.json`) and the record of which card belongs to which canvas (`sync-state.json`), and leaves those two files in the old folder as they are. A file already in the new folder is never replaced. A `license-state.json` that 0.2.2 or earlier left in the old folder is removed once your license has moved out of it. Your cards, their review history and your license stay. Hotkeys you set for Canvas2Anki's commands have to be set again.

While the old Canvas2Anki is still switched on, the new one copies nothing and syncs nothing, and tells you to switch the old one off. It carries on by itself a few seconds after you have, without a restart.

---

## 2. Export Paths

The first four export paths toggle in **Settings > Canvas2Anki** and can be overridden for a single run inside the **Preview-Sync** modal. **Pathway grouping** is a Pro opt-in: it is off by default (so upgrading never silently replaces already-synced edge notes), enabled under **Settings > Canvas2Anki > Pathway grouping**, and can still be toggled per run in Preview-Sync. Each path uses an isolated key namespace in `sync-state.json`, so multiple paths can export from the same canvas without colliding or duplicating notes.

| Export path | Default | Anki model | Sync key pattern | Notes |
| --- | --- | --- | --- | --- |
| **Edge Cloze** | On | `Cloze` | `<path>::edge::<edgeId>` | Directed edges `Source → Target` cloze the target node. |
| **Edge Basic** | Off | `Basic` | `<path>::edge::<edgeId>` (or `::edge-basic::` if Edge Cloze is also on) | `Front`: `Source → [label] → ?`; `Back`: rendered `Target`. |
| **Highlight-to-Cloze** | On | `Cloze` | `<path>::node-cloze::<nodeId>` | Turns `==highlighted==` spans in any text node into `{{c1::...}}`, `{{c2::...}}`, including isolated nodes with no edges. |
| **Canvas Image Occlusion** | Off | `Image Occlusion` or `Canvas2Anki Occlusion` | `<path>::image-occlusion::<nodeId>` (`-click` / `::canvas`) | Renders the canvas once to `c2a-<sha256>.png`, uploads via `storeMediaFile` only if absent, and occludes eligible text nodes. |
| **Pathway grouping** | Off (Pro opt-in) | `Cloze` or `Canvas2Anki Chain`, `Basic`, `Canvas2Anki Table` | `<path>::pathway-chain::<edgeId>`, `::drug-hub::<centerId>::<edgeId>`, `::table-contrast::<nodeId>` | Groups labeled chains, drug star-hubs, and markdown tables into one card per pattern; consumed edges skip their per-edge cards while nodes keep Highlight-to-Cloze. |

### Pathway grouping (Pro)

Medical canvases organize facts as pathways, drug mechanisms, and comparison tables. With **Pathway grouping** on (off by default; enable it under **Settings > Canvas2Anki > Pathway grouping** or per run via the Preview-Sync toggle, with an active edge export path and the Pro entitlement), Canvas2Anki detects three patterns and emits one grouped card each instead of the per-edge cards they consume:

- **Chains** - a directed run of **3 or more** text nodes joined by labeled edges (the label acts as the step verb, e.g. `Glucose → [phosphorylated by] → Glucose-6-phosphate → [enter] → Glycolysis`). The whole chain becomes **one `Cloze` note**: `{{c1::…}} → [label] → {{c2::…}} → …` in path order, so Anki schedules one card per step and each card hides exactly one node while the step verbs stay visible (AnKing-style sequential reveal). Two-node edges never group - they stay regular edge cards. With **Settings > One-by-one chain reveal (Pro)** on, chain notes use the **`Canvas2Anki Chain`** note type instead: every step shares cloze `1`, so **one card** is scheduled per chain - the front hides every step as `[...]` with the step verbs still visible, and the back reveals the answers one-by-one in path order. Press `N` or tap the **Next step** button for the next step (works on phones), `G` for all; without JavaScript the back simply shows every answer. The note type is created automatically via `createModel`; because Anki cannot change a note's type in place, enabling this after chain cards already synced reports a note-type conflict until the old notes are removed.
- **Drug hubs** - a text node with **3 or more** distinct labeled spoke targets (e.g. a drug node pointing to `MOA`, `Toxicity`, `Antidote`). Each spoke becomes one `Basic` card (`Drug → [MOA] → ?` / answer on the back), and the spoke edges are consumed.
- **Tables** - the first GitHub-style markdown table inside a text node becomes one **`Canvas2Anki Table`** note (created automatically via `createModel`, idempotent across syncs). The Front shows the node's surrounding context with a `*(table)*` placeholder; the Back renders the table as HTML with column alignment.

Detection is conservative: only labeled, text-to-text, color-filter-allowed edges with non-empty text on both ends qualify; unlabeled edges, `<->` associations, chains that branch or merge, and tables inside fenced code blocks are ignored. Chain, hub and table nodes all keep their Highlight-to-Cloze cards; only the consumed edges lose their per-edge cards. Toggle **Pathway grouping** in the Preview-Sync modal to override the saved setting for a single run.

Grouping never costs you a card you study. An arrow card you already have is set aside (see section 14) only once Anki has the grouped card in its place. If Anki does not take the grouped card, or you leave it out in the preview, the arrow cards it would replace stay and keep updating, and a sync that Anki refused it in says so. With only **Edge Basic** on this is what happens to a drug box whose arrows you had synced: each drug card asks what its arrow card already asks, so Anki keeps the arrow card.

Without a license each arrow makes its own card and no table cards are made. Grouped cards already in Anki are left as they are: they are not changed and not archived.

With only **Edge Basic** on, an arrow out of a drug box asks exactly what its drug card asks, and Anki takes no second card like that. With grouping off or unlicensed, no arrow card is made: the sync and the preview say so, and the drug card stays in your reviews. It keeps its old answer, also if you change the answer on the canvas. If you change the box or the label, the arrow card is made.

### Image Occlusion Modes

Choose the mode under **Settings > Canvas2Anki > Image occlusion mode**:

1. **Native Anki Image Occlusion per node (Hide One)** (`native-io`, default):
   - Creates one `Image Occlusion` note per eligible text node using Anki's built-in `{{c1::image-occlusion:rect:left=...:top=...:width=...:height=...}}` syntax.
   - Supports per-node group subdecks, AnkiMobile, and Anki's built-in mask editor.
   - Requires **Anki 23.10+**.
2. **Interactive click-to-reveal overlay** (`interactive-click`):
   - Automatically creates the `Canvas2Anki Occlusion` custom note type once via `createModel`.
   - Clicking the amber mask (marked `?`) on the card front toggles reveal directly before showing the answer, and works on Anki versions prior to 23.10. The revealed region keeps a dashed outline so you can see where the answer sat.
   - The note type's look is set when it is first created; a `Canvas2Anki Occlusion` note type created by an earlier version keeps its earlier mask style.
3. **Native Anki Image Occlusion per canvas (Hide All)** (`native-io-hide-all`):
   - Creates one `Image Occlusion` note for the whole canvas with numbered masks (`c1..cN`, `:oi=1`) in the base deck.
   - The occlusion image carries a numbered badge at each masked region's top-left corner; the numbers match the `#1`, `#2`, … answers listed on the card back. Callout hide-all cards number their callouts the same way.

Every occlusion card's header adds a one-line prompt under the canvas or group name that says what to do in that mode, for example "Recall the text hidden under the box, then show the answer." The Preview-Sync modal draws masks opaque and marked `?`, the way the card front hides them.

### Vault images & callout occlusion

Pictures from your vault, `![[…]]` embeds and callout cards need a Canvas2Anki Pro license. Without one, `![[…]]` in a text box is plain text, as you typed it. A card already in Anki that would lose a picture this way is left as it is, see [Without a license](#without-a-license).


- **`file` nodes that point at images** (`png`, `jpg`, `jpeg`, `webp`, `gif`) are read from the vault via `readBinary` and rendered as the actual image - cover-cropped inside the node's color chrome - instead of the `FILE` badge, both in card rasters and in the whole-canvas occlusion PNG.
- **Callout occlusion**: a text node whose bounds sit inside or overlap an image `file` node's bounds (at least half its area covered, painted after the image) is treated as a callout. Each callout becomes its own Image Occlusion card (`<path>::callout-occlusion::<imageId>::<nodeId>`, or `::callout-occlusion-click::` / a single `::callout-occlusion::<imageId>` card under the other two modes) masked against a raster of just that image's region, uploaded as `c2a-<sha256>.png`. A callout whose image resolved gets only this image-region card - it is excluded from the whole-canvas occlusion set so the label is studied once; callouts on missing images still get whole-canvas cards. Card backs carry the callout's rendered text, an `obsidian://` link to the source image, the mini-map, and the QBank drawer when enabled. A callout with `==highlights==` still gets its normal Highlight-to-Cloze card too; without highlights it produces no plain text card.
- **`![[image.png]]` wiki embeds** in text-node Markdown render as `<img src="c2a-<sha256>.<ext>">` media references (Obsidian shortest-path links resolve by basename; `|300`, `|300x200` and `|50%` size suffixes and `|alias` work). Embeds inside code spans, math, or escaped `\![[…]]` stay literal. Non-image embeds like `![[Note#Heading]]` become `obsidian://` links when the vault name is known.
- **One note per label (Hide One and click-to-reveal)**: a box has one card in each mode, whether it is cut from a picture or hidden on the whole-canvas diagram. When a picture goes missing or comes back, or a box is moved onto, off or between pictures, the next sync updates the same note, so its review history stays. Labels that Canvas2Anki 0.1.0 made cards for keep their notes in the same way: at the first sync they become picture cards.
- **Hide All**: numbered cards are not moved between notes. Canvas2Anki records which boxes each Hide All note hides. A picture whose labels are on the canvas's note keeps them there; for a note made by 0.1.0, that is every box the canvas had. A picture whose labels are not on it gets a note of its own, including a picture you add later or one you left unticked the first time. A color filter does not change which note a box belongs to. A picture with its own note that cannot be read is left as it is until it can be read again. Moving a box onto or off such a picture yourself changes both notes, and a picture note with no box left counts as a removed card.
- **Missing images never fail a sync**: unresolvable file-node targets and embed targets are reported as preview warnings, the affected cards degrade to badges/plain text, and everything else syncs normally.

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
  - `![[…]]` wiki embeds resolve with Pro: image embeds become Anki media `<img>` references uploaded from the vault, and note embeds become `obsidian://` links. Without a license they stay as written. Embeds inside code, math, or escaped `\![[…]]` stay literal.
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

- **Suspend new cards on sync** (off by default) suspends the cards of newly created or healed notes after `addNote`. On updates it suspends only card ids that did not exist before `updateNoteFields` (newly spawned `{{c2::...}}`, `{{c3::...}}` cloze siblings).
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
- A label on a picture is filtered by its own color. The picture's color does not count.
- Filtering a card out does not archive it. An Image Occlusion Hide All card with every box filtered out is left as it is. Pathway, drug and table cards are the exception, see [soft archive](#14-soft-archive-deletion-safety-pro).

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
- **Per-run export toggles**: toggle Edge Cloze, Edge Basic, Highlight Cloze, Image Occlusion, or Pathway grouping for the current run without modifying saved Settings. Image Occlusion and Pathway grouping are locked without a license.
- **Kept** rows: without a license, a card whose update would take a picture off it is listed with the reason and is not written.
- **License changes**: if a license is activated, removed or expires while the dialog is open, the preview is built again, so check it before you sync. Your ticks and choices stay, rows that had nothing to do before are ticked, and a card edited in Anki that you had not decided about is set to leave Anki's text.
- **Per-card inspection**: view each card's resolved deck target (flat base deck or `BaseDeck::Outer::Inner` subdeck), hierarchical `::` tags, rendered Front/Back preview, and an inline SVG canvas thumbnail with the occluded node mask highlighted.
- **Routing & suspension summary**: the modal header shows the active deck routing mode, tag prefix, and whether new cards will suspend on sync; rows that will be suspended carry a **Suspends on sync** badge.
- **Selective sync**: check or uncheck individual actionable cards (`Create`, `Update`, `Heal`), then click **Sync N cards**.
- **Offline fallback & `.apkg` export (Pro)**: if AnkiConnect is unreachable, the modal still displays dry-run estimates from `sync-state.json` and disables the final sync button until Anki is running. Pro users can click **Export .apkg** (or run **Export active canvas to .apkg (Pro)** / **Export folder canvases to .apkg (Pro)**) to write a self-contained `.apkg` file directly into the vault for Anki Desktop or AnkiMobile import.

---

## 7. Card-Back Visual Mini-Map & Obsidian Links (Pro)

With **Canvas2Anki Pro** and **Card-back visual mini-map** enabled (on by default for Pro), every synced card back gains a compact **1-hop local graph**:

- A cropped inline SVG showing the card's anchor node plus its direct neighbours - the same vector style as the full-canvas export, but framed tightly around the local neighbourhood with the anchor highlighted by an amber `FOCUS` ring.
- An **`obsidian://` deep-link** back to the source: canvas cards link to `obsidian://open?vault=<vault>&file=<canvas>` to open the source canvas (the mini-map's amber `FOCUS` ring shows which node the card came from - Obsidian's URI handler cannot target a single canvas node); `file` nodes link to the note they point at, including `#heading` subpaths that jump straight to a heading or block.

The mini-map rides on the card's **Back Extra** field (or **Back** for Basic edge cards), needs no extra media upload, and is omitted entirely for free-tier syncs and for whole-canvas Image Occlusion (Hide All) notes, which have no single anchor node. Turn the toggle off in Settings to keep card backs text-only.

---

## 8. Direct `.apkg` Package Export (Pro)

- **Self-contained packages**: writes standard Anki `.apkg` ZIP archives containing a schema v11 `collection.anki2` SQLite database (`col`, `notes`, `cards`, `revlog`, `graves`), `media` JSON manifest, and deduplicated `c2a-<sha256>.png` files when Canvas Image Occlusion is enabled.
- **Exact AnkiConnect parity**: applies the same flat or nested subdeck routing, hierarchical `::` and optional legacy `canvas/<slug>` tags, initial card suspension, Markdown/MathJax rendering, Cloze ordinal card generation, duplicate-guard disambiguation, and card-back mini-maps as live AnkiConnect sync. Note GUIDs come from each card's key, so importing a new export updates the notes of the last one. The exceptions add new notes beside the old ones: a renamed or moved canvas, and a label that moved between the canvas diagram and a picture, which also happens once after updating from 0.1.0. Delete the old ones after importing.
- **No AnkiConnect needed**: generation runs fully offline in-memory, so `.apkg` export works even while Anki Desktop is closed - import the file into Anki Desktop or AnkiMobile yourself.
- **Configurable output folder**: configure **.apkg export folder** (Pro) in Settings, or leave it blank to save `<canvas>.apkg` alongside the source `.canvas` file (or `<folder>.apkg` inside the chosen folder).

---

## 9. QBank & Exam-Block Tagging, Card-Back Drawer & Cram Sessions (Pro)

The QBank tagging, the card-back drawer and the cram builder below need a Canvas2Anki Pro license. Without one, `#UWorld::14203` and the like stay in the card's text as written, and no tags or drawer are made. **Clear cram tag from Anki cards** works without a license, because it only removes what Canvas2Anki added.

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

- Tags nest under the same path as the card's canvas tags: `<prefix>::<vault folders>::<canvas name>[::<groups>]::qbank::<bank>::<ref>` - for example `#C2A::study::bio::glycolysis::qbank::uworld::14203`. Edge cards union the markers of both endpoint nodes plus the edge label; single-node cards carry only their own node's markers. All marker tags are managed tags recorded in `sync-state.json`, so re-syncs update and prune them like any other Canvas2Anki tag.
- Markers inside fenced code blocks, inline code, `$...$`/`$$...$$` math, link targets, and `\#` escapes are ignored - only what the card actually shows counts. `C#`, `#1`, `a#b`, and URL fragments never parse as markers.
- **Strip inline hashtags from stems** (Pro) (on by default) removes `#tag` and `#Bank::ref` tokens from card fronts/backs so stems stay clean; QBank markers remain listed in the card-back drawer. Non-tag hashes (`C#`, `#1`, `a#b`) and code/math content are untouched.

### Missed Questions & Resources drawer

When **QBank tags & card-back drawer** (Pro) is on (default), every card whose source text carries markers - or whose nodes connect to `file`/`link` canvas nodes - gets a collapsible section at the end of its back side (Back Extra for Cloze cards, Back for Basic and table cards, all five export paths):

```html
<details class="c2a-extra"><summary>Missed Questions & Resources</summary>…</details>
```

It lists each marker label (e.g. `UWorld 14203`, `FA p.312`, `Block: Cardio / Exam1`), `obsidian://open` links for connected file nodes (including `#heading` subpaths), and sanitized `http(s)` anchors for link nodes. `javascript:`/`data:`/`vbscript:` URLs never become links, all text is HTML-escaped, and cards with no markers or resources render no drawer.

### Filtered cram builder

The **Build cram session / filtered deck query** command opens a modal that tags the Anki cards you want to drill with `c2a/cram`, opens Anki's browser on that tag, and copies the Filtered Deck search query:

- **Scope**: all cards in the collection, one deck, a folder/tag prefix (every canvas under a vault folder shares the `<prefix>::<folder>` tag path, so picking `Study/Bio` matches `#C2A::Study::Bio::…` and nested folders), or a single canvas.
- **Filters**: extra Anki tags (comma-separated), minimum lapse count, leech cards only, card colors (red, orange, green, blue, pink, turquoise, purple), include suspended cards (off by default - suspended cards stay out), and replace previous cram tags (on by default).
- **What it does**: `findCards`/`cardsInfo`/`notesInfo` query live Anki state (lapses, leech, and color are filtered client-side because AnkiConnect v6 has no search fields for them), `removeTags` clears `c2a/cram` from notes outside the new match set (a build matching zero notes keeps the previous session and says so), `addTags` marks exactly the matched notes, `guiBrowse` opens `tag:c2a/cram`, and the modal shows the `tag:c2a/cram` query for copying.
- **Clear cram tag from Anki cards** removes `c2a/cram` everywhere in one step.
- `c2a/cram` is a foreign tag - `syncTags` never prunes it, so it survives every re-sync until you clear it or rebuild the session.

**Rebuilding a cram session for AnkiMobile or a Filtered Deck**: run the command again with your filters (replace mode makes the session exactly the new match set; a build matching zero notes keeps the previous one), then in Anki create or edit a Filtered Deck whose search is `tag:c2a/cram` - the copied query pastes straight into the Filtered Deck search box on both desktop and AnkiMobile. Choose *Resume* to keep the deck's scheduling or *Empty* for a fresh cram. Because AnkiConnect v6 has no `createFilteredDeck` action, Canvas2Anki deliberately stops at tag + browse + query copy rather than simulating deck creation. The same `tag:c2a/cram` search works inside AnKing-style workflows as an extra tag filter.

---

## 10. AnkiMobile Media Optimizer, Card CSS & Orphan Sweep (Pro)

Canvas2Anki uploads every image a card needs as `c2a-<sha256>` media through AnkiConnect. On large vault-image and occlusion-heavy decks those files can push Anki's media folder - and AnkiMobile sync - to sizes the phone handles poorly. The media optimizer, card CSS and orphan sweep below are **Canvas2Anki Pro** features.

### Media compression settings

Two settings under **Settings > Canvas2Anki** (Pro) control how `c2a-*` files are re-encoded before upload:

- **Media max dimension (px)** (default `1200`; `0` keeps original dimensions): images larger than this on either side are scaled down proportionally.
- **Media JPEG quality** (default `0.85`, clamped `0.1–1.0`): lossy quality for JPEG re-encodes. Higher values keep more detail; PNG stays lossless.

How each format is treated:

- **PNG stays PNG**, **JPEG stays JPEG** - the optimizer never converts a file into a different family.
- **WebP is converted to PNG or JPEG** before upload, because AnkiMobile's WebKit renderer handles those formats more reliably than WebP.
- Animated GIF, SVG, BMP, ICO and AVIF assets, and files the decoder cannot read, pass through untouched - optimization never fails a sync.
- An asset already within the size limits and in a safe format keeps its original bytes and content-hashed filename, so nothing re-uploads unnecessarily: `storeMediaFile` is only called when the hash actually changes.

### Responsive & dark-mode card CSS

On the first Pro-enabled sync Canvas2Anki appends a small responsive-image block to the card styling of the models it writes to (Basic, Cloze, Image Occlusion, the interactive `Canvas2Anki Occlusion` model, and the `Canvas2Anki Table` and `Canvas2Anki Chain` pattern models): `.card img` is capped at `max-width: 100%` with `height: auto` so wide rasters shrink to the phone screen, and `.nightMode img` gets a subtle brightness adjustment so images stay readable in Anki's dark theme. The block is marked with a `/* canvas2anki-responsive-media */` comment and appended **after** your existing CSS, so it never overwrites your own rules; once present it is never duplicated, and a model that does not exist yet is skipped without error.

### Orphaned media sweep

Over time, media files left behind by deleted canvases or replaced images accumulate in the collection's media folder. **Clean up orphaned media files (Pro)** (command palette) scans the media folder and lists every `c2a-*` file that nothing references:

- A file is **kept** if any Anki note field still references it - including notes Canvas2Anki did not create - or if a `.canvas` file in the vault would produce it on the next sync.
- The preview lists only `c2a-*` orphan filenames; nothing is deleted until you check the ones to remove and confirm. Files not matching the `c2a-<hash>` pattern and files referenced by unmanaged notes are never listed or touched.
- Deletion goes through AnkiConnect's `deleteMediaFile`, one call per file, and reports any per-file failures without aborting the rest.

---

## 11. Batch Folder Sync Safety

- Folder sync recursively discovers all `.canvas` files under the chosen folder and sorts them deterministically by normalized vault path.
- `sync-state.json` is loaded once at the start of the batch and flushed safely whenever cards are created, updated, or healed, including partial flushes if a file fails mid-sync.
- Malformed `.canvas` files are reported per file without aborting valid canvases in the same batch, and an aggregated Obsidian Notice summarizes `succeeded/total` canvases and card counts.

---

## 12. Renaming and Moving Canvases

Rename or move a canvas, or a folder of canvases, and the next sync updates the same Anki notes, so your review history stays. The card backs, links and tags change to the new name, which is why the sync reports those cards as **updated**.

- **In Obsidian, with the plugin on:** nothing to do.
- **Somewhere else** (Finder or Explorer, git, another device, plugin turned off, or an earlier version of Canvas2Anki): the next preview or sync of the canvas recognises it by the ids Obsidian gives its boxes and arrows. It takes over the old cards only when it is clear which canvas this was.

Canvas2Anki takes over nothing, and treats the cards as new, when after an outside rename:

- another canvas has as good a claim, for example because you also made a copy (a blank template, or a canvas from it filled with something else, has none);
- two missing canvases fit equally well;
- fewer than half of its cards are unchanged. A card counts as unchanged when what it asks and answers is as Canvas2Anki last wrote it, or as the note reads in Anki: the text of an arrow, highlight, pathway or drug card, the text and table of a table card, the hidden words of an Image Occlusion card, and for a card cut from an image, the image too. This is also how two canvases made from one template are told apart. A whole-canvas Image Occlusion card is compared by its hidden words alone, because any edit redraws the picture.

If a preview shows **Create** for cards you already have, do not sync yet: give the canvas its old name back, then rename it inside Obsidian.

Also worth knowing:

- **Copies are not renames.** While the original file exists, its notes stay with it. What the copy adds depends on the card:
  - Table and Image Occlusion cards are always added as new notes.
  - Arrow, highlight, pathway and drug cards that read exactly like the original's are turned down by Anki when you sync the copy by itself. A folder sync that includes both adds them as second notes if the copy's name sorts after the original's and their backs differ: cloze cards always name the canvas on the back; Basic cards do when the card-back mini-map is on.
- **Kinds that are switched off:** only the cards a sync makes are taken over. The others are looked at when you switch their kind on again, so after an outside rename, sync once with your usual settings.
- **Taking the name of a deleted canvas:** the canvas you renamed keeps its own cards. Where both had a card for the same box or arrow (canvases from one template), the deleted canvas's card steps aside and shows as **(replaced)** in the mastery panel. All the deleted canvas's cards stay in Anki and are treated as removed cards.
- **Another file extension:** a canvas renamed to something other than `.canvas` counts as removed until it is a `.canvas` again.
- **Moved out of a folder you sync:** after an outside move, a folder sync with soft archive of the old folder suspends the cards until you sync the canvas where it is now, which restores them.
- **Removed cards:** after an outside rename, cards whose arrows or boxes you had already removed stay recorded under the old name. Bringing one back later may create a new card.
- **`.apkg` export:** an export identifies cards by the canvas's name, so importing an export of a renamed canvas adds new notes beside the old ones. Syncing through AnkiConnect does not. The same is true once for labels drawn on pictures, if you imported them from a 0.1.0 export: delete the old notes after importing.
- **Second copies from an earlier version:** if a sync after a rename already made a second copy of a card, Canvas2Anki keeps updating the copy. The first note, with its review history, stays in Anki and no longer updates; a folder sync with soft archive suspends it if the old name was inside that folder. The cards Anki turned down as duplicates reconnect with their history at the next sync. To go back to the first note: before you update the plugin, give the canvas its old name and folder back and sync; after updating, switch Canvas2Anki off, rename the canvas back, switch it on and sync. Do not rename it back inside Obsidian with the plugin on, because the copy then takes the first note's place. Check that the older note shows your latest text, then delete the copy.

---

## 13. Pro Licensing & Offline Grace

Canvas2Anki follows Obsidian's Optional Payments model:

- **Free Core**: single-canvas sync, Edge Cloze, Edge Basic, Highlight-to-Cloze, `#C2A::` hierarchical tags (plus optional legacy `canvas/<group>` tags), Flat base deck routing, Sync-as-Suspended, renaming and moving canvases, the Preview-Sync modal, the mobile-edit guard that protects what you typed in Anki (**Warn** or **Off**), and **Clear cram tag from Anki cards** work without any license key or external network requests.
- **Canvas2Anki Pro ($19 one-time, up to 3 computers)**: unlocks Canvas Image Occlusion (whole-canvas and callout cards), pictures and note links in text boxes, Pathway, drug and table cards with one-by-one reveal, Group-to-Subdeck routing, Color-rule filtering, Batch folder sync, the Card-back visual mini-map & `obsidian://` deep-links, Soft-archive deletion safety, Direct `.apkg` package export, QBank tags and the card-back drawer with hashtag stripping, the cram builder, image shrinking, card CSS and the leftover-media cleanup, the mastery panel, and **Pull into canvas** and **Strict** in the mobile-edit guard.
- **Activating a key**: open **Settings > Canvas2Anki > Pro license**, paste the key you got after buying Pro (it starts with `C2A`), and press Return or click **Activate**. A label such as `License key:`, quotes, spaces, line breaks or lower case copied with it do not matter. Pro works at once, without a restart.
- **Lost your key?** **Find my key** opens [Polar's customer portal](https://polar.sh/yjk-labs/portal).
- **If activating does not work**, the message below the field says why and what to do, and what you typed stays: the key is incomplete or unknown, all 3 computers are in use (free a place in the portal), Polar cannot be reached (check your connection), something on this network answered instead of Polar, such as the block page of a school or hospital web filter (try another network), or the key was revoked.
- **Computers and vaults**: one key works on up to 3 computers. All vaults on a computer share one of those places, so enter the key once per computer. The license stays on the computer: it is not saved in a vault, and syncing a vault does not copy it. In Polar's customer portal each place is listed by system and date, such as `Canvas2Anki on macOS, 2026-12-30`.
- **What is sent**: your key, the organization and product IDs, the activation ID and, when you activate, that label. No computer or user name.
- **Offline grace caching**: validated Pro licenses stay active offline for up to 14 days. Canvas2Anki asks Polar again about once a day, at startup and while Obsidian stays open, and as soon as a lost connection returns. If Polar answers that the key was revoked or this computer's place was freed, Pro switches off at once. An answer that is not Polar's, such as the block page of a school or hospital web filter, counts as being offline.
- **Deactivate & Reset**: click **Deactivate** while online to free this computer's place, or free any place in Polar's customer portal (for a computer you no longer have). After **Deactivate** or **Reset locally**, Pro stays off on this computer until you enter a key again. If **Deactivate** cannot reach Polar, **Reset locally** appears: it clears the key from this computer without telling Polar, so the place stays in use until you free it in the portal. It also appears if the saved license cannot be read.

### Without a license

This applies before you buy Pro and after a license is removed or expires. Some of these tools worked without a key before 1.0.0. A sync of one canvas says what it left out for want of Pro: image occlusion, group subdecks, color filtering, pathway grouping and **Strict** if your settings ask for them, and QBank tags and pictures or note links if this canvas would have had them. It does not mention the mini-map or soft archive, which are on by default.

- **Text you typed in Anki is still protected.** The mobile-edit guard works as **Warn**, also if **Strict** is saved; the saved setting is not changed, and a saved **Off** stays off. A quick sync leaves such a card alone, and the preview shows both texts with **Leave** and **Overwrite with Obsidian**.
- **Pictures stay on your cards.** A card that shows a picture from a text box, and would get the `![[…]]` text in its place, is left as it is, with everything else on it. The sync says how many, and the preview shows which and why. If you take the picture out of the box yourself, the card updates as usual. With a license it updates again.
- **Grouped pathway, drug and table cards stay as they are** in Anki. They no longer update, and each arrow gets an ordinary card. Cards that soft archive had set aside, such as the arrow cards that grouping replaced, are restored by the next sync.
- **Other cards are written without what only Pro adds**, at the next sync, even if you did not change the canvas: the mini-map and the QBank drawer leave the back, QBank tags are removed, `#hashtags` return to the text, and a note link stays as the `![[Note]]` text you typed. With a license the next sync puts them back.

---

## 14. Soft-Archive Deletion Safety (Pro)

With **Soft-archive removed cards** enabled and a valid Pro license, Canvas2Anki never leaves orphaned cards behind when your canvas changes:

- **Removed nodes**: deleting a node or edge from a `.canvas` file suspends its synced Anki cards and tags the note `c2a/archived` on the next sync.
- **Deleted canvases**: deleting a `.canvas` file archives its cards the next time you sync the folder (or vault root) it lived in. Cards for canvases outside the synced scope are never touched. A renamed or moved canvas is not a deleted one; see section 12.
- **Unreadable canvases**: a `.canvas` file that cannot be read or parsed during a folder sync is reported as a file error, and its cards are left alone, not suspended and not archived.
- **Recovery**: re-adding the node or canvas restores the cards on the next sync - the `c2a/archived` tag is removed and the cards are unsuspended. Restoring needs no license and works with the setting off. It unsuspends every card of the note, also one you had suspended yourself before it was archived.
- **Tag safety**: archiving only ever adds `c2a/archived`. Your manual Anki tags and `c2a/cram` tags are preserved, and archived cards keep all their other tags.
- **Idempotent**: repeat syncs never re-suspend or re-tag an already archived card, so a card you manually unsuspend in Anki stays as you left it.
- **Opt-out**: with the setting off, or without Pro, removed cards are not archived and simply stay in Anki untouched.
- **Only removals archive**: unchecking a card in the preview or excluding it with a color filter never archives it - archiving happens only when the node, edge or canvas actually leaves the `.canvas` file. With **Pathway grouping** on, the exception is a pathway, drug or table card: filtering one of its boxes ungroups it, and the grouped card is archived until the filter lets it through again.

Archived cards are easy to find in Anki's browser with `tag:c2a/archived`, and you can unsuspend them there at any time.

---

## 15. Mastery Panel & Mobile-Edit Guard

### Mastery panel (Pro)

- Open it from the ribbon icon or the **Open mastery panel** command. It is read-only: it never writes to Anki or the vault.
- The panel aggregates AnkiConnect `cardsInfo` (intervals, lapses, reps, queue, suspended) and `notesInfo` (tags) for every note Canvas2Anki has synced, matched through `sync-state.json` noteIds.
- Cards are bucketed **Mature** (a non-suspended review card with interval ≥ 21 days), **Learning** (other active cards), **Leech** (the note carries Anki's `leech` tag), and **Suspended** (the note has suspended cards). A note can appear in several buckets.
- Scopes: **All synced notes**, one entry per synced canvas, and one per vault folder expressed as its `#C2A::folder::…` tag prefix.
- Each row shows lapse/interval totals, leech and suspended badges, and an **Open canvas** button that opens the source `.canvas` in a new tab and best-effort highlights the node (node-level highlight uses Obsidian's internal canvas API and may be a no-op; edge cards always open the canvas file).
- **Mastery panel refresh** in Settings chooses manual refresh or every 1, 5, or 15 minutes while the panel is open.

### Mobile-edit guard

The guard is free. **Pull into canvas** and **Strict** need Pro; without a license **Pull into canvas** is shown as needing Pro, and a saved **Strict** works as **Warn**.

- Every note write records a per-field snapshot (`lastSyncedFields`) in `sync-state.json`, and the next sync compares Anki with it. Anki stores text in composed form (NFC), with plain line ends and without control characters; a difference of only that kind is not an edit.
- When a canvas change would update a note whose live Anki fields diverged from that snapshot - typically an edit made on AnkiMobile - the Preview modal flags the card **Changed outside Canvas2Anki** with per-card choices:
  - **Keep Obsidian version** (default): overwrite the mobile edit with the canvas content.
  - **Pull mobile edits into Obsidian**: offered only when the divergent field maps cleanly onto one canvas text node (`node-cloze` `Text`, or `edge-basic` `Back` → the edge's target node). The node text is rewritten from the mobile field - plugin-appended blocks like the mini-map and QBank drawer are stripped first, math delimiters are restored to `$...$`/`$$...$$`, resolved `![[…]]` image embeds return to their source embed text where the field's `<img>` media reference stood (through the sync's resolved-image map, so alias and size survive - including the media optimizer's re-encoded file names), and inline `#hashtag`/`#Bank::ref` markers the node carried are re-appended (they never reach the Anki field, so the round trip cannot carry them) - then synced normally. When hashtag stripping is not in effect - the **Strip inline hashtags** setting off, or **QBank tags & card-back drawer** off (the extractor only strips when the tag/drawer record exists) - the tokens do reach the field, so a missing one counts as a real mobile deletion. Cards whose content mixes several canvas elements offer only keep/skip. Pull is also not offered when it would lose something: a pasted picture, audio or video, a table, underlining, colored or superscript text, a link to a note, text typed inside the mini-map, or anything else that the pulled text would not render back to (`==words==` typed in Anki counts as a highlight). A pull does nothing if the note changed after the preview read it.
  - **Skip**: leave the card out of this sync; its state keeps the old hash so the divergence is flagged again on the next preview.
- **Cards made by 0.1.0**: that version kept no snapshot, only a hash of what it wrote. A note whose fields still give the hash was not edited and updates as usual. Any other is left alone, by every kind of sync, until you decide. The preview shows each field that differs, as Anki holds it and as the new card would have it, and cannot say which part you changed. **Leave** is selected to begin with; **Overwrite with Obsidian** writes the new card. **Pull into canvas** is offered for some cards only: the card must still be what 0.1.0 wrote, because otherwise Anki's text holds the old rendering and pulling could write that into your canvas, and the canvas must be able to keep everything in the field. To keep what you typed and get the new card, copy your text in Anki, choose **Overwrite with Obsidian**, then paste it back. When Anki already holds the new card, nothing is asked. A card with unusual characters (letters stored in two parts, control characters from pasted text) whose text has since left the canvas may be asked about although you never edited it. Like any card left alone, it is asked about until you choose, and gets no changes from the canvas while it is left.
- **Unchanged cards edited in Anki**: a card whose Obsidian content has not changed but whose live Anki fields diverged from the snapshot gets an **Edited in Anki** row in Preview with **Pull into canvas**, **Overwrite with Obsidian** and **Leave** (default). Pull rewrites the canvas node and re-snapshots the card in the same run; Overwrite writes the canvas fields to Anki; Leave changes nothing and never re-baselines, so the row returns on every Preview until pulled or overwritten. When the rendered fields already equal the live fields (for example after copying the edit into Obsidian by hand) the snapshot is refreshed silently. Cards whose content cannot be mapped back to one canvas node offer only Overwrite or Leave.
- **Quick sync never silently overwrites**: with no preview resolutions, divergent cards are skipped and the summary notice reports `N mobile-edit conflicts skipped`. Unchanged cards edited in Anki are never skipped or blocked; the notice adds one line, `N cards edited in Anki - open Preview to review`.
- **Mobile-edit guard strictness** in Settings: **Warn** (default - only reviewer-facing content fields count; what is protected is the card's text: generated fields like the occlusion mask, image reference and header are ignored, so a changed header or moved masks are overwritten when the card updates), **Strict** (every difference in a field Canvas2Anki wrote counts, generated ones included), or **Off** (pre-F5 overwrite behavior). Fields the note type carries but Canvas2Anki never writes are never counted - a sync cannot overwrite them.

---

## 16. Privacy & Data Handling

- **Desktop only**: `isDesktopOnly: true`; mobile Obsidian is not used.
- **Local-only sync**: Canvas2Anki sends Anki sync requests solely to your configured local AnkiConnect URL (`http://127.0.0.1:8765` by default). Direct `.apkg` generation runs completely offline in-memory and writes only inside the vault.
- **Optional license verification**: external HTTPS calls go strictly to `https://api.polar.sh/v1/customer-portal/license-keys/*` and only when a license key is saved or managed. Unlicensed users make zero external network requests, and clicking an `obsidian://` link on a Pro card opens Obsidian locally without making network requests.
- **Zero telemetry**: no analytics, personal identifiers, hostnames, or vault contents are transmitted.
- **Non-destructive sync**: Canvas2Anki never deletes Anki notes. Removed canvas content either stays untouched (default) or is soft-archived - suspended and tagged `c2a/archived` - when the Pro soft-archive feature is enabled. Mapping state is stored locally in `<Vault>/.obsidian/plugins/canvas-to-anki/` (`sync-state.json`). The Pro license is kept on this computer, not in a vault.
- **Pro tools**: the QBank/exam tags and drawer, the cram builder and the mastery panel add no network calls beyond the local AnkiConnect endpoint; `c2a/cram` is a local Anki tag like any other.
