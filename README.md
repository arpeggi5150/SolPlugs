# SolPlugs
SolPlugs — the SolPlugs plugin bundle for Solara: reference analyzer, EQ, compressor and more as native VST3/CLAP plugins, usable in any DAW.

## SolPlugs Pitch

Monophonic pitch correction: an automatic mode for live audio and a graph mode for note-by-note editing.

- **Automatic:** key and scale (chromatic, major, minor and more, or a custom note set), retune speed (0 ms is a hard snap), humanize, amount, vibrato amount, formant preservation (on by default) and formant shift.
- **Graph:** press Capture and play the part. The take shows up as note blobs. Drag a note to change its pitch (Shift for fine), drag an edge to stretch it, double-click to split. Undo/redo, snap to scale, reset.
- **Detection and shifting:** McLeod pitch method and TD-PSOLA, both written from scratch in Rust (`crates/pitch-core`).
- **Latency:** set by the Range picker. High (100-1400 Hz) is 25.3 ms, Mid (75-1000 Hz) is 32.0 ms, Low (55-700 Hz) is 41.7 ms, at any sample rate. The plugin reports it to the host. Bypass is bit-identical to the input, delayed by the same latency.

Build and install: `cargo xtask bundle` then `cargo xtask install`. Check a vocal take with `cargo run --release -p solplugs-pitch-app --example vocal_report -- take.wav out_dir`.

## Package index

`index.json` is the SolPlugs package repository that Solara's package browser (Window > SolPlugs Packages…) and the Solara installer read. It lists every package with its version, a short line, and per platform and format (VST3, CLAP) one zip: its URL, size and SHA-256, and the size and SHA-256 of every file inside it. Solara checks all of them before it installs anything, and an update downloads only the plugin that changed.

The zips stay where each package publishes them: SolPlugs in SolPlugs-Releases, Song Sense in its own Song-Sense-Releases. Add or update an entry with Solara's `cargo xtask package-entry` (see `docs/solplugs-packages.md` in arpeggi5150/Solara), which hashes the release zips and checks the whole index.

## Releases

Downloads are published to [ZeeCreations/SolPlugs-Releases](https://github.com/ZeeCreations/SolPlugs-Releases) by the central pipeline, with no token in this repo: bump `[workspace.package] version` and merge. Every hour AI-Vault's `solplugs-release.yml` sees the new version, builds the VST3 and CLAP bundles on a self-hosted Windows runner and stages them; the publisher in ZeeCreations/shared-workflows publishes one zip per format plus `SHA256SUMS.txt`, and the Registrar registers the release and pushes the Master Board card.
