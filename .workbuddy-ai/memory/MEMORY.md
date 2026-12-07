# Babyz Pizza revenue app — durable rules

Vanilla-JS SPA, no framework/build (Chart.js vendored). History is in the daily logs.

## Local-only editing
* `canWrite()` = `isLocalContext() && (mode === 'server' || 'draft')`. **One gate** for every
  mutation — never add a second "is live?" check.
* `isLocalContext()` allowlist: `file://`, `localhost`, `127.x.x.x`, `0.0.0.0`, `::1`, `*.localhost`.
  **No query-string escape hatch** (`?local=1` would let a hosted URL edit).
* New editing UI needs **both** `.readonly-hide` **and** `if (!guardWrite()) return;`. CSS alone
  protects nothing. `body.is-live`/`is-readonly` both come from `!canWrite()`.
* `server.js` binds `127.0.0.1` and sends CORS only to `Origin: null`/loopback.
* Test visibility with `el.getClientRects().length`, **never** `getComputedStyle().display`.

## Two state copies
`state.base` is written to files, `state.data` renders; menu edits go via `menuApply(fn)`. Push a
**fresh object per copy** — otherwise the UI repaints, nothing saves, and `renderAll()` (only on
`res.ok`) hides it.

## Three data files
MAIN `<Desktop>\Babyz Pizza Data\babyz-data.js` · STAGE `…-pending.js` · REPO
`<repo>\data\babyz-data.js`. The app **loads REPO first**, so the Desktop pair can lag. Add/Edit →
all 3; Delete → STAGE only, **Confirm** pushes STAGE → MAIN + REPO, undo re-reads MAIN. Format is
`window.BABYZ_DATA = {…}` **JS, not JSON** (`<script src>` works on `file://`; `fetch()` of JSON is
CORS-blocked).

**`/api/rows` must never write `body.view` to STAGE.** `view` = base *minus* rows staged for
deletion, so writing it drops them while `pendingDeletes` still lists them and `/api/undo` can't
recover. `server.js` rebuilds STAGE with `mergeView(base, view)`.

**`BABYZ_DESKTOP_DIR` redirects MAIN/STAGE only — `REPO_FILE` is always `path.join(__dirname,'data',…)`.**
A sandboxed server still writes the real repo; point it at a throwaway clone.

## An order is ONE row with many `lines`
`lines: [{ item, qty, price }]`; `rowLines(row, kind)` is the **only** reader (falls back to the old
flat fields, so pre-`lines` rows need no migration).

**The trap:** `item`/`qty`/`sellingPrice`(or `rate`) are a *summary* — `qty` is **total units**,
`sellingPrice` the **first line's** price. `sellingPrice × qty` is **not** the order value once
there are several pizzas. `offlineRows`/`swiggyRows` compute `amount`/`gross`/`final`/`cost` and
every KPI/chart/table reads those — the single choke point. **Never reintroduce a price×qty
product** (fixed in `describeRow`, `offlineRows`, `swiggyRows`, `invoiceModel`).

Readers are line-aware: `pass()` matches when **any** line matches (`row.lineItems`/`row.lineCats`);
charts aggregate per line; doughnuts attribute **per line**, which puts a mixed veg/non-veg order in
both slices. The offline **offer belongs to the order**, so the doughnut spreads it across lines *in
proportion to value*. Tables stack >1 line (`itemsCell`), printing **varies** when prices disagree.

**One reusable lines repeater** — `renderLinesEditor`/`wireLinesEditor`/`readLinesEditor`/
`snapshotLines`, keyed off `.lines-editor`, driving both add panels and the ✏️ Items modal.
`snapshotLines` reads *without* validating (carries a half-typed order across a dropdown rebuild).
`itemSelectHtml` re-adds an **off-menu item** so opening the editor can't silently change what was
sold. `renderFilters` rebuilds add-panel editors only when `JSON.stringify(state.data.menus)`
changes.

## Row editing — pencils live IN the cell
`actionsCell()` renders only **🧾 Invoice** (read-only) and **Delete** (`readonly-hide`). Everything
else is a **pencil inside the cell holding the value** (`cellEdit()` + `pencil()`), which is what
stops rows stretching (Actions 461 → 167px). **Do not add another text button to `actionsCell`** —
it serves only the Swiggy/Offline tables; payouts and investments build action cells inline.
Handlers are delegated on `document` in `wireEvents()`.

**Inline editors** (`beginInlineEdit`/`applyInlineEdit`) replace the cell with `#inlineEditor`
(`input[type=date]`, `select`, `number`). Enter/blur saves, **Escape cancels**, `change` saves for
the select. Fields: `date`, `item`, `price`, `qty`, `offer`. The Item select lists the channel menu
**plus legacy and the row's current off-menu item**; changing it re-prices from the menu.

**Multi-line rows get only the Date pencil inline.** Price/Qty/Item would each have to pick *which*
pizza, so those rows keep the ✏️ Items popup. Deliberate.

**Popup editors share one shape** (`requestXEdit` → `applyXEdit`): open, validate, mutate **both**
copies, `writeAll()`, `renderAll()`, ✅ confirmation.
* **Investments** — amount follows `qty × rate` **only until the user types in the amount field**
  (`amountTyped`); after that qty/rate must not overwrite it. `.modal-hint` states the rule in force.
* **Order no.** — `#` + exactly 4 digits, stored **WITHOUT the hash**; the `#` is re-added only at
  display points (cell, search haystack, `invoiceRef`, invoice line). Blank is valid. Add field and
  row editor share one `normalizeOrderNo`.
* `openModal` must reset `modalOk.disabled`, or cancelling a popup whose confirm was disabled leaves
  **every later popup** dead.

## Menus
The menu is the **source of truth for category** (`resolveCategory`), so moving an item re-colours
badges and re-slices the doughnut. A **deleted** item falls back to the category on the order.
`legacy` items keep a `category` — that is what **↥ Restore** uses.

* **Price edit does not touch recorded orders**; **rename does** — `renameItemOnOrders` rewrites
  `item` *and* every matching `lines[].item`, or one pizza splits in two. `ordersUsing()` must count
  multi-line orders (`o.item` + lines).
* Duplicate names rejected **across all groups on the channel**.
* `Move` → `doMenuMove()`; `Restore` → `requestMenuRestore()`; both confirm popups.

## Swiggy weeks
`weekPeriods()`: recorded payout ranges first (authoritative, incl. merged), then the 7-day grid
anchored 1 Sep 2026 (1–5 Sep short first block), then calendar weeks clipped at 31 Aug. Offline
weekly chart intentionally still uses plain Sunday→Saturday.

`payoutWeekEnd(start)` = **start + 6**, except `2026-09-01` → `2026-09-05`. **Load-bearing** —
`gridWeekOf()` walks the whole grid off it, so changing it re-buckets every order.

`#swpEnd` syncs via `dataset.auto`: re-fills the ending **only while it still equals the last value
we wrote** (same shape as `amountTyped`); ending must be `>= start`.

## Table layout — headers wrap, data cells do not
Container **1416px** (1386 inside the card). `tbody td` is `nowrap` on purpose, so header labels add
to min width; `thead th` is `white-space: normal`. **Do not "tidy" `thead th` back to `nowrap`.**

Pencils cost six 18px controls per row and ate the headroom (47px over). Fix: pencil a **fixed 18px
box, no padding**, `.cell-edit` gap **4px**, cell padding **9→8px**. Result: Swiggy **1355/1386 →
31px**, Offline **1322 → 64px**. Measure min-content via `table.style.width='min-content'`;
`scrollWidth` hides slack because `width:100%`.

## The write path
`writeAtomic`: write `.tmp`, rename over target. **On Windows `rename` over an existing file needs
DELETE access**, so it fails `EPERM` when something holds it open sharing read+write but not delete
(Zed buffer, OneDrive, antivirus). Fallback: `.tmp` → `renameSync` 6× with backoff + `chmod 0o666` →
**`writeFileSync` in place**, drop `.tmp` → only then throw. Never simplify back to bare
write+rename: that is how 7 offline orders were nearly lost on 27 Sep 2026. Failures must be
**loud** — `saveFailed()` in the modal, never a toast.

**No conflict detection.** `writeAll` posts `state.base` wholesale, so a stale tab silently
overwrites newer data — after changing data files behind the app's back, tell the user to **reload**.

## Gotchas
* `invStamp(row.date)` prints **the order's own date, never today's**. The invoice draws only after
  `withInvoiceLogo()` resolves (`assets/logo.js` → `window.BABYZ_LOGO` → `Image.onload`).
* `baseOpts(extra)` is a **shallow** `Object.assign` — passing `plugins` drops the legend styling.
* A `<canvas>` has no DOM children — read chart state via `Chart.getChart(el)`.
* `API_BASE` is hardcoded `http://127.0.0.1:8787`; a test server on another port silently falls back
  to **draft**. Patch it in the sandbox copy, and copy `assets/logo.js` in or the invoice 404s.
* Verify writes against **files/API**, not the DOM. Cell text includes the pencil glyph — assert with
  a regex (`/^3\b/`), not equality.
