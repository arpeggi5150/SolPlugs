# SolPlugs vs ZeeCreations standards — audit 2026-12-25

Ordered by Z on 2026-12-20. Scope: every SolPlugs plugin, on `main` and on the open PR branches.
No feature was removed or renamed by this audit. Every FAIL has fix steps in the Next-Update issue.

| Plugin | Where | Standalone exe |
|---|---|---|
| Pitch | `main` (PR #3 merged) | none |
| Compressor | PR #5 `solplugs/compressor` | `solplugs-compressor` |
| EQ | PR #6 `solplugs/eq` (on #5) | `solplugs-eq` |
| Verb | PR #7 `solplugs/reverb` (on #6) | `solplugs-verb` |
| Delay | PR #8 `solplugs/delay` (on #7) | `solplugs-delay` |
| Reference | PR #1 `reference-analyzer` | none |
| Samples | PR #4 `solplugs/sample-manager` (on #1) | `solplugs-samples` |
| MIDI Keys | PR #2 `solplugs/midi-keys` | `solplug-midi-keys` (headless JSON-lines program for Command Center) |

Paths below are given on the branch named (`delay` holds Compressor, EQ, Verb and Delay; `sample-manager` holds Reference and Samples).

## Results

| # | Standard | Mark | Evidence |
|---|---|---|---|
| 1 | Flashy loading with own identity | **FAIL** | No splash or loading screen in any standalone or editor: `delay:crates/*-standalone/src/main.rs` open straight into the editor; `sample-manager:crates/samples-standalone/src/main.rs` same. Plugin editors (`crates/plugin-*/src/editor.rs`) draw the UI on the first frame. MIDI Keys: N-A (no window). |
| 2 | Readable categorized menus | **FAIL** (partial) | Plugin editors group controls into labelled sections and faceplates (`delay:crates/eq-app/src/ui/faceplates.rs` `fn section`, `delay:crates/delay-app/src/ui/hardware.rs`). Standalones have no menu bar: only a source bar (`delay:crates/comp-standalone/src/main.rs` `source_bar`). The only menu in the suite is a context menu (`sample-manager:crates/samples-app/src/ui/grid.rs:357` "Add to pack"). No File / View / Help / Update menu. |
| 3 | Original icon / theme | **FAIL** (theme PASS, icon FAIL) | Theme: own palettes and original parody faceplates, no copied logos (`delay:crates/comp-app/src/ui/theme.rs`, `delay:crates/delay-app/src/ui/hardware.rs` header). Icon: no `.ico`/`.png`/`.icns` in any branch, no `with_icon` on any `ViewportBuilder`, no exe icon resource. |
| 4 | Real Task Manager name | **FAIL** | Window titles are right (`delay:crates/comp-standalone/src/main.rs:123` "SolPlugs Compressor", likewise EQ `:120`, Delay `:126`, Verb `:123`). But no exe has a Windows version resource (no `build.rs`/`winresource` in any `*-standalone` crate), so Task Manager's Processes tab shows the bare file name (`solplugs-compressor.exe`) instead of "SolPlugs Compressor". MIDI Keys exe is `solplug-midi-keys` (`midi-keys:crates/midi-keys-app/Cargo.toml`), no description either. Plugins inside a DAW: N-A (they run in the host's process). |
| 5 | One-touch Update in top menu | **FAIL** | No update check or Update button in any plugin, editor or standalone (no update code in any branch). Updating happens only in Solara (Window > SolPlugs Packages, per `main:README.md` "Package index"). |
| 6 | Windows + Mac + web | **FAIL** (Windows PASS) | Windows: `main:.github/workflows/publish.yml` builds on `windows-latest`; Publish run https://github.com/arpeggi5150/SolPlugs/actions/runs/44250927757 succeeded 2026-11-18. Mac: `xtask/src/main.rs` knows the `MacOS` bundle folder and `.dylib`, but writes no `Info.plist`/`PkgInfo` (a macOS VST3/CLAP bundle won't load without it), there is no macOS job in `publish.yml`, and `index.json` has only `windows-x64`. Web: no web companion or web field anywhere (no wasm target, no page). |
| 7 | Delta updates | **FAIL** (mechanism exists) | `main:index.json` format carries per-zip and per-file SHA-256 so Solara downloads only the package that changed (`main:README.md`). But `index.json` lists only `song-sense`; no SolPlugs package is in it, and `publish.yml` packs every plugin into one zip per format (`solplugs-<ver>-windows-x64-vst3.zip`), so one plugin's change re-downloads all of them. |
| 8 | Separate updater | **FAIL** | No updater ships with SolPlugs. The README names Solara's package browser and installer as the reader of `index.json`; that lives in arpeggi5150/Solara and is not verified here. Standalones have nothing to call. |
| 9 | Headless / silent install | **FAIL** | No installer: releases are zips to unzip by hand (`publish.yml` release notes, "unzip … into C:\Program Files\Common Files\VST3"). `cargo xtask install` is a developer command, not a shipped installer. |
| 10 | First-run wizard where relevant | **N-A** except Samples **FAIL** | Effect plugins (Pitch, Compressor, EQ, Verb, Delay, Reference) open inside a DAW with defaults: N-A. MIDI Keys is driven by Command Center: N-A. Samples needs a library location and packs; no first-run step found in `sample-manager:crates/samples-app` or `samples-standalone`. |
| 11 | Registration / manifest / registry | **FAIL** | `index.json` is the manifest format but holds no SolPlugs entry. No Registrar/registry record, no Windows uninstall/registry entry (no installer), no VST3 `moduleinfo.json` written by `xtask` for SolPlugs bundles (Song Sense's bundle has one, per `index.json`). |
| 12 | Master Board push | **FAIL** | No board push in `.github/workflows/` (only `publish.yml`). Push setup is owned by the "Fix SolPlugs release setup" thread (central token in shared-workflows only). |

Tally: 0 PASS, 11 FAIL (3 of them partial), 1 N-A (Samples FAIL inside it).

## What is solid
- Windows VST3 + CLAP build and publish runs with no hand step after the tag (`publish.yml`, run 44250927757).
- Original look per plugin, no copied trademarks.
- Package index format with full hash checks is in place; it needs SolPlugs entries.
