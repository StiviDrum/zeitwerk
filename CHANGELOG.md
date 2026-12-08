# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [1.0.0] - 2026-12-08

Stable 1.0 release, no functional changes since 1.0.0-rc.11. Highlights,
details in the release candidate entries below: sidebar panel „Zeitwerk“ for
all editing (admin users), slimmer card for display and control with
„In Zeitwerk bearbeiten“ links, storage schema 3.

### Changed
- Tested against Home Assistant 2026.12.1 (minimum stays 2026.11.0).

## [1.0.0-rc.11] - 2026-11-17

### Changed
- Storage schema 3. Stored rooms, room fields on plans and room runtime data
  are dropped automatically. Room devices and `binary_sensor.zeitwerk_*_window`
  entities from rc.10 are removed on start.
- The sidebar overview lists all schedules (plain list, no rooms or floors).

### Removed
- Rooms and the window reaction (introduced in rc.10): window contacts, the
  `room` / `room_reactions` fields of plans, `area_missing` / `room_missing`,
  the `zeitwerk/rooms/*` websocket commands and the room routes
  `/zeitwerk/room/*`. Zeitwerk is about schedules only.

## [1.0.0-rc.10] - 2026-11-16

### Added
- Sidebar panel „Zeitwerk“ (admin users only): overview with rooms grouped by
  floor and general schedules, room editor, plan wizard (also for a preselected
  room), week plan, day editor, rules, profiles. Deep links such as
  `/zeitwerk/plan/<id>`, `/zeitwerk/plan/<id>/day/mon` and `/zeitwerk/room/<id>`.
- Rooms: a Home Assistant area with window contacts (`binary_sensor` or
  `input_boolean`; `open_delay` default 60 s, `close_delay` default 0 s) and
  optional temperature and humidity sensors. A room can have several plans; per
  plan, an open window switches to a profile (`room_reactions.window`) or is
  ignored. An open window takes priority over vacation and other overrides,
  manual changes and forced profiles. The window state survives restarts.
- Binary sensor `binary_sensor.zeitwerk_<room>_window` (attributes `entities`,
  `open_since`, `unavailable`); the profile sensor reports `source: room:window`.
- Websocket commands `zeitwerk/rooms/list`, `get`, `create`, `update`, `delete`
  and `subscribe`; plans accept `room` and `room_reactions` and report
  `room_missing`, rooms report `area_missing`.
- Card: admins get „In Zeitwerk bearbeiten“ and a tap on a day opens its day
  editor in the panel.
- Plan option `options.time_step` (5, 10, 15, 30 or 60 minutes, default 15),
  set on the rules page.

### Changed
- The editors moved from the card to the sidebar panel: day editor, rules,
  profiles, plan settings and the new-plan wizard. The card now only displays
  and controls (header, week grid, timeline, sliders, „Fortsetzen“, plan
  on/off). `view: profiles` is the slider quick view.
- The card option `time_step` is ignored; the step is a plan option now.
- Card and panel are built as separate modules; the panel is loaded only when
  its sidebar entry is opened.
- Storage schema 2 adds `rooms`. Existing storage migrates automatically; plans
  are unchanged and remain general schedules.

### Fixed
- Websocket: plan and room payloads that still contain read-only keys (as
  returned by the API) are accepted when sent back.
- Room id `new` is reserved, because the panel route for creating a room uses it.
- Panel: the window picker also offers `input_boolean` entities, and optional
  selectors no longer show a „*“.

## [1.0.0-rc.9] - 2026-11-14

### Changed
- Minimum Home Assistant version is now 2026.11.0 (was 2026.6.0, which CI
  never covered). Compatibility code for older versions is removed
  (voluptuous fallback, `async_unload` fallbacks).
- Tests run on the final `pytest-homeassistant` 2026.11.1; the HA 2026.10 CI
  job is dropped.

## [1.0.0-rc.8] - 2026-11-14

### Changed
- "from …" / "until …" times show the short weekday whenever they are not
  today, also within the next 24 h ("ab Sa 05:15" on Friday evening).

## [1.0.0-rc.7] - 2026-11-14

### Changed
- Times in "from …" / "until …" texts (next change, manual change, forced
  profile) show the short weekday when they are 24 h or more ahead
  ("ab Mo 05:15"); closer times stay plain ("ab 05:15").

### Fixed
- Card: while a manual change is active, the plan header shows „Manuell“ with
  the value actually set instead of the scheduled profile; "until …" leads to
  the profile that takes over (the current one when a resume point ends the
  change before the next block).
- Card: manual values of thermostats show the set temperature, not the HVAC
  mode. The status (websocket + profile sensor) has a new `manual_attribute`.

## [1.0.0-rc.6] - 2026-11-14

### Fixed
- Day editor: the resume point knob is centred exactly on its dotted line
  (it sat 1 px off and the line did not reach the dot); while dragging, the
  time label sits beside the line instead of covering the knob.

## [1.0.0-rc.5] - 2026-11-14

### Added
- Day editor: resume points can be dragged on the day bar (knob above the
  bar, ←/→ when focused).
- Day editor: block start/end and resume point times can be typed („7“,
  „730“, „7:30“, „07:30“, „24:00“ for an end); Enter or leaving the field
  applies, Esc restores. Typed block times stop at the neighbouring blocks.

### Fixed
- Day editor: the Beginn/Ende steppers no longer overflow the panel on narrow
  phones.

## [1.0.0-rc.4] - 2026-11-14

### Added
- Resume points („Rücksetzpunkte“) per day type: at these times a manual
  change ends and the schedule continues; optionally they also end a forced
  profile (`resume_forced`, „Auch erzwungenes Profil“). Overrides always keep
  their priority. Edited in the day editor, copied with „Tagesplan speichern
  für“, shown as dotted lines in the week plan and the timeline.
- Service `zeitwerk.resume` and a „Fortsetzen“ button (header, timeline):
  end a manual override and a forced profile, apply the schedule now.
- `set_day_plan` takes optional `resume_points` / `resume_forced`;
  `get_plan` returns `resume` per weekday.

## [1.0.0-rc.3] - 2026-11-05

### Added
- Timeline card: choose which plans to show (`plans:`, checkboxes in the card
  editor; empty = all, tags still filter).
- Timeline card: tapping a plan opens its full week view (profiles, day editor,
  configuration) in the same card, with „‹ Zeitpläne“ back to the timeline.

### Changed
- New-plan wizard uses the profiles editor: one entity for all profiles or
  own entities per profile (several per profile, HA action editor), icons,
  colours, default profile, sorting, 1–5 profiles. The plan name is suggested
  from the chosen entity.

## [1.0.0-rc.2] - 2026-11-05

### Changed
- Verified with Home Assistant 2026.11.0 (tests, real instance incl. the new
  frontend, diagnostics, brand icon); no deprecation reported for Zeitwerk.
- Manifest declares the integration category `helpers` (used by the new
  Marketplace; the HACS validation warns without it).
- Tests use the official `pytest-homeassistant` package on HA 2026.11; CI also
  keeps testing HA 2026.10.
- README header shows the social preview image.

## [1.0.0-rc.1] - 2026-11-05

First public release candidate for 1.0 (no longer marked as pre-release on
GitHub, so HACS offers it without the beta switch).

### Added
- Diagnostics download for the integration (all plans) and per plan device.
- GitHub issue forms for bug reports and feature requests.
- Profiles can be reordered by dragging (or ↑/↓); the order is the slider
  order in the card.
- README screenshots (light and dark).

### Changed
- Rows lifted while dragging (profiles, overrides) are opaque.

## [0.8.3] - 2026-11-05

### Changed
- Code cleanup without functional or visual changes (verified by pixel
  comparison of all card pages): removed dead code from the old block dialog,
  shared page styles, cached localizers / time formatters / watched entities,
  CSS minified at build time (bundle 197.7 → 174.8 KB).
- Engine: the next change is searched lazily (stops at the first change) and
  an unchanged timer is kept instead of being re-created on every evaluation.
- English name for a new holiday day type when Home Assistant runs in English.

## [0.8.2] - 2026-11-05

### Added
- Edit plan in the card: name, icon and tags (the plan id stays), delete plan
  with confirmation.

### Changed
- „Regeln“ is now „Konfiguration“ with the sections *Regeln* (overrides,
  activation, holidays; „?“ help next to the heading) and *Plan* (edit,
  duplicate).

## [0.8.1] - 2026-11-05

### Changed
- Week grid: today's row is outlined.
- The chip row below the header is gone (weekday, „Plan läuft“, „kein
  Vorrang aktiv“). Only when the plan deviates from the week plan, one quiet
  line in the header says why: „Vorrang: Urlaub“, „manuell bis 22:00“,
  „Komfort bis 22:00“ (forced), „Feiertag“.
- README header renders in HACS (plain image with an absolute URL).

## [0.8.0] - 2026-11-05

### Added
- Profile editor in the card (gear next to „Profile“): name, icon, colour,
  default profile, 1–5 profiles, and what they switch – one entity for all
  profiles or own „entity → value“ lines per profile (e.g. light A in the
  morning, light B in the evening); HA action editor for anything else.
- Undo („Gespeichert · Rückgängig“, 10 s) after every change made in the
  card; refused when the plan changed elsewhere meanwhile.
- Duplicate a plan (rules page, wizard template, service
  `zeitwerk.duplicate_plan`, websocket `zeitwerk/plans/duplicate`); the copy
  starts switched off.
- Services `zeitwerk.enable` / `zeitwerk.disable`; `zeitwerk.apply` takes one,
  several or no plan (= all) and skips disabled plans.

### Changed
- Block labels adapt to the measured width: full span, start time, or none
  (hover/title shows the span).
- The „Jetzt … · nächster Wechsel …“ line below the week grid is gone (the
  header already shows it).
- A plan has at most 5 profiles. Removing a profile (card or `update_plan`)
  drops its blocks and points rules at the default profile.

## [0.7.0] - 2026-11-04

### Added
- Full control via services, e.g. for automations or an assistant (Claude via
  MCP): `get_plan` (response data incl. blocks per weekday and status),
  `set_day_plan`, `set_override`, `remove_override`, `update_plan`,
  `create_plan`, `delete_plan`. Editing requires an admin (automations
  without a user are allowed). Detailed de/en service descriptions explain the
  concepts and formats.
- Profile sensor attributes `plan_id`, `profiles` (id → name) and `overrides`
  (with `active`); the larger ones are excluded from the recorder.

## [0.6.2] - 2026-11-04

### Added
- Brand icon and logo (by Steven Glab): shipped in
  `custom_components/zeitwerk/brand/` (shown by Home Assistant for custom
  integrations that bring their own branding) and as README header.

## [0.6.1] - 2026-11-04

### Changed
- Week grid: dashed lines at 6, 12 and 18 o'clock, axis labels aligned to
  them, block times always as HH:MM (05:00–08:00).
- Day chip shows only the weekday (plus „Feiertag“ on holidays).
- „Plan-Einstellungen“ renamed to „Regeln“; „?“ buttons explain overrides,
  activation and holidays (click to expand, tooltip on hover).
- Profile sliders on touch screens react only after a short hold (350 ms), so
  scrolling the dashboard no longer changes values; keyboard support
  (arrows, Home/End).

## [0.6.0] - 2026-11-04

### Changed
- Week view is display-only; tapping a day opens the new **day editor**: all
  blocks of the day on one bar, add / select / delete, drag handles or blocks,
  profile and time per block, and on save choose further days that get the
  same day plan (their blocks are replaced). Unsaved changes ask before they
  are discarded.
- Blocks no longer cross midnight in the card (0:00–24:00); existing blocks
  across midnight are split into evening and next morning when a day is saved.
- Day-type tabs, the single-block editor, „Auch übernehmen für“ and
  „Tag kopieren auf …“ are gone. Weekdays with identical plans are grouped
  into day types automatically (backend format unchanged).

## [0.5.2] - 2026-11-04

### Added
- Edit a single weekday: „Gilt für: <Tagestyp> / nur <Tag>“ in the block
  editor detaches that weekday into its own day type.
- Drag the handles or the whole block in the editor's preview bar.

### Changed
- Block editor is an in-card page instead of a modal dialog (users could get
  stuck in the dialog, e.g. inside HA's own dialogs/pop-ups).
- Overrides, activation and holidays are grouped under one „Plan-Einstellungen“
  entry with a summary; each opens its own page.
- Deleting a block asks for confirmation (second tap).

## [0.5.1] - 2026-11-04

### Fixed
- Card not found / endless spinner in the card picker: Home Assistant loads
  integration modules in parallel with its app bundle, which replaces
  `window.customElements` (scoped registry polyfill). The card now defines
  its elements only after HA has defined `home-assistant`, so they land in
  the registry HA uses.

## [0.5.0] - 2026-11-04

### Added
- Plan creation wizard in the card (target entity → matching action,
  profiles with values and colours, default profile, start layout); reachable
  from the timeline and the "no plan" / "plan not found" states.
- Visual card editor (`getConfigElement`) with HA's form elements and a
  fallback form; plan dropdown, tags for the timeline.
- Repair issue when a plan refers to missing entities (en/de).

### Fixed
- Block labels no longer overflow narrow blocks.
- Better contrast of the "Plan läuft" chip in light themes.

## [0.4.0] - 2026-11-04

### Added
- Card `view: timeline` with `tags` filter and optional `title`: one band per
  plan for today (scheduled blocks, manual override hatched, now-line),
  current profile/value, next change („ab 22:00“ / „in 20 min“).
- Holiday settings on the rules page: source (Holiday calendar / Workday),
  mode off / like a weekday / own day type (created on demand), next
  holidays. New websocket command `zeitwerk/holidays/upcoming`.
- Drag block edges in the week grid (touch + mouse, snapped, live tooltip);
  keyboard: ←/→ move, Shift = end, Alt = start, Enter/Delete open the editor.
- „Auch übernehmen für“ in the block editor and „<day type> kopieren auf …“.

### Changed
- Day types without weekdays are only shown as a tab when they are the
  holiday day type.

## [0.3.0] - 2026-11-04

### Added
- Manual override detection: `until_next`, `ignore`, `minutes:<n>`. Watches
  only the value a profile sets per target; echoes of the active profile's
  value are ignored. Persisted across restarts; `apply` / `force_profile`
  end it. New profile sensor attributes `manual_override`, `manual_since`,
  `manual_until`, `manual_entity`; websocket status fields to match.
- Card rules page: overrides list with live active badge, drag (and ↑/↓) to
  reorder, add/edit/delete with Home Assistant's condition editor (JSON
  fallback), all/any; activation with all/any, live result per condition,
  `when_inactive` and `reevaluate`.
- Card: pause reason in header and chip („pausiert – Heizperiode: Aus“),
  manual override chip and hatched range in the week grid, rules links below
  the grid.

### Changed
- `zeitwerk.force_profile` now always applies the forced profile, even if it
  equals the last applied one.

## [0.2.0] - 2026-11-04

### Added
- Card `custom:zeitwerk-card`, `view: week`: header with current/next profile
  and plan switch, status chips, profile quick-view sliders (number, select,
  on/off), day-type tabs incl. holiday tab, week grid with blocks across
  midnight and a now-line (updated once a minute without re-render).
- Block editor sheet (profile, start/end steppers, preview, delete, save) and
  long-press on an empty track for a new block; overlapping blocks are trimmed
  or split, touching blocks of the same profile merged.
- Live updates via `zeitwerk/plans/subscribe`; friendly states for missing
  configuration, unknown plan, unavailable integration and non-admin users.
- `de` / `en` card strings; card picker entry with preview of the first plan.
- Standalone card preview with mocked `hass` (`frontend/dev/preview.html`).

### Changed
- Card URL is cache-busted with a hash of the bundle instead of the version.

## [0.1.0] - 2026-11-04

### Added
- Plans with profiles, day types, blocks (incl. across midnight), default
  profile, overrides with priority, activation conditions (all/any,
  `when_inactive`, `reevaluate`) and holidays (Holiday calendar or Workday
  sensor; `like_day` or `own_day_type`).
- Engine: one timer per plan, state listeners only for condition entities,
  profiles applied only on change, `reapply_on_start`,
  `reapply_on_profile_change`, DST-safe (Europe/Berlin switch days tested).
- Entities per plan: switch, profile sensor, next-change sensor, active binary
  sensor; one device per plan.
- Services `apply`, `set_profile_value`, `skip_next`, `force_profile`,
  `clear_force`.
- Websocket API `zeitwerk/plans/list|get|create|update|delete|subscribe` and
  `zeitwerk/preview` (create/update/delete admin only).
- Storage `.storage/zeitwerk` (version 1, migration hook).
- Dev tooling for native Windows, seed script for the heating reference plans.
### Added (scaffold)
- Project scaffold: integration skeleton with config flow, bundled card
  registration, frontend build (Lit + Rollup), CI (hassfest, HACS, ruff,
  pytest, eslint, vitest) and release workflow.
