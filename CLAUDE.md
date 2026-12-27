# my-homepage

Bookmark manager web app hosted at homepage.romaine.life.

## Container Build Verification

Agent pods are not expected to have Docker. Do not report missing local Docker
as a blocker. Run available repo checks first (`ci-check` runs the suites' local
checks), then use PR CI as the container build gate: the web-app suite builds the
image and runs its `--self-test` on a pull request. Only a merge to `main` publishes,
pins and deploys an image.

**While CI is off** the image is made by hand and taken to `romainecr`: nelsong6/home-cluster's README, "A web
image by hand", has the steps (`image/make.sh romaine-life/my-homepage main try` only builds and tests it).

## Auth

Browser auth is handled by `auth.romaine.life`. A browser that has signed in before shows its saved bookmarks (`cached_bookmarks`) on every load whether or not auth answers: without a session they are read-only, the title bar says so, and `:login` signs in. auth.romaine.life is needed only to sync or edit (it is unreachable on networks whose DNS filter blocks it). A browser with no saved bookmarks and no session sees the normal playground tree with one `Login` leaf that opens `https://auth.romaine.life/sign-in/microsoft?callbackURL=<homepage>`. After the auth redirect returns to homepage, `frontend/auth.js` calls `https://auth.romaine.life/api/auth/token` with `credentials: include` and uses the returned JWT as the Bearer token for `fzt-frontend.home.romaine.life`.

- **Bookmark tree id = the JWT `sub`**: the tree is `<sub>-bookmarks`, derived directly from the auth.romaine.life token's opaque `sub`. No email->slug mapping, no human-readable slugs. Personal (`nelson@romaine.life`) → `e23pPWiNAUSAEMsxU6yEWrIiD2TnxZDf-bookmarks`; Engineered Arts (`n.romaine@engineeredarts.com`) → `i9ac64Hmr3yLKIvEr6BYSLBN64OVCU1M-bookmarks`. The visitor "switches profile" by signing in as the corresponding Microsoft account.
- **No legacy token path**: the `#token=` / `localStorage['homepage_jwt']` terminal-mint fallback was deleted (auth.romaine.life migration). The only token source is `GET auth.romaine.life/api/auth/token` (cookie-attached).
- **JWT claims**: `{ sub, email, name, role, iat, exp }`. fzt-frontend verifies the RS256 signature against `auth.romaine.life/api/auth/jwks`; the homepage uses only the opaque `sub` to pick the tree id.
- **Local dev port 3001**: the frontend dev server runs on port 3001 (`npx serve`). The shared API runs on port 3000.

## fzt Terminal Integration

Primary navigation is a fzt WASM terminal rendered in a `<pre>` element. The Go TUI runs in-browser via WebAssembly — all scoring, filtering, and rendering happens in Go; the JS side is stateless (forwards keyboard events, parses ANSI output, renders styled spans, handles row clicks).

Cross-repo references: scoring engine in `fzt/core/scorer.go` and `fzt/core/tree.go`; WASM bridge API in `fzt-terminal/cmd/wasm/main.go`; ancestor matching design (why bookmark names in different folders don't collide) in `fzt/CLAUDE.md` "Ancestor matching eliminates name collisions".

- **Layout**: Single-panel — fzt terminal fills the main content area. No side rail. The HTML tree only appears during edit mode (full-width). The old two-panel side-rail layout was removed.
- **Unified tree+search**: fzt starts in search mode (typing fills query, fzt.init kicks it off). Two explicit modes — search (magnifying-glass prompt, typing fills query) and normal (arrow prompt, cursor on tree, lowercase hjkl nav). Arrow keys or `` ` `` (backtick) enter normal mode; `/` returns to search preserving query, Backspace returns chopping the last query char. Enter, Right, and Space on a folder push scope; Shift+Enter universally commits the cursor's item. See `fzt-terminal/CLAUDE.md` "Keyboard model" for the canonical rule.
- **Scope as breadcrumb**: Enter, Right, Tab, or Space on a folder pushes scope. The folder name appears as greyed-out locked text in the prompt. Backspace/Escape on empty query pops scope. The tree expands the scoped folder in place — full hierarchy stays visible.
- **Unified prompt rendering**: Within `drawUnified`, `navMode` affects ONLY the prompt icon (arrow vs magnifying glass). All other rendering — breadcrumb, content area, cursor visibility, top match highlighting — is mode-independent, driven by `treeCursor`, `query`, `scope`, and `searchActive` state.
- **`:` palette commands**: Public commands are registered after WASM init; authenticated commands are registered via `fzt.addCommands()` only after `checkAuth` returns true. Current public entry: `ambience mode` (fade out homepage chrome and show only the ambience canvas until Escape). With saved bookmarks and no session: `login` (open auth.romaine.life sign-in). Current authenticated entries: `sync` (in-tab re-fetch via `triggerManualSync` → shows dot on diff, title-bar status otherwise; action string is `refresh` to dodge fzt-frontend's filesystem-backed `sync`), `edit` (enter HTML tree editor), `logout` (clear the saved bookmarks and the session, then reload), `copy yaml` / `paste yaml` (round-trip the tree through the clipboard).
- **Sync indicator + diff modal**: Fresh data that differs from `currentBookmarks` is swapped in automatically when the terminal is idle (see Background Fetch Model). Only while something would be lost is it stashed in `pendingBookmarks` behind a green dot (bottom-right), and it goes in the moment that ends. Clicking the dot opens a modal showing a git-style unified diff (hand-rolled LCS over YAML lines, Catppuccin +/−/ context coloring, DOS font) with Apply / Cancel buttons; Escape and overlay-click cancel. Apply swaps the tree in and runs `loadFzhBookmarks`. Bookmark `description:` fields round-trip through `bookmarksToYaml` + `cleanBookmarks` so description edits show up in the diff.
- **Click support**: Row `<div>` click handlers call `fzt.clickRow(row)` — fzt maps the visual row to a tree item. Folders push scope, leaves return URLs for navigation.
- **Data flow**: `bookmarks JSON → bookmarksToYaml() → fzt.loadYAML() → fzt.init(cols, rows)` — returns ANSI frames; `fzt.handleKey()` on each keystroke; `fzt.clickRow()` on mouse clicks
- **Keyboard routing**: All keys forwarded to fzt by default. Forwarding stops when `editMode` is active or focus is in an input/textarea/select.
- **Edit mode**: Swaps from fzt terminal to HTML tree editor (existing click-based UI, full-width). Save/cancel returns to fzt. `Shift+Enter` saves all edits (no inline form open); per-bookmark Enter confirms individual edits.
- **Modifier policy**: Shift is the only modifier — no Ctrl, Alt, or Meta bindings anywhere. See `fzt-terminal/CLAUDE.md` "Modifier policy" for the full rule and rationale.
- **Shared assets**: `fzt.wasm`, `fzt-terminal.js`, `fzt-terminal.css`, `fzt-web.js` — fzt-browser's npm package `@romaine-life/fzt-browser` (in `backend/package.json`), which the backend serves at the site root. `fzt-web.js` provides built-in Catppuccin Mocha palette, DOS font stack, and cursor config. `fzh-terminal.js` is a thin app-specific wrapper that only overrides `containerPadding` and `defaultCursorPos`.
- **CRT visual style**: Shared `fzt-terminal.css` provides scanlines, vignette, rounded corners, and cursor blink. CSS variables `--fzt-bg: #181825` and `--fzt-fg: #cdd6f4` override the defaults for Catppuccin theming. DOS font (Perfect DOS VGA 437) with font-smoothing disabled.
- **Fonts**: `PerfectDOSVGA437.ttf` (primary terminal font), `SymbolsNerdFontMono-Regular.ttf` (nerd font icons)
- **Script load order**: `wasm_exec.js` → `script.js` (module). `wasm_exec.js` must load before ES modules since it defines the global `Go` constructor.
- **Local dev**: `cd D:\repos\fzt && $env:GOOS="js"; $env:GOARCH="wasm"; go build -o D:\repos\my-homepage\frontend\fzt.wasm ./cmd/wasm`. Also copy `web/fzt-terminal.js`, `web/fzt-terminal.css`, `web/fzt-web.js` to `frontend/`.

## Ambience Integration

Ambient ambience overlay behind the fzt bookmark terminal. `<canvas id="ambience-canvas" data-ambience>` sits at the top of `<body>` (before `#app`). Canvas is `position: fixed; z-index: 0; pointer-events: none`; `#app` bumped to `z-index: 1`. `--fzt-bg` overridden to `transparent` under `body.ambience-on` so the shared ambience world mingles with terminal text — pixels appear in empty glyph space, text glyphs and cells with explicit bg render opaque on top. If the ambience JS fails to fetch, `body.ambience-on` is never set and the terminal keeps its Catppuccin bg — no broken render path.

Uses the shared auto-init client from the `ambience` repo, served from our OWN origin as a version-pinned vendored bundle (the same approach chess-tactics uses). Homepage is meant to be a full subscriber to the same authority stream as `ambience.romaine.life`: if ambience is open on one computer and homepage on another, both should show the same active effect, scene, config, and visible phase as closely as browser/network scheduling allows. Treat this like a clock-sync goal, not a decorative background. The client reads `snapshotData.Type` from the server, looks up the constructor in `AmbienceSim.effects[type]`, restores authoritative snapshots, and follows config/trigger/scene commands from `https://ambience.romaine.life/events`. Keystrokes captured on homepage are POSTed to `ambience.romaine.life/entropy` on a 2s throttle; the shared atmosphere's RNG drifts with user input.

- **Vendored runtime, not runtime-loaded**: `frontend/ambience/` holds a pinned snapshot fetched from `ambience.romaine.life` — `sim.js`, `client.js`, `wasm_runtime.js`, `wasm_exec.js`, and the FULL all-effects `ambience.wasm` (committed; ~6.5 MB), plus `manifest.json` recording the pinned sizes. `index.html` loads `/ambience/sim.js` + `/ambience/client.js` and sets `data-ambience-wasm-url` / `-wasm-exec-url` / `-runtime-url` on the canvas to the vendored copies, so NOTHING about the runtime is fetched from ambience's origin at page load — only the SSE stream (`/events`, `/snapshot`) points there. This replaced the old frozen `ambience-sim.js` / `ambience-client.js` copies, which were an ancient era (10 Hz / 200×100) that desynced against the current 60 Hz / 320×180 authority and mis-rendered effects.
- **Full wasm, not rain-scoped**: homepage subscribes to ambience's DEFAULT rotating world (bare paths), which can broadcast ANY effect — so it vendors `ambience.wasm` (all effects), unlike chess-tactics which vendors the rain-only `ambience-rain.wasm` for its single-effect `/chess` world. The connect-time capability handshake (`servedEffects` in each snapshot; client asserts `AmbienceSim.effects[name]` exists for each) fails loudly rather than mis-rendering if the vendored build ever drifts from what the world serves.
- **Re-vendoring**: run `npm --prefix frontend run vendor:ambience` (optionally `AMBIENCE_BASE=…` for a non-prod origin) after ambience ships a new client version, then commit the updated `frontend/ambience/`. A re-vendor changes `frontend/`, so its merge releases a new image.
- **Graceful absence**: if the vendored client fails to load, `body.ambience-on` is never set and the terminal keeps its Catppuccin bg — no broken render path.

## Storage

The static frontend reads and edits bookmarks through the authenticated home API at
`https://fzt-frontend.home.romaine.life/fzt/tree/<id>`. Tree ids are the JWT subject
plus `-bookmarks`; the API verifies auth.romaine.life's JWT before reading or writing.
Trees are versioned files in [Forgejo's romaine-life/at](https://forgejo.romaine.life/romaine-life/at),
`trees/<id>.json`, and every write is a commit there. A stale `baseVersion` returns 409.
The NAS service is deployed by fzt-frontend's `homesvc.json` (FORGEJO-6).

This app's Node server serves static assets only and does not read Cosmos DB.
Legacy Cosmos tree versions are preserved in at's `archive/cosmos-export.jsonl.gz`.

## Bookmark Ref System

Refs enable shared bookmarks across identities. A tree node can be `{ ref: "<ns>/<name>" }` — a pointer to another tree. Schema rule: if `ref` is present, no other non-metadata properties allowed. The ref's target owns its own `name`/`description` on its root.

### Read flow (GET /fzt/tree/:id)

1. API reads the latest `tree` doc for that id
2. `resolveRefs()` walks the tree — each `{ ref }` node is replaced with the referenced tree's contents, tagged `_ref` and `_refVersion`
3. Recursive: refs within ref contents are resolved (visited set prevents cycles, max depth 10)
4. Frontend receives fully expanded tree; `_ref`/`_refVersion` enable round-trip preservation

### Write flow (PUT /fzt/tree/:id)

1. Conflict check: `baseVersion` compared against latest version; 409 with `currentTree` + `currentVersion` if mismatch
2. `stripRefs()` walks the body — nodes tagged `_ref` collapse back to `{ ref: "<treeId>" }` pointers, losing any in-subtree edits
3. One-tree-per-PUT: edits made inside a resolved `_ref` subtree do NOT propagate to the referenced tree. The UI must issue a separate `PUT /fzt/tree/<refId>` using the captured `_refVersion` as `baseVersion` (tracked in [fzt-frontend#4](https://forgejo.romaine.life/ordos/fzt-frontend/issues/4))

### Frontend ref handling

- `script.js` `bookmarksToYaml()`: `_ref` nodes serialize as `- ref: "name"` (compact form). `fzh-terminal.js` copy does NOT handle refs — it only sees resolved bookmarks.
- `script.js` `cleanBookmarks()`: preserves `_ref` and `_refVersion` metadata through edits
- `script.js` `yamlToBookmarks()`: parses `- ref: "name"` lines
- HTML tree editor: ref folders shown with green linked-folder icon (`.ref-node` CSS class)

## Background Fetch Model

Cache-first rendering with non-blocking background sync. The user sees bookmarks instantly from localStorage; fresh data loads silently.

1. Load `cached_bookmarks` from localStorage, render immediately in fzt, before and regardless of the auth check
2. With a session, `refreshFromServer()` re-reads the tree in the background: at page load, whenever the tab becomes visible or focused, and every 30 s while visible (MYHO-2). It uses `fetchTreeStrict()`, which returns null on a 401 or an outage, so a lapsed session never reads as an empty list
3. If the tree differs from what is on screen and the terminal is idle (`isIdle()` in `fzh-terminal.js`: empty query, no scope, no prompt mode or `/` pop-up), `applySyncedBookmarks()` swaps it in at once
4. Otherwise (typing, scoped, edit mode, diff modal open) it waits in `pendingBookmarks` behind the green dot; a 1 s check applies it as soon as the terminal is idle again, and the dot still opens the diff for an early look
5. Edit mode is never refreshed underneath: it holds the merge base (`lastFetchedVersion` / `originalBookmarks`) for its save. Entering edit mode applies any pending tree first, so edits start from the version `lastFetchedVersion` names
6. A read older than the version already held (a save landed mid-read) is dropped
7. First-time users (no cache): background fetch applies directly
8. No session (auth unreachable or signed out): the cache stays on screen read-only; nothing is fetched

After a save, `pendingBookmarks` is cleared and the indicator hidden to prevent stale state.

## AT (fzt-automate) Convergence

The `fzt-automate` binary and the homepage web app both consume fzt-terminal, but they do not share bookmark data. The homepage reads `<sub>-bookmarks`; the at menu (`<sub>-menu`, read from fzt-automate's local cache) holds its own tagged copy of the bookmarks in its `links` folder, inline since the old `nelson-menu` v2 replaced its ref. A homepage bookmark edit therefore never reaches the at menu, and a bookmark commit starts no home-sync (AT-9 tracks making them one list; MYHO-2 tracks refreshing open lists on an edit). Sessions edit both trees with `menu-save` (`--bookmarks` for the homepage tree).

## Cosmos DB Direct Access

Settings and legacy data live in Azure Cosmos DB. Claude can query them directly via `az cli` + a read-only master key, bypassing the API's JWT auth.

- **Account**: `infra-cosmos-serverless` (defined in `infra-bootstrap/tofu/cosmos-serverless.tf`)
- **Resource group**: `infra`
- **Database**: `HomepageDB`
- **Containers**: `userdata` (settings + legacy per-user docs, partitioned by `/userId`). Bookmarks and the fzt trees moved to romaine-life/at (see Storage).
- **Endpoint**: `https://infra-cosmos-serverless.documents.azure.com:443/`

### Auth flow

1. Check `az account show` — if not logged in, run `az login` (browser popup, one click)
2. Get read-only key: `az cosmosdb keys list --name infra-cosmos-serverless --resource-group infra --type read-only-keys --query "primaryReadonlyMasterKey" -o tsv`
3. Query the Cosmos data plane using the key with HMAC-SHA256 auth headers (Python `urllib` + `hmac`). The `az cosmosdb sql query` subcommand does not exist in current az CLI — must use the REST data plane directly.

### Query details

- Resource link for queries: `dbs/HomepageDB/colls/userdata`
- POST to `https://infra-cosmos-serverless.documents.azure.com/dbs/HomepageDB/colls/userdata/docs`
- Headers: `Authorization` (HMAC token), `x-ms-date`, `x-ms-version: 2018-12-31`, `Content-Type: application/query+json`, `x-ms-documentdb-isquery: True`, `x-ms-documentdb-query-enablecrosspartition: True`
- Documents are keyed by `userId` + `type` (e.g., `type: "bookmarks"`, `type: "settings"`)

### Known tree ids

Bookmark/menu trees are keyed by the auth.romaine.life opaque `sub`:

- personal — `nelson@romaine.life` (role=admin), sub `e23pPWiNAUSAEMsxU6yEWrIiD2TnxZDf` → `…-bookmarks` / `…-menu`
- Engineered Arts — `n.romaine@engineeredarts.com` (role=user), sub `i9ac64Hmr3yLKIvEr6BYSLBN64OVCU1M` → `…-bookmarks`

The legacy slug ids (`nelson-bookmarks`, `nelson-ea-bookmarks`, `nelson-menu`) and the dead `nelson-r1` identity were retired in the auth.romaine.life migration. Old slug-keyed docs are deleted once the sub-keyed copies are verified.

## fzt Deploy Pipeline

CI comes from pipeline-templates' suites (its `fleet.json` entry). `fzt.wasm`, `fzt-terminal.js`, `fzt-terminal.css` and `fzt-web.js` come from the npm package `@romaine-life/fzt-browser` on Forgejo's registry, pinned exactly in `backend/package.json` and read with CI's sign-in (pipeline-templates `suites/README.md`, npm packages on Forgejo). Each fzt-browser release opens a take-up PR moving the version; anvil lands it, and that merge releases a new homepage image with its pin PR.

The image build writes `frontend/version.json` (the homepage's release version, the commit it was built from and the pinned fzt-browser release) so the CI dashboard can see which version is live.

## Change Log

### 2026-06-24

- **Ambience client vendored + pinned (fixes "weird effects")** — homepage was running a STALE hand-vendored ambience client (`frontend/ambience-sim.js` / `ambience-client.js`, a 10 Hz / 200×100 era) against the live 60 Hz / 320×180 authority, and fetching the WASM from `ambience.romaine.life` at runtime — both caused desync / mis-rendered effects. Migrated onto chess-tactics' vendored-client approach: new `scripts/vendor-ambience.mjs` fetches `sim.js`, `client.js`, `wasm_runtime.js`, `wasm_exec.js`, and the FULL `ambience.wasm` into `frontend/ambience/` with a `manifest.json` pinning sizes (committed). `index.html` loads `/ambience/sim.js` + `/ambience/client.js` and sets `data-ambience-wasm-url` / `-wasm-exec-url` / `-runtime-url` so the runtime loads from the vendored copy, not ambience's origin. Homepage subscribes to the rotating default world (bare paths), so it vendors the all-effects `ambience.wasm` (not chess's rain-only artifact); the connect-time `servedEffects` handshake validates capability. Deleted the old frozen copies + `scripts/sync-ambience.mjs` (sibling-repo file-copy sync); `package.json` `sync:ambience`/`check:ambience` → `vendor:ambience`. CI fingerprint path lists updated to track the `frontend/ambience` directory.

### 2026-04-18

- **Bookmarks migrated off Azure Blob Storage** — all bookmark data (per-user `bookmarks` + cross-identity `bookmarks-shared`) now lives in a new Cosmos container `HomepageDB.fzt-frontend-data` as append-only versioned docs. Route package signature: `bookmarksContainerClient` → `bookmarksContainer` (Cosmos). Same storage pattern as the AT menu. Blob container `homepageprofilepics/bookmarks` kept allocated as safety net pending verification, then torn down. Motivation: enable cross-service refs — the AT menu can now contain `{ ref: "bookmarks" }` that resolves at read time to the caller's homepage bookmarks (see fzt-terminal-routes ref resolver). Blob-backed isolation prevented that.
- **Ref convention** — shared refs in stored trees drop the `shared-` prefix (was `{ ref: "shared-google" }` in blob era, now `{ ref: "google" }`). The `shared-` marker was redundant — doc `type='bookmarks-shared'` already distinguishes.
- **Version conflict** — `_refVersion` is now an integer version number from the Cosmos doc, not a `lastModified` ISO string. Client/server compare by equality.

### 2026-04-05

- **Terminal-minted JWT auth** — eliminated all browser-side authentication (MSAL.js CDN, Microsoft login button, local username/password form, account dropdown, display toggle, logout button, avatar, Gravatar). Auth now happens entirely via the `at` command (`homepagelogin`), which reads identity config from `${PROFILE_DIR}/config/homepage.yaml`, fetches the JWT signing secret from macOS Keychain or Azure Key Vault, mints a 30-day JWT, and injects it into the browser. Frontend shows bookmarks if token exists, playground mode if not.
- **Cookie auth via one-time code exchange** — terminal mints JWT, exchanges it for a one-time code via `POST /auth/code`, opens browser at `/auth/callback?code=...` which sets an HttpOnly 30-day cookie and redirects to the frontend. No sensitive values in clipboard, localStorage, or visible URLs. Frontend uses `credentials: include` on all API calls. Added `/auth/logout` endpoint.
- **Bookmarks migrated to Azure Blob Storage** — bookmarks moved from Cosmos DB to a versioned blob container (`bookmarks`) on the existing `homepageprofilepics` storage account. The API routes package now reads/writes JSON blobs using `@azure/storage-blob` SDK via managed identity. Conflict detection uses blob `lastModified` timestamps. Blob versioning provides automatic history of every save.
- **Settings remain in Cosmos DB** — settings (background image URL, future customizations) stay in Cosmos DB (`HomepageDB`/`userdata` container). Background image applied on load via `document.body.style.backgroundImage`.
- **homectl folder** — moved Edit and Sync from green toolbar buttons into fzt bookmark actions (`homectl:edit`, `homectl:logout`). Toolbar buttons removed from HTML. Edit/save/cancel buttons remain hidden until edit mode activates.
- **YAML quoting** — `bookmarksToYaml()` now quotes `name` and `url` values to handle protocol URIs like `spotify:` that break unquoted YAML.
- **Bookmark name normalization** — spaces replaced with hyphens in `cleanBookmarks()` and the inline editor. Default new bookmark name changed from "New bookmark" to "new-bookmark". Space is reserved for scope-locking behavior.
- **Spotify control** — custom `spotify-ctl:` protocol handler using `Windows.Media.Control` API (Python `winrt` package) targets Spotify's media session specifically. Supports toggle, play, pause, next, prev. Registry protocol handler + Chrome/Edge `AutoLaunchProtocolsFromOrigins` policy configured via `init.ps1`.
- **desktop folder** — new top-level bookmark folder with `spotify/` subfolder (open, toggle, next, prev commands).
- **Cosmos DB direct access documented** — Claude can query Cosmos directly via `az cli` + HMAC-SHA256 auth headers. Resource group is `infra` (from `infra-bootstrap/tofu/main.tf`). `az cosmosdb sql query` subcommand does not exist — must use REST data plane. Nelson's primary userId identified and documented. Stale duplicate account deleted.
- **fzt nav/search unification** — Space on a folder in nav mode now pushes scope (was broken — typed space character). Right on a folder pushes scope (was expand-only). Enter, Right, Space all call `pushScope` on folders. Prompt bar rendering unified: `navMode` affects only the icon, not breadcrumb/content/cursor/highlighting. Removed italic name echo and `HideCursor` in nav mode.
- **Node icon spacing** — added 6px `margin-right` to `.node-icon` for clear separation between folder/file icons and labels in the HTML tree editor.
- **Notification hooks** — `Stop` and `PermissionRequest` hooks in `~/.claude/settings.json` play notification sound via PowerShell on every response and plan presentation. Removed manual notification instruction from Profile 1 CLAUDE.md.
- **fzt self-update** — added `fzt update` subcommand that downloads the latest release binary from GitHub for the current OS/arch and replaces the running executable.
- **Fixed "Loading fzt..." hang on empty/missing bookmarks** — `loadBookmarks()` in `fzh-terminal.js` checked `bookmarks.length === 0` and returned early, preventing fzt from ever initializing when the user had no saved bookmarks (empty blob container) or when the API returned a non-array. Removed the length guard, added `Array.isArray` coercion for object responses, and removed the `loadYAML` falsy early return so fzt always renders (empty tree is valid).

#### Resolved

- **Cookie auth endpoints** — `/auth/code`, `/auth/callback`, `/auth/whoami`, `/auth/logout` are live on the API. The publish → API lockfile gap was fixed with a new `dispatch.yml` speculative build workflow in the API repo.
- **Pipeline dependency diagram** — `/pipelines` route in infra-diagram shows the cross-repo pipeline dependency chain (fzt-terminal → my-homepage/fzt-showcase → api).

### 2026-04-06

- **Browser extension for Ctrl+T homepage** — New `extension/` directory containing a minimal Manifest V3 Chrome extension (`manifest.json` + `background.js`). Registers `Ctrl+Shift+H` as a keyboard shortcut via `chrome.commands` that opens `homepage.romaine.life` in a new tab. Works identically across Chrome, Chromium, and Firefox (WebExtensions API). Loaded as an unpacked extension in Chrome at `chrome://extensions`. Paired with an AutoHotkey script in `shell-config-profile-1` that remaps `Ctrl+T` → `Ctrl+Shift+H` in browser windows, so the net effect is `Ctrl+T` opens the homepage instead of a blank new tab. Solves the longstanding problem of Chrome's reserved `Ctrl+T` shortcut — browsers don't allow extensions to override it, so the OS-level remap intercepts the keypress before Chrome sees it.
- **Frontend-registered `:` commands** — Homepage commands (edit, logout, copy yaml, paste yaml) moved from fzt's hardcoded `commands.go` to `fzh-terminal.js` via `fzt.addCommands()`. Called after WASM init but before session start. Core fzt commands (version, update) are now nested behind `::` in the palette. This is the first use of fzt-core's new `FrontendCommands` API — each frontend owns its command list.

### 2026-04-08

- **Bookmark ref system** — cross-user shared bookmarks via blob storage pointers. A bookmark entry `{ ref: "shared-google" }` points to a separate blob. API resolves refs on GET (expands inline with `_ref`/`_refVersion` metadata), decomposes on PUT (writes edits back to source blobs, stores pointer in user blob). Version conflict detection on ref blobs. Schema rule: if `ref` present, no other properties allowed. Motivated by wanting the same Google bookmarks folder across nelson, nelson-ea, nelson-r1 identities.
- **Background fetch model** — cache-first rendering with non-blocking background sync. Page loads from localStorage cache instantly (works offline). `fetchBookmarks()` fires as a detached promise. If fresh data differs from cache, stashed in `pendingBookmarks` with green sync indicator (bottom-right dot). Click applies. Motivated by keeping fzt startup snappy — no network call blocks the first render.
- **YAML parser stripQuotes** — `yamlToBookmarks()` now strips surrounding quotes and unescapes backslash/quote sequences. Fixes round-trip corruption for protocol URIs like `spotify:`.
- **Ref-aware serialization** — `bookmarksToYaml()` serializes `_ref` nodes as `- ref: "name"` (compact form). `cleanBookmarks()` preserves `_ref`/`_refVersion` metadata through edits. `yamlToBookmarks()` parses `- ref:` lines. HTML tree shows ref folders with green linked-folder nerd font icon (`.ref-node` CSS class).
- **AT convergence** — documented plan for fzt-automate to share bookmark data via blob storage. AT's `syncbookmarks` fetches from the homepage API and writes to a local cache file referenced by root.yaml's `children:` file pointer mechanism.
