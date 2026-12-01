# Current release

- Status — Local package verified.
- Package — RelicLoadoutJournal 0.1.5
- Game — Super Fantasy Kingdom 0.8.071
- ZIP filename — RelicLoadoutJournal-0.1.5.zip
- ZIP SHA-256 — 689e82bf40911dbabe27c395a0ccfa3ee7fcefe530957dc0463d81b2afbef4b2
- DLL SHA-256 — 6c22b057390c8cade4cf615006362d7944e06aacc478ff47dab3e71a7d6be968
- Verified on — 2026-12-01
- Evidence scope — Installed game checks, package verification and managed-code equivalence with the live-tested candidate.

## Build and package inputs

- [Build project](../../RelicLoadoutJournal.csproj), [package recipe](../../package.py), [manifest](../../thunderstore/manifest.json), [player guide](../../thunderstore/README.md), and [icon](../../thunderstore/icon.png).
- Source revision 14bdc9de16b3100cbe5941ab7b011e326ef341f3. The package was built from an isolated clean revision against Steam build 27039786 and the BepInEx 5 loader.

## Verification

- Checked manifest, plugin name and version, archive member inventory, icon, README and license bytes.
- Compared the release DLL with the candidate. Managed signatures, method bodies, exception handlers, dependency references, and embedded resources matched after allowing for version metadata.
- The prior-version DLL loaded in the combined Human and Undead gameplay and Continue checks.
