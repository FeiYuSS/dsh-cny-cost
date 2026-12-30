# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and the project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-30

### Changed

- **License changed to [MITNC-1.1](./LICENSE) (MIT + No Capture)**, copyright
  FeiYuSS. The license text is the upstream v1.1 text verbatim with only the
  copyright holder substituted. This is a source-available license, not an
  OSI-approved open-source license: anyone other than an Excluded Party keeps
  MIT-style rights to use, modify, sell, redistribute and resell the plugin.
  Copies already published under v0.1.0 / v0.2.0 remain governed by the MIT
  license they shipped with; the change is not retroactive.
  `package.json` now declares `LicenseRef-MITNC-1.1`.
- **DSH 0.4 compatibility.**
  - The pricing-watch settings page moved from the removed
    `settings.plugins.tab` slot (Settings → Built-in plugins) to a
    `settings.section` entry (Settings → “Token pricing”), which 0.2.x and
    0.3.x also render.
  - The client now requires `@deepseek-ai/dsh-client-ui-primitives/client`
    first (the 0.4 dynamic-package specifier) and falls back to the bare
    package name, then to the local token-styled components.
  - `engines.dsh` widened to `>=0.2.2-rc.1 <0.5.0`; verified against DSH
    0.4.0-rc.2.
  - The cost fold now closes the replacement slot when a settled
    `assistant/attempt` stream carries a `finish` chunk, matching the DSH 0.4
    host `tokenUsage` projection. Both projection `stateVersion` values were
    raised (`deepseekTokenCost` 1 → 2, `deepseekTurnCost` 2 → 3) so older
    checkpoints are re-folded instead of reused.
- Refreshed the bundled official pricing snapshot to **2026-12-14**
  (`DEFAULT_RATE_DATE`): `deepseek-flash` now serves
  **DeepSeek-V4.1-Flash-1214**, with official alias wording updated. Model
  prices, peak/off-peak windows, 2026 statutory holidays, and Search/Fetch
  fees and billing rules are unchanged (the deduction wording already matches
  the official page in the previous snapshot). Re-synced
  `pricing/official-zh.json`, refreshed the browser baseline in `client.js`,
  and added coverage for the Flash version and alias wording.
- Refreshed the bundled official pricing snapshot to **2026-11-19**
  (`DEFAULT_RATE_DATE`); model prices, aliases and 2026 statutory holidays are
  unchanged (CNY per million tokens):
  - `deepseek-flash`: cache hit 0.02 / 0.04, cache miss 1 / 2, output 4 / 8;
  - `deepseek-v4-pro`: cache hit 0.15 / 0.30, cache miss 4.5 / 9.0,
    output 13.5 / 27.0.
- Documented the Search/Fetch billing change: since 2026-11-18 12:00 Beijing
  time, model-triggered server-side search/web-fetch tool calls are no longer
  billed separately (results are billed as model tokens); standalone Search API
  / Fetch API calls remain 5 CNY per 1,000 successful requests and stay outside
  this plugin. UI notes and both READMEs were updated.
- Re-synced `pricing/official-zh.json` and refreshed the browser baseline
  embedded in `client.js`.

### Fixed

- The fee-table parser required the old `| API | 计费单位 | 价格 |` header and
  exact `Search` / `Fetch` row labels. The new official page uses
  `| 项目 | 计费单位 | 价格 |` and `Search API（文字）` / `Fetch API`, so both
  fees silently disappeared and the watcher reported a false
  “Search/Fetch fee removed” change. Columns are now located by header and row
  labels by prefix, accepting both old and new wording.
- The Search/Fetch section notes are now captured as a `toolFeeRule` fact and
  diffed as `rule.toolFee`, so billing-method changes (such as the 2026-11-18
  rule) surface as rule changes instead of unspecified document updates.
- The Host-side update prompt no longer hard-codes the bundled snapshot date
  and now names the mirror and the snapshot refresh step, matching the browser
  prompt.

## [0.2.0] - 2026-11-11

### Added

- Official pricing auto-check, implemented entirely in the browser half:
  - a GitHub Actions job mirrors the official `pricing.md` into
    `pricing/official-zh.json` hourly (the official docs site sends no CORS
    header, so a page cannot fetch it directly);
  - the client polls that static snapshot, diffs prices/model aliases/peak
    rules/Search-Fetch fees against the acknowledged baseline and reports
    every change;
  - a global dialog (DSH UI primitives, with a token-styled fallback) asks
    before starting an update session;
  - confirming creates a new session with a prepared prompt that makes the
    agent re-check the official page, update `logic.js` defaults, tests and
    docs, and report back without publishing;
  - a “Token pricing” tab under Settings → Built-in plugins configures the
    switch, the interval (1 hour – 30 days), check-now and manual rule update,
    and shows check/mirror/pending state.
- `pricing-watch.js` pure parser/diff/prompt helpers shared by CI and tests;
  the browser half embeds the same logic, and a test extracts and compares it.
- `scripts/sync-pricing-mirror.mjs` and the `pricing-mirror` workflow.

### Notes

- Runtime stays self-contained: no new Host API, no self-hosted service.
  Pricing-watch settings live in the browser's localStorage.
- Detection latency is bounded by the hourly mirror sync; the settings tab
  warns when the mirror is older than 7 days.

## [0.1.0] - 2026-11-11

### Added

- Composer-dock cost pill showing the theoretical CNY cost of the current
  session, with hover reading and a click-through detail panel.
- Per-turn cost pill at the end of the completed-turn action row.
- Detail panels with per-model, per-period pricing formulas
  (`tokens × price = subtotal`), period split, per-turn table, and the
  pricing snapshot date.
- Official DeepSeek pricing groups (`deepseek-flash`, `deepseek-v4-pro`) with
  peak/off-peak windows, PRC statutory holidays, and configurable overrides.
- Host-side session projections (`deepseekTokenCost`, `deepseekTurnCost`)
  that fold the committed session log with the same replacement semantics as
  the host `tokenUsage` projection, in integer nanoyuan.
- Zero runtime dependencies; pure pricing/fold logic covered by
  `node --test test/logic.test.mjs` (21 tests).
- Locale files (`en`, `zh`) and static locale-key / package-consistency checks.

### Notes

- Published as `dsh-cny-cost`. Earlier development snapshots used the working
  name `dsh-token-cost`, which belongs to an unrelated npm package; the final
  package, cordis row id (`cny-cost`) and client loader id are all renamed to
  avoid collisions.
- Pricing is stored at 0.001 CNY per million tokens (1 nanoyuan per token);
  finer configured prices are rejected at activation instead of being rounded.
- Usage buckets are kept verbatim from the log, so the priced token totals
  always equal the host `tokenUsage` projection.
