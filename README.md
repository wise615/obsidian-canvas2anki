# Canvas2Anki

Turn visual Obsidian `.canvas` concept maps into structured Anki flashcards via AnkiConnect without duplicate cards on re-sync.

## Features

**Free** works without a key. **Pro** needs a license key. What happens to existing cards without one is set out in [Without a license](docs/guide.md#without-a-license).

- **Five export paths** (mix and match per vault or per sync run):
  - **Edge Cloze** (Free, default): turns directed edges (`Source → Target`) into `Cloze` cards (`{{c1::Target}}`).
  - **Edge Basic** (Free): turns directed edges into `Basic` (`Front` / `Back`) cards.
  - **Highlight-to-Cloze** (Free, default): turns `==highlighted==` spans inside any text node (including isolated nodes) into sequential `{{c1::...}}`, `{{c2::...}}` clozes.
  - **Canvas Image Occlusion** (Pro): renders the canvas to a single content-hashed PNG (`c2a-<sha256>.png`) and hides each eligible node using Anki's built-in **Image Occlusion** note type (Hide One or Hide All) or an **Interactive click-to-reveal** overlay.
  - **Vault images, `![[…]]` embeds & callout occlusion** (Pro): `file` nodes pointing at `png`/`jpg`/`jpeg`/`webp`/`gif` and `![[image]]` embeds in text-node Markdown render the real vault image as `c2a-<sha256>` media instead of badges; text nodes painted over an image become per-callout Image Occlusion cards masked to that image's region (replacing their whole-canvas occlusion card), with `obsidian://` source links on card backs. Missing images surface as preview warnings, never sync failures.
  - **Pathway grouping** (Pro, off by default): detects medical-study patterns and groups them into single cards - labeled chains of 3+ nodes become one sequential `{{c1::}}…{{cN::}}` Cloze note in path order, drug star-hubs (a center with 3+ labeled spokes like MOA/Tox/Antidote) become one `Basic` card per spoke, and markdown tables inside text nodes become `Canvas2Anki Table` contrast cards. Consumed edges suppress their per-edge cards so FSRS Disperse Siblings separates the steps; nodes keep their Highlight-to-Cloze cards. Off by default so upgrading never silently replaces already-synced notes - opt in under **Settings > Canvas2Anki > Pathway grouping (Pro)** or per run in Preview-Sync. Chain cards can optionally use the **Canvas2Anki Chain** note type - one card per chain whose back reveals each step one-by-one (press `N` or tap **Next step**, `G` for all) via **Settings > One-by-one chain reveal (Pro)**. Without a license arrows make ordinary cards, and grouped cards already in Anki are left as they are.
- **Markdown & LaTeX fidelity**: converts Obsidian `$...$` / `$$...$$` math to Anki MathJax `\(...\)` / `\[...\]` before escaping Cloze `}}` braces, preserves code blocks, and renders rich HTML formatting.
- **Hierarchical `::` tags & flat decks** (Free): cards receive Anki-style `#C2A::Folder::Canvas::Outer::Inner` tags built from the vault path, canvas name, and nested groups; deck routing defaults to a single flat base deck (AnKing style) and can switch to `BaseDeck::Outer::Inner` subdecks with Pro.
- **Sync-as-suspended** (Free): optionally suspends cards of newly created or healed notes (and only newly spawned `{{cN::...}}` cloze siblings on update) so new cards wait in the queue; cards you unsuspend stay active on later syncs.
- **Managed tag pruning** (Free): re-syncs update only Canvas2Anki-owned tags (`#C2A::…` or optional legacy `canvas/…`), preserving manual Anki tags and foreign tags like `c2a/cram`.
- **Color filters** (Pro): include or exclude nodes and connected edges by Canvas preset (`1`–`6`), hex color (`#rrggbb`), or uncolored (`none`).
- **Renaming and moving canvases** (Free): rename or move a canvas, or a folder of canvases, and the next sync updates the same Anki notes, so your review history stays. A rename made outside Obsidian is taken over only when it is clear which canvas it was; see the [guide](docs/guide.md#12-renaming-and-moving-canvases).
- **Preview-Sync modal** (Free; the Image Occlusion and Pathway grouping toggles require Pro): inspect action counts (`Create`, `Update`, `Heal`, `Unchanged`, `Filtered`, `Model conflict`), toggle export paths for the current run (including Pathway grouping), preview Front/Back HTML and SVG occlusion overlays, and check/uncheck individual cards before writing to Anki (with offline dry-run estimates when Anki is closed).
- **Batch folder sync** (Pro): right-click any folder or use the folder picker command to sync all nested `.canvas` files in deterministic order with shared `sync-state.json` persistence.
- **Card-back visual mini-map** (Pro): each card back can carry a cropped 1-hop local graph SVG of the source canvas plus an `obsidian://` deep-link back to the source canvas or file it came from.
- **Direct `.apkg` package export** (Pro): write self-contained `.apkg` files (`collection.anki2` SQLite + `media` manifest + occlusion PNGs and vault image assets) without AnkiConnect running, ready to import into Anki Desktop or AnkiMobile.
- **QBank & exam-block tagging** (Pro): inline markers like `#UWorld::14203`, `#AMBOSS::Cardio`, `#AAMC::FL3`, `#NBME::31`, `#Block::…`, and `FA p.312` become `::qbank::`/`::block::` Anki tags on every export path, and a collapsible **Missed Questions & Resources** drawer on the card back lists the markers plus connected file (`obsidian://`) and link nodes.
- **AnkiMobile media optimizer & orphan sweep** (Pro): re-encodes `c2a-*` media down to a configurable max dimension (default 1200px) and JPEG quality before upload - PNG stays PNG, JPEG stays JPEG, and WebP is converted to PNG/JPEG for iOS-safe rendering - and appends responsive `max-width: 100%` image CSS plus dark-mode-safe styling to the card models Canvas2Anki uses. A **Clean up orphaned media files (Pro)** command previews `c2a-*` files no note or canvas still references and deletes only the ones you confirm, never touching non-`c2a` files or files referenced by unmanaged notes.
- **Filtered cram builder** (Pro; clearing the tag is Free): tag matching Anki cards with `c2a/cram` by scope (all cards, deck, folder tag prefix, or one canvas), extra tags, minimum lapses, leech status, and card colors - then open Anki's browser on the tag and copy the AnkiMobile-ready `tag:c2a/cram` Filtered Deck query. The tag survives re-syncs and can be cleared in one command.
- **Mastery panel** (Pro): a read-only ribbon/command panel that aggregates lapses, intervals, leech tags and suspended state for every synced note - bucketed Mature/Learning/Leech/Suspended with per-canvas and per-folder scopes - and opens the source canvas from each row.
- **Mobile-edit guard** (Free; **Pull into canvas** and **Strict** need Pro): before an update would overwrite fields changed outside Canvas2Anki (e.g. on AnkiMobile), the Preview modal flags the card and offers keep Obsidian version / pull mobile edits into the canvas (for cards where nothing would be lost) / skip; quick sync skips divergent cards instead of silently overwriting. Cards unchanged in Obsidian but edited in Anki get an **Edited in Anki** row in Preview (Pull into canvas / Overwrite with Obsidian / Leave, default Leave); a quick sync only adds one summary line such as "2 cards edited in Anki - open Preview to review". After updating from 0.1.0, which kept no copy of what it wrote, a card changed in Anki is left alone until you choose in the preview; see the [guide](docs/guide.md#mobile-edit-guard).
- **Optional Pro Licensing** ($19 one-time via Polar, up to 3 computers): paste your `C2A-...` key under **Settings > Canvas2Anki > Pro license** and press Return. A label, quotes or line breaks copied with it do not matter, and **Find my key** there opens [Polar's customer portal](https://polar.sh/yjk-labs/portal). All vaults on a computer share one of the three places, and a synced vault does not carry the license to another computer. Free a place with **Deactivate** or in Polar's customer portal. A validated license works offline for 14 days.

## Prerequisites

1. **Obsidian Desktop** (v1.5.1+)
2. **Anki Desktop** with the **AnkiConnect** add-on installed (code `2055492159`), running locally on `http://127.0.0.1:8765`.
   - Built-in native **Image Occlusion** modes require **Anki Desktop 23.10+**.
   - The **Interactive click-to-reveal overlay** mode works on older Anki versions by creating a `Canvas2Anki Occlusion` note type automatically.

## Installation

Canvas2Anki is in [Obsidian's plugin directory](https://community.obsidian.md/plugins/canvas-to-anki). Under **Settings > Community plugins**, click **Browse**, search for **Canvas2Anki**, then click **Install** and **Enable**. Obsidian finds later versions with **Check for updates** in the same place. If you have version 0.2.4 or earlier, read [how to update](#updating-from-024-or-earlier) first.

To install it by hand instead:

1. Download `main.js`, `manifest.json` and `styles.css` from the [latest release](https://github.com/wise615/obsidian-canvas2anki/releases/latest).
2. Copy all three into `<Vault>/.obsidian/plugins/canvas-to-anki/` (make the folder if it is not there yet).
3. Restart Obsidian, then switch on **Canvas2Anki** under **Settings > Community plugins**.

To update by hand from 0.2.5 on, replace those three files and restart Obsidian. Leave the other files in that folder: they record which card in Anki belongs to which canvas.

### Updating from 0.2.4 or earlier

The plugin's folder is now `canvas-to-anki`; before, it was `canvas2anki`. This once, update in this order:

1. Install the new one from the plugin directory, without enabling it yet. Or put the three files in a new folder, `<Vault>/.obsidian/plugins/canvas-to-anki/`, and restart Obsidian.
2. Under **Settings > Community plugins**, switch the old **Canvas2Anki** off. It is the one with the older version number. Do not uninstall it yet: that deletes its folder, and your record with it.
3. Switch the new one on.
4. Delete the old `canvas2anki` folder only after a sync looks right.

Once the new one has taken over, do not switch the old one on again: what it syncs then is missing from the new record.

The new folder takes over your settings and the record of your cards, so your cards, their review history and your license stay. Hotkeys you set for Canvas2Anki's commands have to be set again.

## Quick Start

1. Open **Settings > Canvas2Anki**, confirm the AnkiConnect URL (`http://127.0.0.1:8765`) and base deck (`Canvas2Anki`), and click **Test connection**.
2. Open a `.canvas` file and run **Sync active canvas to Anki** (or right-click a `.canvas` file or folder in the File Explorer).
3. Review the **Preview-Sync** modal and click **Sync N cards** (or run **Quick sync active canvas to Anki** / **Quick sync folder canvases to Anki** to sync immediately without the modal).

See the full [User & Setup Guide](docs/guide.md) for detailed configuration, LaTeX/Markdown rules, AnkiConnect CORS/Electron notes, and troubleshooting.

## Network & Privacy Disclosure

Canvas2Anki runs exclusively on desktop (`isDesktopOnly: true`) and uses **Optional Payments** (Free Core + $19 one-time Pro upgrade via Polar).

- **Local Anki sync**: sends HTTP POST requests solely to your configured local AnkiConnect endpoint (`http://127.0.0.1:8765` by default), including the media calls it uses for optimization and the orphan sweep (`getMediaFilesNames`, `storeMediaFile`, `deleteMediaFile`, `modelStyling`, `updateModelStyling`) - all local operations on your own collection.
- **Offline `.apkg` export**: direct package generation runs fully in-memory and writes only inside the vault - no network requests, even for Pro users.
- **Optional Pro license checks**: when (and only when) you enter a `C2A-...` Polar license key, the plugin sends HTTPS POST requests to Polar's public Customer Portal license endpoints (`https://api.polar.sh/v1/customer-portal/license-keys/activate`, `/validate`, and `/deactivate`) containing only your license key, organization/benefit IDs, activation ID, and, when activating, a label made of your system and the date, such as `Canvas2Anki on macOS, 2026-12-30` (`Canvas2Anki Desktop` if the system is unknown), so you can tell your activations apart. Unlicensed Free Core users trigger zero external network requests.
- **Pro tools**: pathway grouping, the QBank/exam tags and drawer, the cram builder, the mastery panel, pictures in text boxes, and the media optimizer, card CSS and orphan sweep add no network calls beyond the local AnkiConnect endpoint; `c2a/cram` is a local Anki tag like any other.
- **Zero telemetry**: Canvas2Anki collects no analytics, usage tracking, hostnames, vault contents, or account data, and stores its sync record inside `<Vault>/.obsidian/plugins/canvas-to-anki/` (`sync-state.json`). The license is kept on this computer, in Obsidian's own local storage, not in a vault.

## License & Source Code

Canvas2Anki is proprietary software and its source code is not published: the public repository, [wise615/obsidian-canvas2anki](https://github.com/wise615/obsidian-canvas2anki), distributes the compiled plugin and its documentation only. Free Core features are free to use; Pro features require a license key. See [LICENSE](LICENSE) for the full terms.
