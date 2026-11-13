# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Consistency comes first

**Consistency is of the utmost importance in this codebase.** When you change a
data definition, a storage format, a list behaviour in the UI, or anything of
that kind, ALWAYS check whether the same change should also be applied to the
other data elements and UI elements alongside it. Ask, every time: what else is
of this kind, and does it now disagree with what I just changed?

This matters more here than in most projects because so much of PorxPy is
parallel by construction — four breakdown facets, three levels per tree, four
breakdown sources, two cache scopes, the same holdings table rendered on both
the fund page and Portfolio → Holdings. A change made to one member of a set and not its
siblings does not fail loudly; it produces a screen where sector behaves one
way and country another, and nothing says which is intended.

Concretely, before finishing a change, sweep the parallel set it belongs to:

- Change one **facet** → check the other entries in `BREAKDOWN_FACETS`, and
  every level in `FACET_LEVELS` for that facet.
- Change a **metadata facet** → check all of `META_FACETS` (`market_cap`,
  `style_box`, `focus_theme`). These are one-hot per fund rather than
  distributions, so they have no breakdown card and no source selector,
  but they do have an X-ray card, a Targets section and an optimiser
  column each. Read a fund's value through `config.meta_facet_value()`
  rather than off the structure block: `focus_theme` is derived from
  `focus_type` + `focus_detail` and a direct read simply finds nothing.
  `META_FACET_TARGETABLE` answers two different questions — membership
  says "is this a metadata facet", `meta_target_allowed()` says "may
  this key be targeted" — because a `None` value now means an OPEN
  vocabulary, not an absent facet.
- Change one **level** of a tree → check the finer and coarser levels, and the
  `FACET_DEFAULT_LEVEL` entry.
- Change a **row/storage schema** → check every writer and every reader of that
  shape, plus the resource CSV and any bundle export that carries it.
- Change a **cache category** → check its counterpart scope (listings vs funds)
  and its entry in `DEFAULT_CACHE_CONFIG`.
- Change a **breakdown source** → check the others in `BREAKDOWN_SOURCES`,
  and ask whether the change applies to a *derived* source too
  (`DERIVED_BREAKDOWN_SOURCES` — currency-from-country). A derived source
  exists on one facet only, so `sources_for_facet()` decides which cards
  offer it; a card's `available` map is the different question of whether
  this fund has a source it could have.
- Change **targets** → they are `{facet: {level: {key: percent}}}` and a
  stored `0` is a REAL target meaning "hold none of this"; only an absent
  key means untargeted. Every writer must preserve that distinction —
  the editor, `targets_to_csv`, `targets_from_csv` and the storage
  coercion each dropped zeros independently before v0.119.0. A stored
  set also always carries every targeted bucket's ANCESTORS, each at
  least what its children commit: `targets.complete_target_ancestors`
  enforces it inside `utils._coerce_targets`, so a new writer gets it
  by going through the coercion and must not store around it (v0.125.0).
  The editor's ✕ therefore removes a whole branch. Pins live
  beside them in a parallel `target_pins` map of the same shape, are
  pruned against the targets they hold (`prune_pins`), and are read ONLY
  by the editor. The per-category tolerance (`optimizer_settings.
  max_error_rel`) travels with a target set too: the editor saves it in
  the same PUT, the CSV carries it, and the optimiser and the Targets tab
  both read it — so a new writer of targets should ask whether it writes
  tolerances as well. Pins: a pin says how a design may be edited, not what it asks
  for, so neither `optimizer.py` nor `compute_target_deviations` may grow
  a dependency on one.
- Change the shape of a **facet tree on screen** → there is ONE builder,
  `tgBuildTreeFrom(facet, perLevel, decorate)`, and three callers: the
  Targets editor (`tgBuildTree`, values are the targets being set), the
  Targets tab (`_tgTabTree`, the portfolio as held) and the optimiser's
  resulting-exposure panel (`_optExposureTree`, the design as proposed).
  A change to how buckets nest belongs in the builder. The two READ-BACK
  panels also share one renderer, `tgExposureTableHtml`, one opening
  rule (`tgExposureDefaultExpanded`) and one verdict (`tgVerdictHtml`),
  and grade every bucket by `config.bucket_allowance` — the rule the
  solver aims at, so change it there and nowhere else. They differ
  deliberately in two ways, each commented at the site: the optimiser
  draws no `rest of …` row, and it adds a Now column. Containment is READ from each canonical entry's
  `path`, never derived in the browser, so any new caller must make sure
  the vocabulary is fetched (`_tgFetchCanonical`) before it renders.
- Add a field to the **portfolio record** → three things carry it
  automatically and one may need telling. `clone_portfolio` copies
  everything except `PORTFOLIO_IDENTITY_FIELDS` (a denylist on purpose,
  so a new field is cloned unless someone decides otherwise — say why in
  a comment if it must not be), the portfolio bundle writes
  `portfolios.json` verbatim, and `delete_portfolio` takes the whole
  record with it. What does NOT follow automatically is a reader: check
  whether the portfolio view, the optimiser or the frontend's
  `portfolios` list needs to know about it.
- Add a **fund data field** (something the Operational or Trading tile
  shows) → it lands in five places and one of them is easy to miss.
  `OVERRIDABLE_FIELDS` (type, bounds, `unit`, and a `target` of
  `profile.<key>` — without the target it is silently unextractable),
  `FIELD_GROUPS` (which tile it appears on), the writer in
  `extractors.extract_profile`,
  and `fundFieldValue` in the frontend, which is a switch on the field
  key and returns nothing for a key it has never heard of. What you do
  NOT need to touch: `_field_provenance` and the extraction prompt both
  read the registry, so a field with a target joins them by
  construction. Name the profile key exactly as the field key —
  provenance matches the two by name. A `unit` of `%`, `currency` or
  `ratio` is read by the prompt builder, the extraction validator and
  the Edit dialog's number input; a fourth unit means teaching all
  three. Do NOT give a field its own source list: every editable field
  offers every source in `FIELD_SOURCES`, including ones that cannot
  possibly answer it, because an empty answer from a source the user
  chose is information and a per-field list is the asymmetry this rule
  exists to prevent. Widening the list means every path has to tolerate
  every source — the `/source_fields` endpoint rejected three of them by
  name until v0.122.0.
- Read a **user-supplied CSV** → decode it through
  `upload._decode_csv_bytes` and nothing else. It is the one place that
  knows a spreadsheet export can be UTF-8 with a BOM, cp1252, or UTF-16
  (Excel's "Unicode Text", which plain `decode("utf-8")` accepts and
  silently interleaves with NULs). Three readers carried their own
  ladders until v0.122.1 and only one of them handled the BOM. The
  resource-CSV reader in `resources.py` is deliberately separate — those
  are files PorxPy writes itself — and says so at the site.
- Change a **per-card override** → the two that describe a card travel
  together: `breakdown_source.<facet>` (whose numbers) and
  `breakdown_complete.<facet>` (read them as covering the whole fund).
  Every site that rebuilds cards must read both, or a rebuild silently
  drops the assertion.
- Change a **holdings source** → check the other two in `HOLDINGS_SOURCES`,
  and ask whether the breakdown-card selector needs the same change: the two
  selectors are the same control over the same question and share
  `srcSegHtml` in the frontend.
- Change a **table, filter, sort or level selector** in the frontend → check the
  other table that shares the behaviour; the fund-page and portfolio holdings
  tables are meant to behave identically. Route any in-place re-render through
  `preserveViewState` rather than restoring by hand: a panel rebuilt with
  `innerHTML` loses the reader's scroll position, the field they were typing in
  and their caret, and these panels repaint more than once (scores and quality
  land separately), so a per-caller restore covers only the first repaint.
  Filter state holds what the user TYPED; `searchNeedle` normalises at the
  comparison, because a box re-rendered from normalised state rewrites the
  user's text under the cursor.
- Change a **by-row facet edit** → check both surfaces that write rows: the
  fund-page holdings table and the Resolve dialog's by-row tab. They share
  `ufBuildRowEditContext`, so add to that rather than to one caller.
- Change **fund-house settings** → the site list and the standard holdings
  mapping live in `settings.json` under `issuers.<house>`, are normalised in
  `utils.normalise_settings`, and are read through `issuer_sites` /
  `issuer_mapping_get`. The site list is ORDER-SENSITIVE — first to last is
  the priority the adapters walk — so never sort it, and an empty list falls
  back to `DEFAULT_ISSUER_SITES` rather than meaning "look nowhere".
  Who the user is to those houses is ONE declaration, `investor`
  (`{type, country}`, vocabulary in `config.INVESTOR_TYPES` /
  `INVESTOR_COUNTRIES`, read through `utils.investor_declaration`), made
  by the user and never by PorxPy; a house's accepted disclaimer lives
  under `issuers.<house>.disclaimer` and counts only while it matches
  the current declaration (`issuer_disclaimer_get`). How each house is
  told is its adapter's `AUDIENCE` data (none / path / disclaimer /
  unknown) — add a house's mechanism there, not in code.
- Download a **document from a URL** → through `issuers.http_get`, the
  one routine (v0.139.0; a pasted URL had its own urllib copy until
  then, whose separate cookie jar never saw a passed disclaimer). The
  GitHub fund-set download uses it too (v0.146.0).
- Import a **bundle**, however it arrived → through `bkInspectFile` in
  the frontend and the `/api/bundles/inspect` → `/apply` pair. The GitHub
  download returns the zip to the browser rather than importing it, so
  a downloaded bundle, a chosen file and the first-start dialog all meet
  one dialog and one importer.
- Add or change an **issuer adapter** → it should be DATA, not code. A house
  is a `DOCUMENTS` table of URL templates and page-scrape specs plus a few
  class attributes (`hosts`, `name_patterns`, `SITE_PATH_SEGMENTS`);
  `expand_specs` and `discover_at` are shared by every house and are not
  overridden. Only override `facts()`, and only when a site has to be ASKED
  what it calls a fund — iShares does, because its product pages are keyed by
  an internal id. Before writing a method on an adapter, check whether the
  difference can be a string in the table instead: a house with its own copy
  of the candidate-building logic is the drift this rule exists to prevent.
- Change anything that uses the **AI helper** → it must still do its non-AI
  work when there is no API key or the Settings toggle is off. Both are
  ordinary states, not errors: gate on `ai_unavailable()` and report a SKIP
  with the fix, never a failure that aborts the operation around it.
- Add or change anything that **refreshes cached data from the network**
  → ask `utils.network_reachable()` before replacing what is held, and
  serve the held copy with `utils.stale_cache_meta` when it answers no.
  Extractors swallow their errors and return empty, so an offline
  refresh is indistinguishable from "this fund has no data" by its
  result alone; until v0.130.0 every path wrote that emptiness over the
  good copy. Never bump a timestamp on a refresh that did not happen.
- Add a **slow job** → it reports through the progress store
  (`progress_start` / `progress_scope` / `progress_job` in `utils`),
  and the browser gives it its own box by token (`jobProgressStart` /
  `jobProgressStop(token)` — always WITH the token, several jobs run
  at once since v0.138.0). Mark it `cancellable` only if it calls
  `progress_check` between steps AND writes nothing until its loop
  is done: the ✕ is shown on that flag alone, and the promise it
  makes is "stopped, nothing written". `JobCancelled` has one app-
  wide handler (409, `cancelled: true`). A step that is a job of its
  own elsewhere must not end an outer job — run the outer one under
  `progress_job`, which makes the inner start/finish nest.
- Ask **whether a fund is saved** (in the pre-loaded list) → through
  `utils.listing_is_saved` / `listing_blob_is_saved`, and enumerate the
  saved set with `utils.saved_listing_tickers()`. Never glob
  `cache/listings/` or test a listing file's existence: an older build
  wrote an identity block on every view, so a file proves nothing.
  Equally, nothing may be written for a fund that has not been saved —
  `/api/fund` writes only when `commit=1` or the fund is already saved,
  and runs an unsaved load inside `utils.symbol_caches_in_memory()` so
  even the shared holdings lookups stay off disk (v0.133.0). Five readers used the file test after v0.95.3 had already
  replaced it, and a viewed fund showed up as saved in all of them.

Naming, so a sweep looks in the right place: **X-ray** is the Portfolio
sub-tab holding the four breakdown cards (`pSubXray`) and has no table of its
own. The aggregated holdings table is a separate sub-tab, `pSubHoldings`,
titled `// portfolio holdings`. There is no such thing as an "X-ray holdings
table".

If a change deliberately applies to only one member of a set, say so in a
comment at the site of the change, so the asymmetry reads as a decision rather
than an oversight.

## Generalise what two or more elements share

The other half of the same rule. When a function is used by two or more elements
of the codebase — two facets, two sources, two cache scopes, two UI tables — see
whether it can be generalised so those elements genuinely share one
implementation, instead of one element getting a near-copy with its own name.

Ask it in both directions:

- **Before writing** a function that resembles an existing one, check whether the
  existing one can take a parameter (the facet, the level, the source, the table
  id) and serve both callers.
- **After changing** a function, check who else does nearly the same thing and
  should now be calling it rather than carrying a diverged copy.

The reason is the consistency rule above: two copies are two places a behaviour
can drift apart, and drift between parallel elements is exactly the failure this
codebase is most exposed to. A single parameterised function makes the shared
behaviour true by construction rather than by everyone remembering to update both
copies. It is also how the existing code is built — `resolve_facet_value`,
`items_at_level` and `_key_at_level` take the facet or level as an argument
rather than existing once per facet.

Generalise where the elements really are the same kind of thing. Where they are
not, keep them separate and say why in a comment — a forced abstraction over two
things that only look alike is its own kind of inconsistency.

## Working agreements

Standing rules from the user. They hold in every session and on every machine.

**Git**

- **Never commit or push without asking first.** Finish the work, say it is
  uncommitted, and wait for the word. Permission covers one batch only and never
  carries to the next round, even in the same session on the same files.
- **"Commit" is not "push".** Do exactly the verb the user used, then stop and
  say what is still unpushed. Never chain a commit and a push in one shell
  command, even with permission for both.
- **Commit straight to `main`.** No feature or release branches for ordinary work.
- **A commit carries source, resource CSVs and documentation, nothing else.**
  Never `ZZ-archived/`, `test files/`, crash dumps or the gitignored user state.
  Read `git status` first: something already staged is not something intended.
  Stage explicitly, not with `git add .`.

**How to work**

- **Work quietly; report once.** The transcript should read as a result, not a
  work log. Use `Edit`/`Write` for file changes, one pass per file; never paste
  file content into a Bash command (heredocs, patch scripts, `sed -i`). Do not
  read regions just to orient, do not read back what was just written, do not
  narrate between steps, and give a verdict rather than a log when verifying.
  The thoroughness stays; only the narration goes.
- **Start or restart the dev server yourself** rather than asking, but check
  `http://127.0.0.1:5000/api/meta` first: on Windows a second instance binds
  port 5000 silently. Note the PID of one you start and stop it afterwards;
  never kill the user's PyCharm instance.
- **Mutating requests go to the portfolio `test2`,** never "test portfolio 1",
  which holds real targets. Prefer a pure-function test over an HTTP call, and
  treat every `PUT` as replace-semantics.
- **Verify UI changes by rendering,** not by reasoning about CSS. Headless Edge
  (`msedge.exe --headless=new --dump-dom`) on a harness page that inlines the
  real styles and component needs no installation. Prefix every modifier class
  in a new component: global one-word utility classes will otherwise land on it.
- **Use the UI's own names.** "X-ray" is the Portfolio sub-tab with the four
  breakdown cards; the aggregated holdings table is Portfolio → Holdings.

**Product rules that came from corrections**

- A breakdown summing to more than 100% can be real leverage. Never silently
  rescale it.
- When a number misleads because its unit or scale is wrong, fix the unit; do
  not add a warning beside it.
- Every data source is offered for every fund data element, including sources
  that can never answer it. "Nothing" is a real answer.
- Resolve a holding by ISIN, then ticker, then CUSIP, then name. An identifier
  match may correct the row's name; a name match never may.
- The backend sends every facet level plus the raw source value as one pack per
  row. The frontend only chooses which level to display, never derives one.
- Facet controls show the current effective node (the deepest level in force),
  not the node the import happened to match.
- Every control where the user picks a facet value uses the shared facet tree
  picker.
- `is_default` in the resource CSVs belongs to the holdings import path and does
  not drive facet selection in the UI.
- A control that changes what the data means persists as a fund-level assertion
  reaching the portfolio and optimiser, not as a browser-side view.
- Cash the user holds personally is reserved off the top as an amount; fund-side
  weights and targets are percentages of the fund side. The two merge only in
  the X-ray.
- A control acting on ticked rows acts only on them and is disabled when nothing
  is ticked. An empty selection never means "all".
- A disabled control means "nothing to do yet", never "you may not": no
  not-allowed cursor. When a control "looks broken", check the affordance first.
- Any operation that contacts an external service and can take more than a
  couple of seconds shows the shared progress bar, not a spinner or frozen button.
- A feature using the AI factsheet helper still does its non-AI work without an
  API key: fetch and store the document, skip only the extraction, and say so.
- Anything the user must declare about themselves to an external site lives in
  `settings.json` and the Settings screen, never hardcoded or decided per request.
- Reach for a row in the resource CSVs before proposing a new code mechanism.
- When a schema change leaves old cached data unusable, purge and re-fetch
  rather than writing backwards-compatible fallback paths.
- Skip fixed-income funds when enriching holdings through Yahoo; classify by the
  effective `primary_asset_class` (override first).

Claude Code settings that travel with the repository are in `.claude/`:
`settings.json` (model, status line) and `statusline-command.sh`.

## Commands

```bash
# Setup (Python 3.12+)
python -m venv .venv && .venv\Scripts\activate    # Windows; bash: source .venv/bin/activate
pip install -r requirements.txt

# Run — serves the app on 0.0.0.0:5000, Flask debug=True (auto-reload on save)
python main.py                    # then open http://127.0.0.1:5000

# Diagnostic scripts (run from the project root)
python tools/inspect_fund.py TDIV.AS [MORE.TICKERS]   # dump raw Yahoo fields behind TER/size/turnover (network, writes nothing)
python tools/data_coverage.py                          # profile-field coverage across the saved listing cache (no network)

# Windows installer (v0.145.0) -> dist/PorxPy-Setup.exe (fixed name, v0.147.2)
pip install -r packaging/requirements-build.txt        # once: PyInstaller
winget install JRSoftware.InnoSetup                    # once: the installer compiler
powershell -ExecutionPolicy Bypass -File packaging/build.ps1
```

The user usually keeps `main.py` running from PyCharm. **Check before
starting another one:** the dev server binds port 5000, and on Windows a
second process can bind the same port without a visible error — so a stray
`python main.py` leaves two instances, requests are answered by whichever
won, and a code change looks like it "didn't take effect" when you are
really talking to a different process. It fails silently and costs rounds
of debugging.

- Is one up, and does it have your change?
  `curl -s http://127.0.0.1:5000/api/meta` returns `version` and
  `build_date` straight from `porxpy/__init__.py`.
- Backend edits: `debug=True` means the stat reloader picks them up. If a
  reload needs nudging, `touch porxpy/app.py`.
- Only start one when nothing answers on that port.
- Since v0.146.0 `main.py` checks too, in source mode as in the installed
  build (`_claim_port`): a second start of the SAME checkout (same
  `data_id`) refuses and says where the first one is, and when anything
  else holds 5000 it serves on 5001–5009 and prints that it did. So read
  its startup lines — a dev server on 5001 means 5000 belongs to
  something else (usually the installed PorxPy), and `curl` 5000 would
  then be talking to that.

There is **no test suite, linter config, or build step** in this repo. Verification is done by running the app and exercising the affected screen, or by the two `tools/` scripts. `test files/` holds sample CSVs for manually exercising the breakdown-upload flow, not automated tests.

The AI factsheet helper needs an Anthropic API key plus the Settings toggle; it is off by default. Since v0.103.0 the key is entered in **Settings → AI helper** and stored in `settings.json` (gitignored, so it cannot reach a commit); `ANTHROPIC_API_KEY` in the environment is the fallback when Settings holds no key. `ai.api_key()` is the single read path — never read the environment directly — and the key must never be logged or returned to the browser: `/api/settings` strips it and reports only `api_key_set` and a masked `api_key_hint`.

## Architecture

Flask backend (`porxpy/`) + one 19k-line vanilla-JS file (`fund_explorer.html`) + JSON files on disk. No database, no frontend framework, no ORM. `main.py` is a banner, a legacy-file check, and `create_app()`.

### Module roles

`app.py` (~6.8k lines) holds every route and is a thin HTTP layer by design — parse, delegate, jsonify. Business logic belongs in:

| Module | Owns |
|---|---|
| `config.py` | Paths, TTLs, and the **registries** other modules read: `FACET_LEVELS`, `FACET_DEFAULT_LEVEL`, `BREAKDOWN_FACETS`, `META_FACETS` (+ `meta_facet_value`, `meta_target_allowed`, `focus_theme_key`), `BREAKDOWN_SOURCES`, `DERIVED_BREAKDOWN_SOURCES` (+ `sources_for_facet`), `HOLDINGS_SOURCES` (plus the variant maps `HOLDINGS_VARIANT_SOURCE` / `HOLDINGS_VARIANT_ROLLUP` and their lookups), `ENRICHABLE_FIELDS`, `CACHE_CATEGORIES`, `OVERRIDABLE_FIELDS`, `FIELD_SOURCES`, `DEFAULT_OPTIMIZER_SETTINGS` (+ `OPTIMIZER_SETTING_BOUNDS`). Does no I/O. |
| `resources.py` | Loads the reference CSVs and resolves any raw string to a canonical facet node at every level (`resolve_sector_tree`, `resolve_country_tree`, `resolve_asset_tree`, `resolve_currency`). Also alias writing and `reload_resources()`. |
| `extractors.py` | Yahoo fetching and per-holding enrichment. `load_fund_data()` is the composition point for `/api/fund` and the portfolio enrichment loop. `enrich_holdings_rows()` is THE holdings-enrichment loop — the fund-page button and the upload commit both call it, and neither may grow a copy. They also ask it the same question: which fields may be filled comes from `utils.enrichment_fields()` alone (v0.100.0), so a caller never carries its own field list. The only thing a caller decides is WHICH ROWS. |
| `resolver.py` | Ticker variant generation and the search helpers behind the resolution chain. The chain itself is ordered in `extractors.get_symbol_info_cached`, by strength of identifier: ISIN → the file's ticker (variants, then the ISIN's country suffix) → CUSIP → the row's country as an exchange hint → name. Documented for users in IMPORT_NEW_FUNDS_GUIDE.md §11b. |
| `breakdowns.py` | Holdings → per-facet levelled breakdown (`rollup_holdings`, `build_fund_breakdowns`), and the portfolio aggregation pass (`aggregate_portfolio_holdings`, `rollup_portfolio_fundlevel`). |
| `utils.py` | Cache I/O (`cache_get`/`cache_put`/`cache_read`/`cache_write`/`cache_purge`), portfolios, settings, overrides, ISIN map. |
| `issuers.py` | Fund-house adapters: where one issuer publishes a fund's factsheet and holdings file, and the impersonating transport that can fetch them. Locates and downloads only — it parses nothing and stores no fund data, so the documents it returns go through the same `factsheet_put` / `upload_commit` paths a manual upload does. |
| `upload.py` / `bundles.py` / `scoring.py` / `targets.py` / `optimizer.py` / `trades.py` / `ai.py` | Holdings-file parsing; fund/portfolio bundle export-import; percentile scoring and peer groups; target-vs-actual deviation **and the target-set CSV** (`targets_to_csv` / `targets_from_csv`); greedy design solver (`optimise_portfolio`); atomic cash↔position trades; factsheet extraction via the Anthropic API. |
| `report.py` | The portfolio report PDF (v0.141.0): LAYOUT only. Its route feeds it the payloads of `/view`, `/price_history` and the scores by calling those routes in-process, so a report number and a screen number are one computation — keep it that way rather than recomputing anything here. reportlab for pages, matplotlib through the object API + Agg (never `pyplot`: the server is threaded), pypdf to append factsheets. |

### The four invariants worth knowing before editing

**1. Facets are trees, and every level travels together.** A facet is one thing whose value is a tree — never sibling facets. `FACET_LEVELS` lists levels finest-first (`sector`: `sub_sector`→`sector`→`super_sector`; `country`: `country`→`region`→`super_region`; `asset_class`: `sub_class`→`asset_class`→`super_class`; `currency` has one level of the same shape so no consumer branches on arity). Storage keeps the whole tree **plus the stated level** the source actually asserted. Every endpoint emits every level; the level *selector* is a browser-side view. `FACET_DEFAULT_LEVEL` is fixed per facet and must never be computed from the data — "deepest available" would let one factsheet upload silently change the grain a target is measured at.

**2. The cache splits listing-level from fund-level data.** `cache/listings/<ticker>.json` holds what differs per listing (profile, price history, upload prefs); `cache/funds/<isin>.json` holds properties of the fund itself (holdings, sectors, asset class, asset allocation, uploaded breakdowns). Two share classes of one ETF share the fund file, so a holdings upload against either listing is visible from both. Per-category TTLs live in `DEFAULT_CACHE_CONFIG`; `holdings` and `uploaded_breakdowns` set `manual_refresh_only` — a present entry is always a hit, and only `force=True` bypasses it. Both of those slots are **source-keyed**: they hold one entry per supplying source (`holdings` → yahoo / factsheet / upload, via `utils.holdings_get` / `holdings_put`; `uploaded_breakdowns` → upload / factsheet per facet), so writing one source never overwrites another, and which one is in effect is an override applied on read. Never reach into either slot directly — go through its accessors, or a new source will be invisible to whatever you wrote.

**3. `cache/` is losable; the project-root JSON is not.** `portfolios.json`, `settings.json`, `overrides.json`, `isin_map.json` are user state and are never auto-purged (all four are gitignored). "Project root" means `config.DATA_DIR`: the same directory when run from source, but `%LOCALAPPDATA%\PorxPy` in the installed build (v0.145.0), whose program directory is read-only. So anything PorxPy WRITES must be a path under `DATA_DIR` (`BASE_DIR` is its old name and still means it), and only what ships and is only READ — the page, the released resource CSVs — comes from `APP_DIR`. Never derive a path from `__file__` outside `config.py`: in the frozen build it points into the bundle. Create directories with `parents=True` — on a first run the data root itself does not exist yet. Factsheets under `cache/factsheets/` are the deliberate exception — fetched artefacts, but never expired, because nothing replaces a document the user went and found.

**4. Overrides are a view, not a mutation.** `overrides.json` is keyed by ISIN then field (`{value, source, ts, note}`), applied on read in `load_fund_data`. They are fund-level, so every portfolio holding the ISIN sees them, they survive refetch, and clearing one restores the fetched value with no round-trip. Never write an override back into the cached fetch.

Related: an unresolvable facet value is `unknown` (with the raw text preserved for the "Resolve unmatched values" dialog), never its own bucket — and `unknown` (a closable gap) is distinct from `n/a` (question doesn't apply). Resolution happens at *derivation* time, so adding an alias to a resource CSV fixes every past extraction on the next read with no migration.

### Reference CSVs (`resources/`)

All share one schema: `type,name,description,parent_name,matches,is_default,attrs`. `parent_name` is singular — that is what makes each tree a chain by construction. `matches` carries every spelling that should resolve to the row (alpha-2/alpha-3, numeric ISO, index names, non-English labels). Files are fingerprinted, so Tools → **Reload resource files** picks up edits without a restart.

Current files: `Asset_definitions.csv`, `Geography_definitions.csv`, `Sector_definitions.csv`, `Currency_definitions.csv`, `Primary_asset_class_definitions.csv`.

Two easily-confused things: the **asset tree** (`Asset_definitions.csv`) is the vocabulary a *breakdown* rolls up to — a distribution over holdings. `Primary_asset_class_definitions.csv` is a single classification of *the fund itself*, captured from a source and never derived from holdings. A 60/40 fund is `mixed` in the second while its breakdown is 60/40 in the first. Peer-group selection reads the classification.

### Request flow

`/` serves `fund_explorer.html` statically; the page then calls `/api/*` (`API` is the origin that served the page, falling back to `http://localhost:5000` only when the page is opened as a file — the installed build may run on another port, v0.145.0). `/api/fund` → cache lookup → on miss `extractors.load_fund_data` fetches, applies overrides, writes back → response carries profile, price history, the four breakdown cards (each from its configured source, each with all its levels) and merged holdings. `/api/portfolios/<pid>/view` is the same plus a `breakdowns.py` aggregation pass that weights each fund's facet breakdown by allocation, once per level.

External services: Yahoo Finance (always), OpenFIGI (ISIN→ticker), justETF (opt-in, ETFs only), Anthropic API (opt-in, factsheets only), the fund houses' own sites (only on "Get latest Factsheet and Holdings").

## Conventions

- **Version lives only in `porxpy/__init__.py`** (`NAME`/`VERSION`/`BUILD_DATE`), exposed via `/api/meta`. Bump `0.x.0` for features/refactors, `0.0.x` for fixes (a batch containing both takes the minor bump), and add a matching `CHANGELOG.md` entry (Keep a Changelog-ish, newest first, prose that explains the cause rather than just the symptom). Bump once per batch of work handed over, not once per session — a follow-up round reusing the previous round's number leaves "which build am I running?" unanswerable.
- **A version bump updates EVERY `.md` file** — except the two design
  proposals, `DATA_FEED_ARCHITECTURE.md` and `FUND_PERFORMANCE_INDICATORS.md`,
  which describe what is not built yet and carry their own version and
  version history (see Design docs). This is a standing rule, not a
  best-effort. When the version in `porxpy/__init__.py` moves, walk the whole
  set of Markdown files and either update each one or confirm it is still
  correct: `README.md` (top stamp, the `Version` section at the bottom, the
  feature tour, the documentation map), `GETTING_STARTED.md` and
  `IMPORT_NEW_FUNDS_GUIDE.md` (both quote the startup banner, so both carry a
  version number in prose), `FACET_TREE.md` and `OPTIMIZER.md` (their stamps
  *and* their Known open issues sections, re-verified against the running code
  rather than carried forward on trust), `CHANGELOG.md`, `WISHLIST.md` where a
  shipped feature closes a deferred idea, and this file where the change alters
  how the codebase is worked on. The docs are parallel by construction and each
  claims to describe a named release: a stamp that lags does not fail loudly, it
  quietly makes every claim in the file untrustworthy without saying which ones
  went stale. Hand back the list of documents you checked, so the sweep is
  visible rather than assumed.
- **The fund set and the installer live on one rolling release,
  never in the repository.** The repo has exactly ONE GitHub release,
  tagged `current` and marked Latest, holding `PorxPy-Setup.exe` and
  `porxpy_funds.zip` under those fixed names. The user keeps no older
  copies (v0.147.3): an update REPLACES the file on that release
  (`gh release upload current <file> --clobber`), so
  `.../releases/download/current/<file>` is a permanent link the docs,
  the README badge and `config.PRELOADED_FUNDS_URL` hardcode. Being
  Latest, it also answers the `.../releases/latest/download/<file>`
  links of v0.146.0–v0.147.2 installs and older docs. Never create a
  second release, never put a version or date in either filename (the
  CHANGELOG, the exe's file properties and the bundle's own
  `manifest.json` carry those), and never track `dist/` or
  `PreLoadedFunds/*.zip`: git keeps every committed version of a file
  for ever, so each 85 MB update would have grown every clone
  permanently, and a tracked zip broke `git pull` for every clone
  whose owner had re-exported over theirs (git cannot merge one).
- **Publishing an update to `current` is Claude's job.** The user does
  not upload these files. Installer: build it (`packaging/build.ps1`,
  which uses `.venv1`) and upload with `--clobber`. Fund set: upload
  the user's new export renamed to `porxpy_funds.zip`. Then move the
  tag to the commit the files came from (`git tag -f current` and a
  push of the tag — which, like any push, needs the user's word), set
  the release notes to the version now in it, and check that both
  `.../download/current/...` links answer 200.
- **Comments record decisions, including rejected ones.** `config.py` in particular explains why sibling facets were backed out, why there is no geographic super-region, why a key was renamed. When changing something these comments cover, update the rationale rather than deleting it — and match the density: this codebase documents *why*, not *what*.
- **Docstrings are Google-style with an explicit "why this exists" paragraph**, on modules and non-trivial functions alike.
- Backend files are large and single-purpose; add to the existing module that owns the concern rather than creating a new one.

## Design docs

`README.md` (user-facing, also the fullest architecture write-up),
`OPTIMIZER.md` (solver internals) and `FACET_TREE.md` (the four facet
trees: asset, sector, geography, currency — how they behave today, plus
the v0.70.0 design record that produced them). All three carry a version
stamp naming the release they describe; keep it current when you edit
them, and check it against `porxpy/__init__.py` before trusting a claim.

`README.md` opens with a table saying which question each document owns.
When a document is added, renamed or given away part of its subject,
update that table in the same change — it is the only place the split is
stated, and a reader who cannot find `FACET_TREE.md` will not know to
look for it.

The two user-facing guides are `GETTING_STARTED.md` (install, import the
fund set downloadable from GitHub as `porxpy_funds.zip`,
and design a first portfolio: cash, targets, optimiser) and `IMPORT_NEW_FUNDS_GUIDE.md`
(everything about getting one more fund in and fully described). They
carry the same version stamp as the design docs, and the installation
procedure lives in the first of them alone — README and the import guide
point at it rather than repeating it.

`DATA_FEED_ARCHITECTURE.md` and `FUND_PERFORMANCE_INDICATORS.md` are
design PROPOSALS, written in Dutch: how fund data should be fetched and
maintained (fallback chains, validation, pins, scheduler) and how
performance indicators should be classified and coloured. They are not
descriptions of the running code, so they do not carry a release stamp.
Each has its own version number, a version history table at the top, and
— in the architecture document — a decision log (B1, B2, …) whose entries
are also worked into the body. Edit them by adding a version history row
and, for a decision, a B-entry with its reasoning; mark anything proposed
but not yet confirmed by the user as such. They also have to stay in
step with each other: the indicators document holds what is specific to
indicators and refers back for everything else.

`WISHLIST.md` holds possible future enhancements — things worth doing that
nobody has promised. It is deliberately not a defect list: add an idea there
when it is deferred, and a bug to the owning document's Known open issues
instead.

`OPTIMIZER.md` §13 and `FACET_TREE.md` §17 are **Known open issues** —
verified defects, kept separate from the deliberate design boundaries in
the surrounding sections. Read the relevant one before concluding that
something is broken in a new way. Each document owns the issues of its
own subject; do not copy an issue between them.
