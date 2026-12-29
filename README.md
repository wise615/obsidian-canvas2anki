# Canvas2Anki

Turn visual Obsidian `.canvas` concept maps into structured Anki flashcards via AnkiConnect without duplicate cards on re-sync.

## Features

- **Four export paths** (mix and match per vault or per sync run):
  - **Edge Cloze** (Free, default): turns directed edges (`Source → Target`) into `Cloze` cards (`{{c1::Target}}`).
  - **Edge Basic** (Free): turns directed edges into `Basic` (`Front` / `Back`) cards.
  - **Highlight-to-Cloze** (Free, default): turns `==highlighted==` spans inside any text node (including isolated nodes) into sequential `{{c1::...}}`, `{{c2::...}}` clozes.
  - **Canvas Image Occlusion** (Pro): renders the canvas to a single content-hashed PNG (`c2a-<sha256>.png`) and hides each eligible node using Anki's built-in **Image Occlusion** note type (Hide One or Hide All) or an **Interactive click-to-reveal** overlay.
- **Markdown & LaTeX fidelity**: converts Obsidian `$...$` / `$$...$$` math to Anki MathJax `\(...\)` / `\[...\]` before escaping Cloze `}}` braces, preserves code blocks, and renders rich HTML formatting.
- **Hierarchical `::` tags & flat decks** (Free): cards receive Anki-style `#C2A::Folder::Canvas::Outer::Inner` tags built from the vault path, canvas name, and nested groups; deck routing defaults to a single flat base deck (AnKing style) and can switch to `BaseDeck::Outer::Inner` subdecks with Pro.
- **Sync-as-suspended** (Free): optionally suspends cards of newly created or healed notes (and only newly spawned `{{cN::...}}` cloze siblings on update) so new cards wait in the queue; cards you unsuspend stay active on later syncs.
- **Managed tag pruning** (Free): re-syncs update only Canvas2Anki-owned tags (`#C2A::…` or optional legacy `canvas/…`), preserving manual Anki tags and foreign tags like `c2a/cram`.
- **Color filters** (Pro): include or exclude nodes and connected edges by Canvas preset (`1`–`6`), hex color (`#rrggbb`), or uncolored (`none`).
- **Preview-Sync modal** (Free; Image Occlusion toggle requires Pro): inspect action counts (`Create`, `Update`, `Heal`, `Unchanged`, `Filtered`, `Model conflict`), toggle export paths for the current run, preview Front/Back HTML and SVG occlusion overlays, and check/uncheck individual cards before writing to Anki (with offline dry-run estimates when Anki is closed).
- **Batch folder sync** (Pro): right-click any folder or use the folder picker command to sync all nested `.canvas` files in deterministic order with shared `sync-state.json` persistence.
- **Card-back visual mini-map** (Pro): each card back can carry a cropped 1-hop local graph SVG of the source canvas plus an `obsidian://` deep-link back to the source canvas or file it came from.
- **Direct `.apkg` package export** (Pro): write self-contained `.apkg` files (`collection.anki2` SQLite + `media` manifest + PNG assets) without AnkiConnect running, ready to import into Anki Desktop or AnkiMobile.
- **QBank & exam-block tagging** (Pro): inline markers like `#UWorld::14203`, `#AMBOSS::Cardio`, `#AAMC::FL3`, `#NBME::31`, `#Block::…`, and `FA p.312` become `::qbank::`/`::block::` Anki tags on every export path, and a collapsible **Missed Questions & Resources** drawer on the card back lists the markers plus connected file (`obsidian://`) and link nodes.
- **Filtered cram builder** (Pro): tag matching Anki cards with `c2a/cram` by scope (all cards, deck, folder tag prefix, or one canvas), extra tags, minimum lapses, leech status, and card colors — then open Anki's browser on the tag and copy the AnkiMobile-ready `tag:c2a/cram` Filtered Deck query. The tag survives re-syncs and can be cleared in one command.
- **Optional Pro Licensing** ($19 one-time via Polar, up to 3 devices): paste your `C2A-...` key under **Settings > Canvas2Anki > Pro license**; validated licenses cache locally for 14 days of offline study and can be deactivated or reset per device.

## Prerequisites

1. **Obsidian Desktop** (v1.5.0+)
2. **Anki Desktop** with the **AnkiConnect** add-on installed (code `2055492159`), running locally on `http://127.0.0.1:8765`.
   - Built-in native **Image Occlusion** modes require **Anki Desktop 23.10+**.
   - The **Interactive click-to-reveal overlay** mode works on older Anki versions by creating a `Canvas2Anki Occlusion` note type automatically.

## Installation

1. Install **Canvas2Anki** from Obsidian's Community Plugins directory (Settings > Community plugins > Browse), or download `main.js` and `manifest.json` from this repository's latest GitHub release.
2. Copy `main.js` and `manifest.json` into `<Vault>/.obsidian/plugins/canvas2anki/`.
3. Enable **Canvas2Anki** under **Settings > Community plugins** in Obsidian.

## Quick Start

1. Open **Settings > Canvas2Anki**, confirm the AnkiConnect URL (`http://127.0.0.1:8765`) and base deck (`Canvas2Anki`), and click **Test connection**.
2. Open a `.canvas` file and run **Sync active canvas to Anki** (or right-click a `.canvas` file or folder in the File Explorer).
3. Review the **Preview-Sync** modal and click **Sync N cards** (or run **Quick sync active canvas to Anki** / **Quick sync folder canvases to Anki** to sync immediately without the modal).

See the full [User & Setup Guide](docs/guide.md) for detailed configuration, LaTeX/Markdown rules, AnkiConnect CORS/Electron notes, and troubleshooting.

## Network & Privacy Disclosure

Canvas2Anki runs exclusively on desktop (`isDesktopOnly: true`) and uses **Optional Payments** (Free Core + $19 one-time Pro upgrade via Polar).

- **Local Anki sync**: sends HTTP POST requests solely to your configured local AnkiConnect endpoint (`http://127.0.0.1:8765` by default).
- **Offline `.apkg` export**: direct package generation runs fully in-memory and writes only inside the vault — no network requests, even for Pro users.
- **Optional Pro license checks**: when (and only when) you enter a `C2A-...` Polar license key, the plugin sends HTTPS POST requests to Polar's public Customer Portal license endpoints (`https://api.polar.sh/v1/customer-portal/license-keys/activate`, `/validate`, and `/deactivate`) containing only your license key, organization/benefit IDs, activation ID, and a generic `"Canvas2Anki Desktop"` label. Unlicensed Free Core users trigger zero external network requests.
- **Early-access Pro tools**: the QBank/exam tags and drawer and the cram builder are unlocked in early access and add no network calls beyond the local AnkiConnect endpoint; `c2a/cram` is a local Anki tag like any other.
- **Zero telemetry**: Canvas2Anki collects no analytics, usage tracking, hostnames, vault contents, or account data, and stores sync and license caches locally inside `<Vault>/.obsidian/plugins/canvas2anki/` (`sync-state.json` and `license-state.json`).

## License & Source Code

Canvas2Anki is proprietary software; the source code is not published in this repository, which distributes the compiled plugin and its documentation only. Free Core features are free to use; Pro features require a license key. See [LICENSE](LICENSE) for the full terms.

## Development

- `npm run dev` — watch and rebuild `main.js` with inline sourcemaps
- `npm run build` — build production `main.js`
- `npm run typecheck` — run `tsc --noEmit`
- `npm test` — run unit tests (`node --test`)
- `npm run test:e2e` — run loopback HTTP mock AnkiConnect end-to-end tests
- `npm run check` — run typecheck, build, unit tests, and E2E tests
