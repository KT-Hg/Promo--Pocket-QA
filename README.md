# Promotional Page — Pocket QA

A marketing landing page that shows the **real extension popup UI**
(100% fidelity) as a **static preview**, with no extension installed. Only tab
switching and the theme toggle are interactive; every other control is seeded
with demo data and shown for display only.

The page and its twelve feature guides are **bilingual (EN/VI)** and follow the
look and layout rules of the author's portfolio (`kt-hg.github.io`): one section
per screen, nothing moves when the language or theme switches, and the language
and theme a visitor picks there carry over here (same `localStorage` keys, same
origin) — see "Layout rules" below.

This is a **standalone repository**. It does not depend on the extension repo at
runtime — the few extension files the preview needs are **vendored** under
[`vendor/`](vendor/) so the page can be cloned, opened, or deployed anywhere.

## Keeping the demo in sync with the extension (the "rule")
The preview reuses a **vendored snapshot** of the extension UI. Two steps:

| Step | Command | When |
|------|---------|------|
| 1. Pull latest extension source into `vendor/` **and** regenerate the demo | `node update-vendor.mjs` | After the extension's popup UI changes |
| 2. Regenerate `popup-demo.html` from the current `vendor/` snapshot only | `node sync-from-source.mjs` | After tweaking the generator (no extension needed) |

What gets vendored (by `update-vendor.mjs`):

| Vendored file | From the extension repo | Used by |
|---------------|-------------------------|---------|
| `vendor/popup/*.css`   | `css/popup/*.css` — every stylesheet `popup.html` links (`01-base.css` … `12-switch-blocks.css`), verbatim | `popup-demo.html` links each one, in the same order as `popup.html` (the real stylesheets → pixel-perfect) |
| `vendor/popup.html`    | `popup.html`        | source markup the demo is generated from |
| `vendor/icon128.png`   | `icons/icon128.png` | `index.html` favicon / logo |
| `vendor/version.txt`   | `manifest.json` → `version` | stamped into the demo as `<meta name="ext-version">`; `demo.js` fills the Settings › Version card from it. `update-vendor.mjs` also rewrites the version in both page footers, and `minimum_chrome_version` into "Chrome 109+" / the FAQ. The Version card and footers then swap in the live Chrome Web Store version at runtime (via shields.io), so this is only their fallback. |

- **The stylesheet list is read from `popup.html`'s `<head>`**, not hard-coded:
  `update-vendor.mjs` copies whatever it links under `css/` (and clears
  `vendor/popup/` first, so a file the extension dropped doesn't linger), and
  `sync-from-source.mjs` repoints each `<link>` at its `vendor/` copy. A
  stylesheet added, removed or renamed in the extension needs no script change;
  anything else in the `<head>` changing still fails the sync loudly.
- **Behaviour (`popup/*.js`) is NOT mirrored.** `demo.js` is a STATIC preview, not
  a sandbox. After a markup change `sync-from-source.mjs` prints control ids not
  referenced in `demo.js` — that's expected (they're display-only, neutralised by
  a capture-phase guard), **not** a TODO.
- `popup-demo.html` is **auto-generated** — never hand-edit it; edit the source and re-run the sync.

### Where the extension repo lives
`update-vendor.mjs` finds the extension repo via (first match wins):

1. CLI arg — `node update-vendor.mjs "D:/path/to/Pocket QA"`
2. Env var — `EXT_REPO="D:/path/..." node update-vendor.mjs`
3. Default — `../01-extension` (sibling folder on this machine)

## Why it's pixel-perfect
The popup demo **reuses the extension's actual stylesheets** (vendored as
`vendor/popup/*.css`, linked in the same order) and the exact markup from `vendor/popup.html`. Nothing was
re-implemented in CSS, so the demo can never visually drift from the shipped
product. Only the *behaviour* is mocked (the real popup needs `chrome.*` APIs
that don't exist on a web page).

## How to run
Just open `index.html` in any modern browser (Chrome, Edge, Firefox, Safari) —
no build step, no server required:

```
index.html        ← open this
```

> Tip: some browsers restrict `file://` iframes. If the embedded popup doesn't
> load from disk, serve the folder over HTTP instead:
> `python -m http.server` then visit `/`. Not `npx serve`: its clean-URL redirect (`feature.html?id=x` → `/feature`) drops the query string, so every feature page and popup deep link falls back to its default.

## Files
| File | Purpose | Lines |
|------|---------|-------|
| `index.html`     | Landing page, EN/VI: hero beside the browser mockup, then six numbered one-screen sections (Features, Tools, How it works with the 40-second trailer, Privacy, Permissions, FAQ) — one menu link each | ~520 |
| `feature.html`   | Feature guide template, shared by all feature cards — `feature.html?id=<key>`: a hero like the index's (copy + the popup open on this feature's tab), then the feature's demo video, then one-screen sections; past the hero an "On this page" pill floats at the bottom centre — the section in view, a ring for how far down, and the list of sections on a click | ~240 |
| `site.css`       | Styles for both pages (portfolio tokens, light/dark) | ~520 |
| `site.js`        | Both pages' chrome: language/theme switch, `evenOut()` (holds every element at its larger language's size), mockup fitting, menu, "Read more", scroll spy; on feature pages it also shortens lists that would make a section taller than the screen | ~190 |
| `store-version.js` | Footer version on both pages, read live from the Chrome Web Store via shields.io's JSON badge (the store itself has no CORS); the vendored version stays in the HTML as the fallback | ~20 |
| `features-en.js` | The twelve features' English content (written against the extension README) | ~950 |
| `features-vi.js` | The same, in Vietnamese, same shape — `checkShape()` in `check-layout.js` lists anything missing | ~860 |
| `feature.js`     | Renders `feature.html` from the `id` query param: every string as an EN/VI pair, sections, tables, scroll spy, the deep-linked popup, light/dark screenshots | ~200 |
| `check-layout.js` | Dev check, not linked from either page — see "Layout rules" | ~130 |
| `popup-demo.html`| Verbatim copy of the popup markup; links the vendored `vendor/popup/*.css` + `demo.js` | ~2010 |
| `demo.css`       | A few tiny tweaks for the in-iframe demo context | ~25 |
| `demo.js`        | Static preview: tab switching + theme only, seeds demo data, blocks the rest (no `chrome.*`) | ~650 |
| `sync-from-source.mjs` | Regenerates `popup-demo.html` from `vendor/popup.html` (deterministic) | ~145 |
| `update-vendor.mjs`    | Refreshes `vendor/` from the extension repo, then re-syncs | ~95 |
| `stamp-assets.mjs` | Cache-busts every local `.js` / `.css` the two pages load (`site.js?v=…`) with a content hash — run after editing any of them | ~45 |
| `capture-shots.mjs` | Screenshots of the real extension (loaded in Edge/Chromium) for the feature pages, light + dark, PNG + lossless WebP — see "Screenshot comparison" | ~125 |
| `vendor/`        | Vendored extension snapshot (`popup.html`, `popup/*.css`, `icon128.png`, `version.txt`) | — |
| `og-image.png`   | Link-preview image (`og:image`): the light hero at 1200×630 — see "Link preview image" below | — |
| `videos/`        | The 13 demo videos (the trailer + one per feature page) in `en/` and `vi/`: `.mp4`, poster `.jpg`, captions `.vtt` — see "Demo videos" below | — |

## Architecture — why an `<iframe>`
The real popup stylesheets style global elements (`body`, `button`, `input`, `.card`…).
Loading it directly on the landing page would restyle the whole site. Rendering
the popup inside an `<iframe src="popup-demo.html">` gives perfect CSS isolation:
the popup CSS applies **only** inside the frame (where `body { width: 480px }` is
exactly right), while the landing page keeps its own `site.css`.

Theme is deliberately **not** synced on `index.html`: the page's toggle and the
popup's own toggle inside the frame are fully independent, on purpose — so a
visitor can put the popup in dark mode without the marketing page around it
going dark too, and vice versa. `feature.html` opens its popup in the page's
theme (`popup-demo.html?tab=…&theme=…`, reopened when the page theme flips), and
reads the popup's theme back: `demo.js` `postMessage`s its current theme to the
parent on load and on every toggle, so the "Inside the …" screenshots on feature
pages follow whichever theme the popup actually ends up showing, its own toggle
included.

## Layout rules
Both pages follow the portfolio's rules, in this order of priority: true content;
**nothing moves** when the language, theme or font switches; **one section = one
screen** (under the header; on feature pages a section's foot is kept clear for
the "On this page" pill); equal, aligned items; text read whole (no one-word last lines, no break at
a hyphen). How the code keeps them:

- **No movement:** `evenOut()` in `site.js` measures every name, button, card,
  row and section in both languages and holds each at its larger size. A new
  bilingual block goes into its `labelled` (width) or `rows` (height) list.
- **One screen:** the index's content was fitted by hand (phones hide secondary
  items behind "Read more", the `.more` class). Feature pages fit themselves:
  a section still taller than the screen keeps the first items of its lists
  (`data-fit` = how many always stay) and puts the rest behind its "Read more",
  at any width; screenshots and code shrink first. The same items are hidden in
  both languages.
- **Checking:** load `check-layout.js` into a page and run `checkLayout()` — it
  reports sections taller than the screen, anything that moves on a language
  switch, sideways scroll, header overflow, hyphen breaks and one-word last
  lines, for the current viewport (reload after resizing). On a feature page,
  `checkShape()` lists Vietnamese strings missing from `features-vi.js`:

  ```js
  await new Promise(r => { const s = document.createElement('script'); s.src = 'check-layout.js?' + Date.now(); s.onload = r; document.head.append(s); });
  await checkLayout()
  ```

  Sizes to check (EN and VI): 375×812 · 375×667 · 768×1024 · 920×800 · 1024×768 ·
  1024×1366 · 1280×720 · 1366×768 · 1440×900 · 1536×864 · 1920×1080, plus the real
  browser heights 1366×657 · 1536×730 · 1280×632 · 1920×945.

## What's interactive in the demo
The preview is intentionally **static** — it showcases the UI without acting as a
working sandbox. Only two things respond:
- **Tabs** — Record & Play · Tools · Capture · Highlight · Settings (+ Capture sub-tabs)
- **Theme** — light/dark toggle (🌙/☀️), persisted; independent of the landing page's own toggle

Everything else (Start Recording, Play, Enable/Copy/Edit/Delete, Add Manual Action,
collapsible cards, highlight search/filter, toggles, sliders, modals, …) is seeded
with realistic demo data so the UI looks complete, but is **display only**. A
capture-phase guard in `demo.js` swallows clicks on those controls, and `demo.css`
gives them a `not-allowed` cursor so visitors can tell it's a preview.

### Runtime state the preview has to fake
The popup CSS styles several things off state that only the running popup sets, so
the raw markup alone does **not** look like the real popup. `demo.js` reproduces
the state of a healthy install, turned on for the tab it last played on:

| State | Set by the real popup in | Left alone, the preview shows |
|-------|--------------------------|-------------------------------|
| Status bar: *Active* + **Turn off** | `popup/tab-activation.js` → `checkTabActivation` (tab turned on, Allow on all tabs off) | `Checking...` with neither Turn on nor Turn off — a state the popup only shows for a blink |
| `<body data-activation="active">` | `popup/main.js` | every `[data-requires-activation]` hotkey row at 38% opacity with its **Set** button hidden, plus the 🔒 *"Recording hotkeys work once Pocket QA is turned on for the current tab"* notice — contradicting the demo's own "Active" header |
| `<body data-active-tab="…">` | `popup/init.js` → `switchTab` | lock overlays lose the selector that positions them per tab |
| Settings › Version card | `popup/settings.js` → `loadUpdateInfo` | three `—` placeholders no installed copy ever shows |
| Last run card (top of Record & Play) | `popup/run/last-run.js` → `_render`, from the stored `lastRun` | nothing — the card stays `hidden`, as if no scenario had ever been played. The demo shows a `✓ Passed` run of the selected scenario |
| Action list rows | `popup/record/preview.js` → `createActionListItem` | (demo.js builds them itself) — rows must use the real two-line `.value-main` / `.value-sub` markup: a named step reads by its name with its selector in `.value-target` under it, a password step carries `.secret-mark` 🔒, every row ends in the `+` insert gap (`.ins-gap`, shown on hover), and rows a Condition guards nest under it (`sw-in-block`, `--sw-depth`, `--sw-color`), or the list no longer matches the real one |
| Export Code card | `popup/export/code-card.js` → takes Manage Scenarios' scenario | `-- Select scenario --` and all five format buttons disabled |
| Settings › Screenshot + Notifications | `popup/settings.js` → `loadScreenshotSettings` / `loadNotificationSetting` | no save mode picked, an empty prefix, no *Open ✂ Edit in* picked, blank speed boxes, the countdown off and every notification off — instead of the defaults a fresh install shows (countdown on at 3 s, all four notification groups on) |
| Highlight › other pages picker | `popup/highlight.js` | the `Loading…` placeholder instead of `— Other pages —` and the pages that have highlights |
| Tools › DB Test Session status line | `popup/init.js` → `initDbStatus` | the line stays `hidden` |
| Schedule start URL | `popup/run/time-picker.js` → `prefillScheduleUrl` | an empty field instead of this tab's address |

When a sync pulls in new markup, re-check this list: anything the real popup
fills from `chrome.*` at startup is a candidate for the same treatment.

## Visitors who already have the extension installed
The extension's content script is injected into **every frame** of a page
(`manifest.json` → `all_frames: true`), this preview iframe included. Left alone,
hitting 🎯 **Pick element** in the *real* popup broadcasts `START_PICK_MODE` to
every frame, so the live picker bar, its hover outline and the crosshair cursor
would show up **inside the mock popup** — and a click on the fake UI would report
a real `ELEMENT_PICKED` selector back into the user's scenario.

The preview fences itself off, in the iframe only:

| Where | What it does |
|-------|--------------|
| `demo.js` §9 | The guard is the **only** listener in the frame: it dispatches the two live controls itself, then `stopImmediatePropagation()`. It runs while the frame is parsing, the content script only at `document_idle`, so ours is registered first and the extension never sees a click/mouseover/keydown in here. |
| `demo.js` §11 | A `MutationObserver` removes any node carrying the extension's `data-ext-overlay` marker (`content.js` → `_EXT_OVERLAY_ATTR`) and clears the crosshair it paints on `<body>` — needed because that UI is mounted from a runtime message, which no page code can intercept. |
| `demo.css` | Hides `[data-ext-overlay]` outright, so nothing flashes before the observer removes it. |
| `sync-from-source.mjs` | Stamps `demo.js` / `demo.css` / `vendor/popup/*.css` URLs with a content hash (`demo.js?v=e282bf21`) — of the file's LF form, what git stores and Pages serves, so a CRLF checkout stamps the same URL. A stale cached copy of `demo.js` silently disables the fence above, and that is exactly what it looks like when the picker bar shows up inside the mock popup again. |

The two pages guard their own scripts and stylesheets the same way, just by hand — `stamp-assets.mjs` stamps every local `<script src>` / `<link href>` in `index.html` and `feature.html` (`site.js?v=…`) with a content hash, of the LF form too. A stale cached file doesn't break anything as loudly as the fence above; it just quietly keeps running whatever the page could already do before the last edit — or, worse, a new `feature.js` runs on old `features-en.js` data. Run `node stamp-assets.mjs` after editing any of those files (`update-vendor.mjs` runs it too), and hard-reload (Ctrl+Shift+R) if a change doesn't seem to be taking effect in a browser that already had the page open.

**Is the fence actually live in my browser?** Open the console *in the preview
frame* (DevTools → frame selector, or right-click the popup → *This Frame* →
*Reload frame*) and check `__promoDemoGuard` — it reads `extension-fence v2`.
If it is `undefined`, the page is running a cached `demo.js`: hard-reload
(Ctrl+Shift+R), and on GitHub Pages give the deploy a minute first.

**Scope:** the iframe only. The landing page around it is a normal web page and
the extension keeps working there exactly as it does anywhere else. Not covered:
the highlight feature's injected `<mark>`/`<style>` nodes, which aren't marked as
overlays — they only appear if the visitor has saved highlights matching the
promo's URL.

## Deep links
The demo supports query params so you can link straight to a tab / theme:

```
popup-demo.html?tab=tabHighlight&theme=dark
popup-demo.html?tab=tabData        # the Tools tab — its id is still tabData
```

## Screenshot comparison
See [`screenshots/`](screenshots/):

| Shot | What it shows |
|------|---------------|
| `shot-parity.png`         | The parity check (below) on Record & Play, light: the real popup \| the demo \| where they differ, in red — only the ↩ Undo button |
| `shot-landing-hero.png`   | Full landing hero with the popup embedded in the browser mockup |
| `shot-tab-data.png`       | Data tab (Tools since 1.0.29) — variables, export-code, collapsibles |
| `shot-tab-highlight.png`  | Highlight tab in **dark** mode — colour-coded highlights, stats, switch |
| `shot-image-editor.png` / `-dark.png`   | `editor.html`'s Crop & Edit UI, used on `feature.html?id=screenshots` — real editor, sample dashboard image, an arrow + rectangle annotation and the Stamp panel open |
| `shot-sql-workspace.png` / `-dark.png` | `sqltest.html`'s whole workspace (the shared tool-base look: collapsible rail, list, inspector), used on `feature.html?id=sql-test-designer` — the first example analysed (67 cases), the HAVING case that EP and BVA share open in the inspector with the rows it needs. `capture-shots.mjs` |
| `shot-export-js.png` / `-dark.png`      | The real Export JS modal for a sample "Login flow" scenario — actual generated bookmarklet code at Step 1, stats and the to-check / skipped warning, used on `feature.html?id=export` (captured from v1.0.24) |
| `shot-export-py.png` / `-dark.png`      | The real Export Python modal for that same scenario — actual generated Selenium code at Step 1, used on `feature.html?id=export` (captured from v1.0.24) |
| `shot-dbtools-rollback.png` / `-dark.png` | The Adminer panel (`dbtools/panel.js`) beside the Undo SQL preview it opens for "↺ Roll back all" — a sample 7-change session, one change refused (no `WHERE`), Step by step / Merged switch, used on `feature.html?id=db-test-session` |
| `shot-db-manager.png` / `-dark.png`  | `dbtest.html`, Test sessions & rollback, used on `feature.html?id=db-test-session` — a session still recording with seven changes (`dbtoolsSessions` seeded in the shape `dbtools/session.js` stores), a DELETE and an UPDATE open to their before / after, one change undone, three ended sessions in the rail. `capture-shots.mjs` |
| `shot-sql-diagram.png` / `-dark.png` | `sqltest.html`'s Diagram dialog (Schema tab → Diagram) for a four-table `JOIN` query, after **Fit** — boxes with PK/FK, crow's-foot links, zoom controls. Made by `capture-shots.mjs` |
| `shot-sql-compare.png` / `-dark.png` | Compare mode on the first example query (age range moved, country filter dropped): the Impacted / Unrelated / No longer applies counters over *Changes detected*. `capture-shots.mjs` |
| `shot-sql-coverage.png` / `-dark.png` | The Coverage panel for the "Compound WHERE" example — five conditions, so pairwise, 6 of 32 combinations. `capture-shots.mjs` |
| `shot-pop-*.png` / `-dark.png` | The real popup (`popup.html` opened as a tab on a sample “Checkout” page that `capture-shots.mjs` serves, data seeded through the extension's own messages): `pop-actions` (steps named after their element with the selector under them, a password step with its 🔒, a Condition, a Switch block, Upload File, a disabled step — on recording and variables), `pop-manage`, `pop-sequence`, `pop-schedule` (playback), `pop-lastrun` and `pop-bugreport` (a scenario really played and failed — run-results), `pop-rename` (a variable renamed — the toast counts what followed), `pop-image-diff` and `pop-shot-settings` (screenshots), `pop-highlights` (seeded `hl_v1`), `pop-backup` (settings). `capture-shots.mjs` |
| `shot-pop-insert`, `-eye`, `-lastrun-nochecks`, `-turnon`, `-nowplaying` (`.png` / `-dark.png`) | The real popup, as the other `pop-*`: `pop-insert` (the `+` under a step in a Switch case — the dashed row and the Add card's *Insert at #6 · Switch 4 › case "admin"*), `pop-eye` (👁 on the selector `input`: *2 matches — playback uses the first…*), `pop-lastrun-nochecks` (a played run with no Assert: *✓ Finished · no checks* and its hint), `pop-turnon` (the *Off on this tab* question Start Recording asks on a tab that is off), `pop-nowplaying` (Now Playing, amber, during a run held at a failed step). `capture-shots.mjs` |
| `shot-page-recording`, `shot-page-run` (`.png` / `-dark.png`) | The sample Checkout page itself (`page: 'web'` in `capture-shots.mjs`), drawn on by the content script in the popup's theme: `page-recording` (the *● Recording — Pocket QA* bar after a real `START_RECORD`), `page-run` (a real run held at a step whose element is missing: the *Action 4 of 5 failed* question with Retry / Skip / Stop, and the run panel in amber) |
| `shot-db-risk.png` / `-dark.png` | The Adminer panel's question before a statement that may change a whole table — the extension's own `panel.preview()` with the `risk.*` strings, called the way `dbtools/capture-sql.js` `confirmRisks` calls it for `DELETE FROM orders`; no Adminer runs in the script to type it into. `capture-shots.mjs` |
| `shot-api-*.png` / `-dark.png` | `apitest.html` with a seeded "Shop" folder (`apiCasesState`) whose requests to `api.shop.example` are answered over CDP inside the browser: `api-send` (a request sent, Passed), `api-checks` (one check of three false — Failed), `api-env` (the Environments dialog over the Tools tab's variables), `api-run` (a folder run: 3 passed, 1 failed, 1 broken), `api-import` (a Postman collection previewed), `api-ask` (the question before a run that writes; not on a page yet). Taken in embed mode (`apitest.html?embed=1`, as the dashboard frames it: since 1.0.35 the tool pages opened on their own move to the dashboard), the same for `sql-*` and `db-manager`. `capture-shots.mjs` |
| `shot-pop-run-history`, `-play-range`, `-run-as`, `-recent`, `-test-data`, `shot-page-check` (`.png` / `-dark.png`) | 1.0.34, the real popup and page as the other `pop-*` / `page-*`: `pop-run-history` (seven real runs of one scenario, its Assert held or not by `${want}` — *〰 Flaky?*), `pop-play-range` (▶ on a row number: Play from / up to / only #3), `pop-run-as` (Manage Scenarios set to iPhone 14 on 3G), `pop-recent` (three real captures of the sample page under Recent captures), `pop-test-data` (a Random variable of the Test data kind, Email at shop.test), `page-check` (recording, a real Alt + click through CDP on the toast: the ✓ Check menu). `capture-shots.mjs` |
| `shot-pop-pause`, `shot-dash-overview`, `shot-csv-report`, `shot-sizes-sheet` (`.png` / `-dark.png`) | 1.0.35: `pop-pause` (a real run of *Checkout with coupon* waiting at a breakpoint: *paused before #4*, ▶ Go on / ⤼ Step / ■ Stop in Now Playing, the red dot on #4), `dash-overview` (`dashboard.html#/overview` over two folders, five scenarios, two schedules, two real captures, a real failed run and 15 days of seeded `runHistory`; the likely cause is a seeded `dbtoolsSessions` session left open), `csv-report` (the HTML report a real five-row CSV run downloaded — `file:` opened in the browser, one failed row open), `sizes-sheet` (📱 All sizes on the sample page with a 372 px banner: the extension's own `sheet.png`, copied as it was saved — light and dark are the same file). `capture-shots.mjs` |

### Parity check: the demo against the real popup

`node capture-shots.mjs parity` (with `EXT_REPO` set as below) seeds the real popup with the data `demo.js` shows —
the *Login flow* scenario and its nine steps, the four variables, the five highlights on
`https://app.example.com/login` and the two other pages, the passed Last run three minutes ago, a fresh install's
settings, the tab turned on — opens it on a tab at that address, and takes each of the five tabs, light and dark,
at the toolbar popup's 480×600. It takes `popup-demo.html?tab=…&theme=…` at the same size, and Pillow compares each
pair: identical, or how much differs and where. The real | demo | diff strips go to `PARITY_OUT` (a temp folder by
default); Record & Play light is copied to `screenshots/shot-parity.png`.

Last run (2026-12-12, 1.0.35 as zipped for the Store — `0e23297`): **8 of 10 pairs identical**; Record & Play differs in one 12×10 box (13×10 dark), the ↩ Undo button. 1.0.35's popup changes — the 📊 dashboard button, Now Playing's ▶ Go on / ⤼ Step / ⏸ Pause, the Export Code rows, 📱 All sizes — needed nothing in `demo.js` / `demo.css`; Settings › Screenshot's *Open ✂ Edit in* (`0e23297`) is ticked on *Dashboard page* in `demo.js` §8c, as a fresh install shows it (below the first 600px, so the check doesn't see it). (1.0.34 made a saved scenario's row numbers buttons — ▶ Play from / up to / only — and `demo.js` §5 builds them the same way, or the dark numbers differ.)

| Allowed difference | Why |
|---|---|
| ↩ Undo is on in the real popup, greyed in the demo | The seed adds the steps through the worker one by one, and the worker keeps them in its undo history (`bg/storage.js`, per browser session); a popup opened in a later session has nothing to undo, as the demo shows |

What it does not compare: what lies below the first 600px of a tab (the Settings tab's Version card, the bottom of
Record & Play), hover states, and the landing page's iframe around the demo. What making it pass took is in
`demo.js`: the header spacer measured as `init.js` does, the Highlight badge only once that tab is opened, the
variables and highlight stats as `variables.js` / `highlight.js` print them — and in `demo.css`, the 75% body font
Chromium gives every extension page.

### Capturing a shot: `capture-shots.mjs`

New shots, and old ones when they are next re-captured, come from one script:

```
node capture-shots.mjs                 # every shot
node capture-shots.mjs sql-diagram     # one
EXT_REPO="D:/path/to/Pocket QA" node capture-shots.mjs   # default ../01-extension, as update-vendor.mjs
```

Shoot the build that is on the Store, not whatever the extension repo has checked out: `git -C "../01-extension" archive <commit>`
into an empty folder and point `EXT_REPO` at it (1.0.35 = `0e23297`, the build zipped in `03-store/releases`; 1.0.34 was `f563479`, 1.0.30 `4fb11ce`). Every shot was taken again from `0e23297` once 1.0.35 was zipped.

It loads the unpacked extension in Edge or Chromium through the extension repo's own CDP driver
(`tools/lib/cdp-browser.mjs`, the one its e2e tests run on — branded Chrome ignores `--load-extension`), opens the
page as `chrome-extension://<id>/<page>`, so every `chrome.*` call is the real one, and sets it up with the page's own
controls: English, the theme, the query typed in, the buttons pressed. It then saves one element's box — a dialog,
a panel — not the whole window, so a restyle of the page around it doesn't date the picture. Each shot is taken
light then dark, as `screenshots/shot-<name>[-dark].png` plus its lossless WebP twin (Pillow, the same settings as the
one-liner below — Chrome's own WebP is lossy even at quality 100). Every run starts from a fresh profile, so running
it again gives byte-identical files — except where the page shows a time it measured (the API shots' ms, a run's clock). Adding a shot is one entry in its `SHOTS` array: a page, a window size and a
`setup` that runs in the page and returns the selector to capture. A shot can also open a page the run made (`open`, e.g. the CSV HTML
report it downloaded — `downloaded()` waits for the file), or be the extension's own file (`file`, the All sizes sheet), copied as saved.

### How the older shots were made

These are real UI, not mockups — `editor.html` and the SQL designer (then `sqlcases.html`, now `sqltest.html`) don't ship in this repo (only `popup.html` is vendored), so each was captured straight from the extension repo: `editor.html` needs `chrome.runtime` to receive an image, so a throwaway `chrome-stub.js` fed it a synthetic sample "dashboard" screenshot and a fake storage/theme response, the same trick `demo.js` plays on `popup.html`; `sqlcases.html` runs standalone and just needed a sample query analysed. The export shots go one step further: rather than the whole popup (which needs the full `popup/init.js` module graph and dozens of `chrome.*` calls), a throwaway copy of the extension's `popup/`, `shared/`, `css/` and `popup.html` swaps `popup/init.js` for a harness that calls only `initExportBookmarklet()` / `initExportSelenium()`, with a `chrome-stub.js` answering `GET_SCENARIOS` / `GET_VARIABLES` with one sample "Login flow" scenario (navigate, two inputs, a click, a `textContains` assert, a screenshot) and two variables. It picks the scenario, clicks the real format button, then the modal's own **↧ Steps** — so the code in the screenshots is genuinely generated, not typed by hand.

The DB Test Session shots are built the same way, from a throwaway harness that copies the extension's `dbtools/` modules, the manager page (then `dbtools.html`, now `dbtest.html`) and `css/dbtools.css` into a temp folder (nothing is added to either repo). A small `chrome.storage` stub seeds one sample session in exactly the shape `dbtools/session.js` stores, plus `popupTheme` for light/dark, and nothing more is faked. (The manager page shot is `capture-shots.mjs`'s `db-manager` now.) `shot-dbtools-rollback` mounts the real panel via `mountPanel()`, writes the log lines `content-main.js` would write (`logRecorded`), and opens the real `preview()`. That preview gets the statements from a real `runRollback(…, { dryRun: true })` (and its `compact` twin for *Merged*), so the SQL is generated, not typed. The panel and the preview are both `position:fixed` overlays over Adminer. With no Adminer page behind them, they're re-anchored side by side on a plain stage, the same trick as the export modals below. Captured with headless Chrome (`--allow-file-access-from-files` so the ES modules load over `file://`) instead of html2canvas, so neither gotcha below applies.

The export modals use `position:fixed`, which sizes off the *browser viewport* — at a normal desktop viewport the modal comes out far wider than the real ~480px popup ever shows. So they're captured with headless Chrome at the popup's own window size: `chrome --headless=new --allow-file-access-from-files --window-size=480,600 --force-device-scale-factor=2 --virtual-time-budget=5000 --screenshot=… "file:///…/harness.html?fmt=js&theme=dark"` (`fmt=py` for Python). No re-anchoring, and neither html2canvas gotcha below applies.

Each shot has a `-dark` twin, captured the same way with `data-theme="dark"` set first (`popup.css`/`editor.css`'s `[data-theme="dark"]` / `body:not(.light)`) — `feature.js` swaps between the pair to follow the **hero popup's own theme**, not the page's (see "Architecture — why an `<iframe>`" above for how the two stay in sync via `postMessage`, one-way, popup → page).

Two `html2canvas` gotchas worth knowing if these ever need re-capturing:
- **`<textarea>` value renders blank / unwrapped.** html2canvas can't render a form control's *native* text layout — the fix is to swap the real `<textarea>` for a plain `<div>` with the same box (font, padding, border) and `white-space: pre-wrap`, capture that, then swap back.
- **`<button>`/`<select>` render with the browser's default chrome** (square corners, black 1px border) **instead of the real CSS** — same native-widget cause. Fix: inject `button, select, input, textarea { appearance: none !important; }` before capturing.

If the real UI changes, redo the capture rather than hand-editing these PNGs — by adding the shot to `capture-shots.mjs`,
where neither html2canvas gotcha applies.

**The page serves WebP, not these PNGs.** Every shot `features-en.js` references is a lossless WebP twin — pixel-identical, about a third of the size (1.59 MB → 0.53 MB for all twelve). The PNGs stay as the capture originals. `capture-shots.mjs` writes the WebP itself; after any other re-capture, regenerate the WebP for every shot `features-en.js` points at (needs Pillow):

```
python -c "import re; from PIL import Image; [Image.open(w[:-5]+'.png').save(w, lossless=True, quality=100, method=6) for w in set(re.findall(r'screenshots/[\w-]+\.webp', open('features-en.js', encoding='utf8').read()))]"
```

## Demo videos
One story told in 13 videos, recorded from extension v1.0.35 (`f0717b5`), every part and the trailer, then parts 7 and 12 and the trailer again from `0e23297`, the build zipped for the Store: testing the checkout of **Demo Books**, a made-up store
built for the recording. Part *N* is the *N*th feature in `FEATURE_ORDER` and opens that feature page, right under the
hero; the 40-second trailer plays in the index's How it works. Each video has an English and a Vietnamese cut, the same
picture with its own voice-over and **subtitles burnt into the picture**.

| Where | Files | Wired by |
|---|---|---|
| Feature page `?id=<key>` | `videos/en/<file>.mp4/.jpg/.vtt`, `videos/vi/<file>.…` | `video` in `features-en.js` (`{ file, title, length }`) and `features-vi.js` (`{ file, title }`); `feature.js` renders the section |
| Index, `#how` | `videos/{en,vi}/pocket-qa-trailer-{en,vi}.…` | written into `index.html` |

How they are embedded, and why:
- **Two `<video>`s per spot, `lang="en"` and `lang="vi"`**: the language switch hides one like any other text. A video
  hidden with `display: none` keeps playing and is still heard, so `site.js` pauses every video on a switch.
- **`preload="none"` + `poster`**: a page loads only the posters (two, ~75 KB each) until someone presses play.
- **`<track kind="captions">` without `default`**: the captions are for screen readers and search engines; turned on,
  they would sit on top of the burnt-in subtitles. No `autoplay`: the videos are voiced.
- **Sized before they load**: `width="1280" height="720"` and `aspect-ratio: 16 / 9`; `.vbox` keeps the video only as
  wide as lets its section fit one screen (`--vbox-rest` = the height the rest of the section takes).

They are built in the extension repo, which keeps the narration, the tools and the 1080p masters for YouTube. What
lands here is the web cut: 1280×720, H.264 + AAC, ~300 kbps, faststart (it plays while still downloading), 2–6 MB
each, 114 MB in all.
- **Never rename or re-encode** a file: the names match the YouTube uploads. To replace a video, copy its three files
  over the old ones under the same name; if its length changed, update `length` in `features-en.js` (one value for
  both languages — the two cuts are the same length):
  `ffprobe -v error -show_entries format=duration -of csv=p=0 videos/en/<file>.mp4`
- **No Git LFS** (GitHub Pages doesn't serve LFS files) and no file near GitHub's 100 MB limit. The full 23:55 demo
  (196 MB) is for YouTube; once it has a URL, link it through a `youtube-nocookie.com` facade (thumbnail first, the
  iframe only on a click) — not done yet.
- `demo-videos/` is where a handoff from the extension repo lands (5.5 GB with its tools and masters); it is
  git-ignored, and only `.mp4` / `.jpg` / `.vtt` are copied into `videos/` (no `.srt`, no handoff notes).
- The voices are Microsoft Edge's AI voices (Ava, Hoài My) through edge-tts, which is not an official API: check its
  terms before any commercial use. The background music is generated in code.

## Link preview image
`og-image.png` is the hero exactly as a visitor sees it, captured in the light theme at the 1200×630 size link previews use. Re-capture it whenever the hero changes:

```
chrome --headless=new --allow-file-access-from-files --blink-settings=preferredColorScheme=1 --window-size=1200,630 --hide-scrollbars --virtual-time-budget=5000 --screenshot=og-image.png "file:///<this folder>/index.html"
```

The canonical / `og:url` / `og:image` URLs in both pages point at the GitHub Pages deploy, `https://kt-hg.github.io/Promo--Pocket-QA/`; `feature.js` swaps in each feature's own URL, title and description.

The original vs demo pair is the parity proof: same CSS, same markup → same pixels.
