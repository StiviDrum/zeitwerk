# TASKS.md – Zeitwerk milestone checklist

Tick boxes as you go (`- [x]`). Add short notes/findings under a task when useful. Milestones follow SPEC §8.

## M0 – Scaffold (before 0.1)

- [x] Ask Steven for the repo URL, clone, check tooling (see AGENTS.md §0)
  - Repo: https://github.com/StiviDrum/zeitwerk, cloned into `Zeitwerk/zeitwerk/` (kit folder stays outside).
  - Steven works on native Windows (no WSL2, no Docker). Python upgraded to 3.14.10; `gh` installed. HA needs `fcntl`/`resource` → `scripts/win_shims/` + Windows-only pytest plugin let `scripts/test` run natively; CI stays on Linux.
  - HA 2026.10 replaced `voluptuous` with `probatio` (drop-in API). Code must import via a compat shim so HA 2026.6 (min version) still works.
- [x] Copy `docs/`, `AGENTS.md`, `CLAUDE.md`, `.cursor/rules/` from the kit into the repo
- [x] Repo layout per SPEC §6 (`custom_components/zeitwerk`, `frontend/`, `tests/`, `scripts/`, `config/`)
- [x] `manifest.json` (domain `zeitwerk`, `config_flow: true`, `iot_class: calculated`, `integration_type: service`, version `0.0.1`, codeowners, documentation + issue_tracker URLs from the repo URL), `hacs.json`
- [x] `pyproject.toml` (ruff config, pytest config), `requirements_test.txt` / dev deps
- [x] Frontend: `package.json`, `tsconfig.json`, Rollup config, Lit 3, ESLint + Prettier, Vitest; build output into `custom_components/zeitwerk/frontend/zeitwerk-card.js`
- [x] `scripts/setup`, `scripts/develop`, `scripts/lint`, `scripts/test`; `config/configuration.yaml` with the heating test bed (AGENTS.md §4)
  - Bash scripts (Git Bash on Windows). `develop` copies the integration into `config/custom_components` (no symlinks on Windows) – rerun after backend changes.
  - Holiday/Workday integrations are UI-only → add once via UI in the dev instance.
- [x] `.github/workflows/validate.yml` (hassfest, HACS action, ruff, pytest, eslint, vitest, build) and `release.yml` (on tag: build frontend, zip `custom_components/zeitwerk` as `zeitwerk.zip`, attach to GitHub release)
- [x] `.gitignore`, `LICENSE` (MIT, Steven Glab), `README.md` skeleton (en + de), `CHANGELOG.md`
- [x] First push, CI green
  - HACS validation only works on public repos → job skipped while the repo is private.
  - 2026-11-04: repo public, description + topics set → HACS validation runs and is green.

## 0.1 – Backend core

- [x] `model.py`: Plan, Profile, DayType, Block, Override, Activation, Holidays, Options (dataclasses, to/from dict)
  - `schema.py`: structural + semantic validation (refs, overlaps on the 24 h circle, one day type per weekday, gaps allowed → default profile). Actions/conditions stored as given, validated with `cv.SCRIPT_SCHEMA` / `cv.CONDITIONS_SCHEMA` + HA async validators. `compat.py`: probatio/voluptuous.
- [x] `store.py`: load/save, schema version 1, migration hook, debounced save
- [x] Config flow: single instance, no options yet
- [x] `engine.py`: day type resolution (incl. holidays both modes), active profile (activation → overrides → block → default), next change computation, blocks across midnight, one timer per plan, state listeners for condition entities, DST-safe via `dt_util`
  - Pure maths in `schedule.py` (day type, holidays both modes, midnight spill – today's block wins, 24:00, next change, preview, DST). All instants UTC internally (same-tz aware datetimes compare by wall time!). DST rule: gap times start at first valid instant; repeated hour holds the state of the end of the first pass. Runtime in `engine.py` (PlanRunner per plan) + `manager.py` (CRUD, storage, runners start via `async_at_started`). Holiday sources in `holidays.py` (calendar via `calendar.get_events`, workday via state + `workday.check_date`; Workday cannot detect a holiday on a non-working weekday). Extra sources: `disabled`, `forced`.
- [x] `executor.py`: run profile actions with `Script`, own `Context` so manual changes can be detected later
- [x] Apply only on change; `reapply_on_start`; `reapply_on_profile_change`
  - `last_applied` is persisted → with `reapply_on_start: false` a restart only applies if the profile changed meanwhile.
- [x] Entities per plan: `switch`, `sensor …_profile` (attributes per SPEC), `sensor …_next_change` (timestamp), `binary_sensor …_active`; one device per plan
  - Extra profile attributes: `forced_until`, `error`. next_change is empty while an override is active or nothing changes within 8 days.
- [x] Services: `apply`, `set_profile_value`, `skip_next`, `force_profile` (+ plan CRUD services or websocket-only – decide, document in README)
  - Decision: plan CRUD is websocket-only; services are for automations. Added `clear_force` to undo force/skip.
- [x] WebSocket API: `plans/list|get|create|update|delete|subscribe`, `preview`; admin checks; validation
  - subscribe sends `init` with all plans, then `added`/`updated`/`removed` events (plan incl. `status`).
- [x] Tests: everything in AGENTS.md §5 that applies to the engine, incl. DST days and restart
  - 67 tests (schema, schedule maths, engine, entities, services, websocket). Manual override tests come with 0.3.
- [x] Dev instance: heating reference case created via websocket/service script (`scripts/seed_reference_plans.py`) and observed working
  - Recommended dev environment since 2026-11-04: WSL2 Ubuntu 24.04, repo in `~/zeitwerk` (Python 3.14 from deadsnakes, Node 22 from NodeSource, git uses the Windows credential manager). `scripts/develop` symlinks the integration and lets HA install component requirements.
  - Fallback native Windows: `scripts/win_shims/run_hass.py` skips HA's OS check + signal handlers; `default_config` replaced by an explicit list (usb/dhcp/ffmpeg fail on Windows); `--skip-pip`.
  - Checked live: 5 plans seeded, vacation override, force/clear, set_profile_value, activation off/on, switch off, restart with reapply.
- [x] Release v0.1.0

## 0.2 – Card: week grid + profile quick view

- [x] Card registers itself (static path + extra JS url), appears in the card picker with preview
  - API checked against HA 2026.10.4 (`hass.http.async_register_static_paths` + `StaticPathConfig`, `frontend.add_extra_js_url`). URL carries a content hash (`?v=<sha256[:12]>`) → cache busting after updates and dev rebuilds. Async `getStubConfig` picks the first plan. Verified in the dev instance: module listed in the frontend index, file served identically.
- [x] `view: week`: header, status chips, profile sliders, day-type tabs, week grid, now-line (DESIGN.md)
  - Editor sheet is a native `<dialog>` (`showModal`, top layer) – not clipped by transformed dashboard containers, inherits theme variables. Header subline may wrap to two lines.
- [x] Tap block → editor sheet (profile, start/end steppers, preview, delete, save) – writes via websocket
  - „Auch übernehmen für“ chips belong to the 0.4 copy task. Editing requires admin; non-admins get a hint.
- [x] Long-press empty track → new block; overlap handling (new block splits/trims existing ones; unit-tested)
  - New block: 2 h or until the next block. A block with the default profile only clears its range. Touching blocks of the same profile are merged. Evening blocks ending 24:00 are never merged into a midnight block (would change which day type the morning belongs to).
- [x] Profile quick view: detect "single entity, single value" actions and render a matching slider/select/switch
  - Number (input_number/number min/max/step/unit, climate min/max_temp, %), select (`options`), on/off (`turn_on`/`turn_off`, changed via plans/update → admin). Values via `zeitwerk.set_profile_value`, 400 ms debounce, optimistic until the backend confirms.
- [x] Live updates via subscribe; error/empty states; `de` + `en`
  - `shouldUpdate` only reacts to the plan switch, quick-view entities, language and dark mode. Now-line: CSS var + caption text updated once a minute.
- [x] Vitest: time maths, snapping, overlap/merge, midnight blocks
  - 37 tests (time incl. DST via `Intl`, blocks/overlaps/midnight, row segments, quick view).
  - Manual UI check: `frontend/dev/preview.html` (mocked hass) clicked through in headless Chromium (edit, new block, slider, delete, plan switch, tabs, light/en, missing plan, non-admin) – no runtime errors. Steven still to try it in the real dev dashboard.
- [x] Release v0.2.0
  - Bundle 65.6 KB / 19.7 KB gzip.

## 0.3 – Overrides, activation, manual override

- [x] Rules page: overrides list (drag to sort), add/edit with HA condition editor, all/any toggle, live "aktiv" badge
  - Rules page and editors are in-card sub-pages, not modal dialogs: HA's condition editor opens its own dialogs at the document root, which a modal `<dialog>` would make inert. `ha-selector` is lazy → loaded via `loadCardHelpers` + tile card editor; JSON textarea fallback. Drag via pointer capture on the handle, ↑/↓ on the focused handle as keyboard alternative. Delete needs a second tap („Wirklich löschen?“).
- [x] Activation: conditions, all/any, `when_inactive`, `reevaluate`; status in header („pausiert – …“)
  - Pause reason = current state of the first failing condition's entity („Heizperiode: Aus“).
- [x] Manual override `until_next` (context-based detection), `ignore`, `minutes:<n>`; shown as hatch in grid/timeline
  - `manual.py`: per target only the value a profile sets is watched (climate `temperature`, light `brightness`, cover `current_position`, state otherwise); a change to exactly the active profile's value is an echo (devices reporting back with a fresh context). `until_next` holds while the effective profile is unchanged and blocks re-applies (restart, profile edit). `minutes:<n>` holds across profile changes and re-applies at the end. `apply` / `force_profile` end it. Timeline hatch follows with the timeline view (0.4).
- [x] Tests for all of the above
  - Backend 79 (10 new: until_next incl. restart and profile edit, echo, override ends manual, ignore, minutes both cases, apply/force, watch keys, attribute filter). Frontend 43 (condition summaries, pause reason, ids, reorder, zoned day maths). Rules page clicked through headless with the mocked preview (drag, keyboard reorder, all/any, when_inactive, reevaluate, add with validation, delete, activation editor, pause, manual chip) – no runtime errors. Not yet checked: HA's real condition editor inside the card (needs a logged-in dev instance).
- [x] Release v0.3.0 → Steven can start the parallel run of the heating plans (SPEC §9)
  - Bundle 99.0 KB / 27.3 KB gzip.

## 0.4 – Holidays, timeline, drag, copy day

- [x] Holiday settings UI (source: Holiday calendar or Workday binary_sensor; mode off/like_day/own_day_type; next holidays preview)
  - Section on the rules page. Sources = `calendar.*` + `binary_sensor.*` with a `workdays` attribute. `own_day_type` reuses a day type without weekdays or creates „Feiertag“. Preview via new `zeitwerk/holidays/upcoming` (works for sources no plan uses yet; Workday only knows ~8 days ahead – hint shown).
- [x] `view: timeline` with `tags` filter
  - Subscribes to all plans, `zeitwerk/preview` for today's segments (refetched 1 s after plan changes and at midnight). Clock and now-line updated per minute without re-render.
- [x] Drag block edges (touch + mouse, snap, keyboard alternative)
  - Invisible 22 px handles on both sides of an edge (44 px target), window-level pointer listeners so re-renders don't break the drag, click after drag suppressed. End may be dragged past midnight. Keyboard: ←/→ move, Shift = end, Alt = start (saved 0.8 s after the last key).
- [x] „Tag kopieren auf …“ / „Auch übernehmen für“
- [x] Release v0.4.0
  - Tests: backend 80, frontend 47 (`dragBlock`, `copyDayType`). Headless click-through of drag, keyboard, also-for, copy, holidays (own day type → tab + row), timeline (tag filter, manual hatch, empty state) – no runtime errors. Bundle 122.9 KB / 32.7 KB gzip.

## 0.5 – Polish

- [x] Visual card editor (`getConfigElement`, `getStubConfig`)
  - `ha-form` with select/boolean/number selectors (plan list from `plans/list`, tags with custom values); native fallback form. `getStubConfig` is async and picks the first plan.
- [x] Plan creation wizard in the card (name, icon, profiles with target entity + values, initial day types)
  - `wizard.ts` (pure, tested): domain → action (`set_value`, `set_temperature`, `select_option`, `light.turn_on` brightness_pct, cover position, fan percentage, turn_on/off). Entity picker via `ha-selector` (text + datalist fallback), `ha-icon-picker` if available. One target entity per wizard-created plan.
- [x] Complete translations, repairs/issues for broken entity references
  - `issues.py` (not `repairs.py`, that name is HA's platform for fixable flows). Checked on runner start, plan change and entity registry updates. en/de key sets identical (42 keys); card strings are type-checked for both languages.
- [x] `compact` mode, light-theme check, `getGridOptions`
  - Light theme: success chip text mixed with the text colour for contrast. Fixed label overflow on narrow blocks (found in the headless check).
- [x] Release v0.5.0
  - Backend 83 tests, frontend 54. Headless click-through of all views incl. wizard and editor (an earlier flaky run came from the test script's fixed 200 ms waits; now explicit waits, 10/10 green). Bundle 146.5 KB / 37.5 KB gzip.

## 0.5.1 – Fix found in Steven's first install

- [x] Card not found in the picker (endless spinner): HA imports `extra_modules` in parallel with `app.js`, which installs a scoped custom element registry polyfill and swaps `window.customElements`. Elements defined before the swap are invisible to HA ("Custom element not found"). Fix: `register.ts` defines all elements after `customElements.whenDefined("home-assistant")` (immediately outside HA). Unit-tested with a swapping fake registry.
  - Verified in the dev instance with a real login (headless Chromium, service workers blocked – a fresh profile otherwise reloads once while the SW installs): picker preview renders, week + timeline cards in a real dashboard, HA's condition editor in the override editor, HA entity + icon picker in the wizard. `Cannot read properties of undefined (reading 'addEventListener')` also appears on HA's history page → HA's own, not Zeitwerk.

## 0.5.2 – Feedback from Steven's first use

- [x] Edit single weekdays: block editor offers „Gilt für: Werktag (Mo–Fr) / nur Mittwoch“; `detachDay` moves the weekday into its own day type (reused if it already exists), tested.
- [x] Drag in the block editor: handles and the whole block in the preview bar (pointer capture, snapped).
- [x] „Cannot leave the window“: not reproducible here (desktop + touch emulation in real HA close fine). Removed the cause class anyway: the editor is an in-card page, no modal `<dialog>` any more (no focus/inert fights with HA dialogs or pop-ups).
- [x] Overrides / Activation / Holidays grouped as „Plan-Einstellungen“ (one entry with summary → menu → separate pages).
  - Verified in real HA on a touch-emulated phone: only-Wednesday save, handle drag 22:00 → 23:00, X closes a new block, all three settings pages and back.

## 0.6.0 – Day editor (Steven's redesign)

- [x] Main grid read-only, no tabs; tap a day → day editor (in-card page) with all blocks on a 24 h bar: add (tap empty / „+ Block“), select, delete, drag handles/blocks (stop at neighbours, 0:00/24:00), profile + steppers for the selected block.
- [x] Save → choose further days (Mo–So, Ft; quick Mo–Fr / Sa–So / Alle); their blocks are replaced. Discard confirmation for unsaved changes.
- [x] No blocks across midnight in the card (bundle 146.4 KB / 36.8 KB gzip); `weekToDays` splits existing ones (today's blocks win, as in the engine), `daysToWeek` regroups identical weekdays into day types (existing ids/names kept when the weekday set is unchanged, new ones named „Mo–Fr“, „Mi“).
- [x] Removed tabs, single-block editor, also-for, copy day. SPEC §5 and DESIGN updated.
  - Tests: frontend 72 (day-plan: split/regroup/apply, gaps, add, drag). Verified in real HA on a touch-emulated phone: drag 22→23, add 06:00 block, apply to Wed+Thu (others unchanged, regrouped), delete + X asks to discard and leaves the plan unchanged.

## 0.6.1 – Polish from Steven

- [x] Dashed lines at 6/12/18 h across all rows; axis labels positioned exactly on them.
- [x] Day chip: weekday only (+ „Feiertag“ on holidays), no auto day-type names.
- [x] „Regeln“ instead of „Plan-Einstellungen“; „?“ help (click toggles text, native tooltip on hover) on the rules menu and each rules page.
- [x] Block labels HH:MM–HH:MM in grid and day editor.
- [x] Profile slider: custom `role="slider"`; touch needs a 350 ms hold (movement before = scroll, ignored), mouse immediate, keyboard arrows/Home/End.
  - Verified in real HA (touch emulation): quick swipe leaves 22 °C, hold + drag changes the value; help shows 3 paragraphs.

## 0.7.0 – Full control via services (assistants / MCP)

- [x] `days.py`: backend port of the card's day logic (per-weekday blocks, midnight split, regroup into day types).
- [x] Services `get_plan` (SupportsResponse.ONLY), `set_day_plan`, `set_override`, `remove_override`, `update_plan` (merges activation/holidays/options), `create_plan` (optional response), `delete_plan`; admin check via `call.context.user_id` (no user = automation = allowed).
- [x] Profile sensor attributes `plan_id`, `profiles`, `overrides` (unrecorded).
- [x] Detailed de/en service descriptions (concepts, formats, the `for:` caveat) – what an assistant sees via MCP.
  - Tests: 9 new (day logic, get_plan, set_day_plan incl. validation, geofencing override end-to-end, update/create/delete, admin check). Backend 92.
  - SPEC §4 lists only the original four services; the editing services are an addition requested by Steven (2026-11-04).

## 0.8.0 – Profiles editor, undo, duplicate, plan control services

- [x] Services `enable` / `disable` (one, several or all plans), `apply` for several/all plans, `duplicate_plan` (copy starts off); ws `zeitwerk/plans/duplicate`.
- [x] Max 5 profiles (schema); removing a profile drops its blocks and points overrides/`when_inactive` at the default profile (backend `replace_missing_profiles` + card).
- [x] Card: profiles page (gear next to „Profile“): name, icon, colour palette, default profile, add/delete (1–5), one entity for all vs own entity rows per profile, HA action editor for complex profiles.
- [x] Staged block labels (measured width: span / start / none, title with the span) in the grid and day editor; removed the „Jetzt …“ caption.
- [x] Undo bar (10 s) after card changes incl. sliders; conflict check against the plan after the change.
- [x] Duplicate plan in the rules menu and as wizard template; wizard capped at 5 profiles.
  - 2026-11-05: home-assistant/brands no longer accepts custom integrations (PR template, Brands Proxy API since HA 2026.3) – local `brand/` folder is the way; nothing to submit.
  - Verified in the dev instance: services via websocket call_service, profiles page with HA entity/icon pickers, save + undo.

## 0.8.1 – Cleaner header

- [x] Today's grid row outlined; chip row removed; reason line in the header only for override / forced / manual / holiday.
- [x] README header without `<picture>` and relative paths (HACS renders README text otherwise).

## 0.8.2 – Configuration page

- [x] „Regeln“ → „Konfiguration“ with sections Regeln / Plan; edit plan (name, icon, tags) and delete plan (confirmation) in the card.

## 0.8.3 – Cleanup and performance

- [x] Dead code removed (old block dialog helpers, tabs/copy CSS, unused strings), shared page styles, one `action_targets` helper.
- [x] Card: cached localizers, Intl formatters and watched entity ids; CSS minified at build time (197.7 → 174.8 KB). All 44 page screenshots (dark/light) pixel-identical before/after.
- [x] Engine: lazy boundary search (equivalence test incl. DST), unchanged timer kept.

## 1.0.0-rc.1 – Release candidate

- [x] Diagnostics (config entry + device), issue forms, sort profiles by dragging, README screenshots.
- [x] Released as `v1.0.0-rc.1`, not marked as pre-release (Steven, 2026-11-05).

## HA 2026.11 compatibility (2026-11-05)

- [x] Dev/test environment on HA 2026.11.0 + frontend 20261028.4; official `pytest-homeassistant` (beta b6, installed `--no-deps`) replaces `pytest-homeassistant-custom-component` (broken on 2026.11: httpx alias). Test imports via `tests/ha_testing.py` work with both packages.
- [x] CI: main job on 2026.11, compatibility job on 2026.10.4.
- [x] Checked the 2026.10/11 developer changes: DeviceInfo dataclass (we only use keyword construction), config entry functions may keep returning bools (custom integrations), `step_id` already passed, no `ha-md-list`, no UNDEFINED, no `DeviceEntry.config_entries`. Added manifest `categories: ["helpers"]`.
- [x] Real instance on 2026.11.0: week/day editor/undo, profiles (entity/icon/action editors), override condition editor, holidays, plan edit, timeline, wizard, card picker/editor, diagnostics download, brand icon via `/api/brands`. No console errors, no deprecation reports.
- [x] Switch to the final `pytest-homeassistant` 2026.11.x release when published (drop `requirements_test_plugin.txt` / `--no-deps`). Done 2026-11-14 with 2026.11.1.
- Note: HACS is now the built-in Marketplace (existing installs migrate automatically; categories are used for browsing).

## Timeline card: plan selection and detail view (2026-11-05)

- [x] `plans:` option (card editor checkboxes) – only these plans, in this order; tags still filter.
- [x] Tap a timeline plan → full week view in the same card (back button); detail plan kept in sync via the all-plans subscription.
  - Verified: mock preview (detail, day editor, profiles, back, keyboard, filter, fallback editor) and dev instance on HA 2026.11 (detail, HA form editor with plan checkboxes). Other pages pixel-identical.

## Wizard with the full profiles editor (2026-11-05)

- [x] `zeitwerk-profiles` can be embedded (`embedded`, `result()`); the wizard uses it instead of the single target entity, so new plans get the full profile model right away. Name suggested from the shared entity.
- [x] Wizard logic reduced to plan basics (`buildPlan(draft, profiles, defaultId)`); unused strings/CSS removed.
  - Verified: preview (validation, shared entity, per-profile light row, create payload) and dev instance on HA 2026.11 (HA entity picker, plan created and running). Profiles page unchanged (pixel diff only from mock data).

## 1.0 – Publish

- [x] README with screenshots (light + dark, rendered from the dev instance with demo plans), full docs of services, entities, websocket API
- [x] Brand assets: shipped locally in `brand/` (brands repo closed for custom integrations since HA 2026.3)
  - 2026-11-04: Steven's icon/logo (SVG) in `docs/brand/`; PNGs (icon 256/512, logo 360×128/720×256, light + dark lettering) rendered with Inter and shipped in `custom_components/zeitwerk/brand/` – HA 2026.10 serves local branding of custom integrations (verified: icon on the integrations page). Not yet submitted to home-assistant/brands (HACS list icon) – needs Steven's OK.
- [ ] HACS default repository submission checklist (ask Steven before submitting)
- [x] Release v1.0.0 (2026-12-08, same code as rc.11)

## Resume points and resume button (2026-11-14)

- [x] Day types get `resume_points` (HH:MM) and `resume_forced`; stored only when set (no storage migration). Schema sorts/deduplicates, rejects 24:00.
- [x] Engine: a resume point since the start of a manual change ends it and re-applies the current profile; with `resume_forced` it also ends a forced/skipped profile (`forced.since` stored). Overrides are never ended. Still one timer per plan (resume point only joins it while a manual/forced state is active). Missed point while HA was down → ends on start.
- [x] Service `zeitwerk.resume` (manual + forced, overrides keep priority); `set_day_plan` takes `resume_points`/`resume_forced`, `get_plan` returns `resume` per weekday.
- [x] Card: day editor section „Rücksetzpunkte“ (+ / − / ×, checkbox „Auch erzwungenes Profil“), saved for the selected days and part of day-type regrouping; dotted markers in week plan, timeline and editor bar; „Fortsetzen“ button in the header reason line and the timeline row.
- [x] Tests: `tests/test_resume.py` (schema, holidays, forced filter, DST spring/autumn, midnight-crossing block, restart, override priority, service, unload), `frontend/tests/resume.test.ts`.
  - Verified: mock preview (day editor add/check/save for Mo–Fr → payload, markers, resume button → `zeitwerk.resume`, no console errors). Not yet clicked through in the HA dev instance (no login available in this session).

## Day editor: drag resume points, typed times (2026-11-14)

- [x] Resume point knob above the bar (drag, snap to `time_step`, live tooltip, refuses taken times; keyboard ←/→).
- [x] Time text fields for block start/end and resume points (`parseTimeInput`: „7“, „730“, „7:30“, „7.30“, „24:00“ for ends only); block times clamp at neighbours; invalid input flashes red and reverts.
- [x] Steppers fit on 390 px phones (44 px buttons kept).
  - Verified: mock preview with playwright (drag 13:00 → 09:00, typed 15:30/24:00, 7:45, invalid „99“ reverted, ←/→ on the knob, saved payload), no console errors. Tests: `frontend/tests/time-input.test.ts`.
- [x] Resume knob alignment (2026-11-14): knob, dot and line share one centre (measured in the preview: all at x = 208.91 px = 13:00); drag label beside the line.

## Manual value in the header, weekday for far times (2026-11-14)

- [x] Plan header shows „Manuell <set value>“ during a manual change (was: scheduled profile); timeline row and header use the watched attribute (`manual_attribute`, e.g. `temperature` for `climate`) instead of the entity state.
- [x] `zonedWhen`: times ≥ 24 h ahead get the short weekday („ab Mo 05:15“), everywhere „ab …“/„bis …“ is shown. Tests: `frontend/tests/zoned-when.test.ts` (24 h boundary, time zone weekday, year end).
  - Verified: mock preview (manual + far/near next change, header and timeline, no console errors). Not yet in the HA dev instance.
- [x] Rule changed (Steven, 2026-11-14): weekday whenever the time is not today, also within 24 h.
- [x] Checked in the HA dev instance (HA 2026.11.0, 2026-11-14, Saturday 23:05): header „Absenkung 18,0 °C · ab So 08:00“; manual change via `input_number.set_value` → „Manuell 20,0 °C · bis So 08:00 → 21,5 °C“; resume point 23:45 typed in the day editor and saved for Sa+So → „bis 23:45 → 18,0 °C“; „Fortsetzen“ → value back to 18.0; timeline view with „ab Mo 07:30“ for the office. No console errors, no errors in the HA log. Test data restored afterwards.

## Minimum Home Assistant 2026.11 (2026-11-14)

- [x] Steven's decision: `hacs.json` minimum 2026.6.0 → 2026.11.0 (CI only ever covered 2026.10/11).
- [x] Removed backward compatibility: `compat.py` (probatio/voluptuous) → `import probatio as vol`; `getattr(…, "async_unload")` fallbacks for scripts and condition checkers; test helper switch between both test packages; CI job and requirements for HA 2026.10.
- [x] Tests on the final `pytest-homeassistant==2026.11.1` (no more `--no-deps` beta install).

## 1.0 – Sidebar panel (SPEC §10, decided 2026-11-16)

> 2026-11-17: rooms/windows removed again (Steven: Zeitwerk is only about schedules). Store schema 3 drops stored rooms; room devices/entities are cleaned up on start. Room tasks below are kept for history.

Done with subagents (AGENTS.md §8); orchestrator commits.

- [x] Research: current panel registration, panel props/routing, HA elements in panels, area/floor registries
- [x] Backend: room model + schema validation, store migration 1 → 2
- [x] Backend: room window state (delays, unavailable), `binary_sensor.zeitwerk_<room>_window`, room device
- [x] Backend: plan `room` / `room_reactions.window`, engine priority (window above overrides), `source: room:window`
- [x] Backend: websocket `zeitwerk/rooms/*`, plan mutations with room fields; services unchanged
  - Implemented by `zw-backend`, two `zw-reviewer` passes. Decisions beyond the first SPEC draft: unavailable contacts keep their last value, window state persisted across restarts, room edits never flip the window, `room_missing`/`area_missing` flags. `tests/test_rooms.py`.
- [x] Backend: register sidebar panel (admin only), serve panel module, remove on unload
- [x] Frontend: split build into card + panel modules
- [x] Frontend: panel shell with routing, header, narrow layout, error states
- [x] Frontend: move day editor, rules, profiles, wizard into the panel
- [x] Frontend: overview (rooms by floor, general plans, hints)
- [x] Frontend: room editor (area, windows, sensors, plans + window reaction)
  - Reviewed by `zw-reviewer` (blocking: `room_missing` sent back on save – fixed in frontend and backend). Measured: card 98 698 B, panel 218 705 B. Mock preview only; `ha-selector` path untested.
- [x] Frontend: card slimmed to display + control, „In Zeitwerk bearbeiten“ deep links (admins only)
  - Measured: card 94 437 B (29 489 B gz), panel 179 456 B (47 295 B gz); old single bundle 187 860 B. Checked in the mock preview (playwright), not yet in the HA dev instance.
- [ ] Tests: migration, window delays, priority vs. overrides/manual/forced, unload cleanup, DST unaffected; vitest for routing + overview grouping
- [x] Dev instance: test bed gets rooms + `input_boolean` window stand-ins; manual check
  - 2026-11-16 smoke test (zw-frontend, headless Chromium, local test users removed afterwards, .storage restored): panel admin-only incl. deep links; HA selectors render natively in the room editor; window open 30 s delay → `room:window`, value 18 → 16, closed → back; „Fenster offen“ in panel + card; day editor save + reload; time grid 30; card link without reload; restart with open window keeps the window profile (no other value in history); 390 px; non-admin without panel/edit link. No Zeitwerk console or log errors. Fixed afterwards: window picker also offers `input_boolean`, optional selectors no longer show „*“.
- [ ] README, CHANGELOG, translations (en + de); bundle sizes measured

- [x] Remove rooms: backend (model, engine, entities, websocket, store migration → 3, registry cleanup) and frontend (room UI, routes, i18n)
- [x] README, CHANGELOG, SPEC without rooms; release 1.0.0-rc.11
  - Docs done. Measured: card 95 059 B, panel 184 488 B. 129 backend + 118 frontend tests, CI green. Browser mock check not run (test browser launch not permitted in that session). Released as pre-release v1.0.0-rc.11 (approved by Steven 2026-11-17).
