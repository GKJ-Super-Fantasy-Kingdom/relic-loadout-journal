# Relic Loadout Journal

Which relics did your hero carry on their last run? Open **Relic Journal** beside **Play** on the Super Fantasy Kingdom title menu to look through your completed runs and inspect the relics you finished with.

## Installation

Get the released mod from [Thunderstore](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/RelicLoadoutJournal/).

Install **RelicLoadoutJournal** by **GKJ** in your Super Fantasy Kingdom profile using a Thunderstore-compatible mod manager, then launch the game with that profile.

For manual installation, install the two BepInEx dependencies listed for this package, then copy `plugins/RelicLoadoutJournal.dll` from the ZIP into `BepInEx/plugins/`. To back up your journal, copy `RelicLoadoutJournal/profile-N` from the game's save directory.

## Features

- **A history for each save profile.** Accepting a run's final result records its kingdom, hero, final day, completion date and held relics. Continuing a save or replaying the same completion keeps one entry for that run.
- **Inspect your final loadout.** Select a relic to see its in-game icon, name, description and any Gift or Curse. The underline marks the relic on display while you move focus to another icon.
- **Readable history when your mods change.** If a relic is missing from your installation, its slot shows a question mark and you can still read its saved ID. The journal stores identifiers and run details locally and looks up artwork in the game.

## How to Use

1. Finish a run with the mod installed and accept its final result. The journal begins with the first completion it sees.
2. On the title menu, choose **Relic Journal**. With a controller, move left from **Play** and confirm. Your most recent run opens first.
3. Choose **Older run** or **Newer run** to browse. Select a relic icon, or use **Previous relic** and **Next relic** to step through the entire loadout.
4. Use the game's **Back** control to return to the title menu with **Relic Journal** focused.

## Compatibility

This release was checked in the combined Human and Undead lineup on Super Fantasy Kingdom **0.8.071** (Steam build 27039786).

Tested on Super Fantasy Kingdom **0.8.070** with [Daybook](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/Daybook/), [Weekly Contracts](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/WeeklyContracts/), [Cursed Relics](https://thunderstore.io/c/super-fantasy-kingdom/p/GKJ/CursedRelics/) and [Achievement Enabler](https://thunderstore.io/c/super-fantasy-kingdom/p/ownlyme/AchievementEnabler/).

The journal can display relics supplied by content mods while those mods are installed. It keeps the saved ID if a relic later becomes unavailable.

## Screenshots

![Human journal at 1× showing Valka’s day-13 run with Tree selected.](docs/screenshots/current/human-journal-1x.png)

*At 1×, Tree is selected in Valka’s four-relic loadout.*

![Undead journal at 1.5× with focus on Bell of the Last Watch and its Gift and Curse visible.](docs/screenshots/current/undead-journal-1p5x.png)

*At 1.5×, Bell of the Last Watch shows its Gift and Curse on Cadus’s day-18 record.*

The screenshots were captured on game build 0.8.069.

## Development

Set the build inputs in the [contributor guide](CONTRIBUTING.md#build-and-test) before running the build or package commands.

Build on Windows using the .NET SDK and Python 3. Select the game build and BepInEx 5 profile using the [contributor guide](CONTRIBUTING.md#build-and-test).

```powershell
dotnet build -c Release
python package.py
python tests/run.py --save "path/to/copied/1_human_game.data"
```

The ZIP is written to `dist/RelicLoadoutJournal-0.1.4.zip`. The check runner accepts `--game` and `--profile` for other installations. It loads the packaged DLL into embedded Mono, checks the installed game's save and completion methods, and exercises the journal, focus navigation and layout using the supplied save and temporary storage.

For gameplay review, use a copied save in an isolated game data location. A BepInEx mod profile selects plugins, while Unity chooses the save directory separately. Check a real save/continue through accepted completion, known relic icons and descriptions, menu focus and prompts, and readability at 1× and 1.5×.

See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution and commit conventions.

See the [Thunderstore player guide](thunderstore/README.md) for the packaged README source.

## Contributing

See the [contributing guide](CONTRIBUTING.md) for workflow and issue reports.

## License and Credits

Original mod code is licensed under the [MIT License](LICENSE). Super Fantasy Kingdom and its assets belong to their respective owners.

## Support

[Support GKJ Games on Ko-fi](https://ko-fi.com/gkj_games)
