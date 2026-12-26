# Changelog

All notable changes to the Settings Backup extension are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## [0.1.12] - 2026-12-24
### Changed
- Settings registry refreshed against upstream OpenChamber (`main`, commit
  `87a3e6b534`): 357 known keys, up from 251. 106 net new keys are now placed
  with the correct scope (e.g. new agent tools, desktop update channel and
  window transparency, chats default model/agent, session cost thresholds),
  6 keys removed upstream are no longer listed
  (`agentToolsCodeMode`, `messageSearchReasoningEnabled`, `persistChatDraft`,
  `savePastedImagesAsFiles`, `sidebarWorktreeSortOrder`,
  `streamingAutoFollowEnabled`). Keys unknown to the registry keep moving
  through backups as "unknown", so backups made before this change still
  restore fully.
- `tools/generate-keys.mjs` prefers the registry's new upstream home
  (`web/server/lib/settings/`) with a fallback to the old path and accepts an
  explicit registry path argument.
- Note: labels for new keys fall back to the humanized key name until the
  bundled i18n dictionaries are refreshed with a monorepo update.

### Fixed
- `tools/generate-keys.mjs` now reports the exact path it could not find —
  and marks it as the argument it came from — instead of listing its internal
  candidate paths.
- README: the panel build command pointed at a `tools/build-panel.mjs` that
  does not exist; it now uses the SDK's `bundle-guest.ts`. The registry
  sentence names the new upstream location (`web/server/lib/settings/`) with
  the old path kept as a fallback.

## [0.1.11] - 2026-11-06

### Fixed
- TDZ `ReferenceError` on first mount with non-English locale: locale-change
  handling now runs after the `didMount` guard and uses the module-level
  `refreshLabelsCallback` instead of TDZ-bound `rowViews`/`refreshLabels`.

## [0.1.10] - 2026-11-06

### Fixed
- Standalone manifest missing `~/Downloads` permission (added 2 patterns).
- Re-render on late dictionary load / locale change.

## [0.1.9] - 2026-11-06

### Added
- Extension version (`v0.1.9`) is now shown in the panel footer, plus a hint
  that updates are managed via Settings → Extensions.

## [0.1.8] - 2026-11-06

### Changed
- README: documented Git-URL install (auto-update) and manual update paths.
- Added this CHANGELOG.

## [0.1.7] - 2026-11-06

### Added
- Key labels in the "Which keys" section now show the user-facing labels from
  the OpenChamber settings UI (localized via the host locale) instead of raw
  variable names; the filter now matches both key and label.
- `Updates` button removed again: OpenChamber core handles extension updates
  for Git-URL installs, so the in-panel button was redundant.

### Fixed
- Label resolver no longer picks `*Aria`/`*Hint`/`*Description` keys (e.g.
  `sttLanguage`, `fontSize`, `followUpBehavior` showed the wrong text).
- Removed `as any` / `Promise<any>` that violated `no-explicit-any` and the
  anti-slop ratchet.
- Moved label resolution into the pure `backup.ts` module with a test.

## [0.1.6] - 2026-11-06

### Changed
- Aligned `package.json` version strings between the repo-root copy and the
  SDK example (was `0.1.0` vs `0.1.5`).

## [0.1.5] - 2026-10-24

### Added
- First published release with ZIP asset.
