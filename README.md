# HazardousKings Unofficial Balance Patch — release feed

This repository is the **update feed** for the HazardousKings Unofficial Balance Patch for
Broken Arrow. It holds release assets only; the source lives in a private repository.

## What the launcher reads

`BalanceLauncher.exe` calls `GET https://api.github.com/repos/HazardousKing/BrokenArrowBalancePatch/releases`,
picks the highest published (non-draft, non-prerelease) tag, and downloads the asset matching
`HazardousKingsBalancePatch-*.zip`. It verifies the asset size and `sha256` digest before installing,
backs up the previous dll, and keeps the last 3 builds for one-click rollback.

Because of that contract, every release here must have:

| field | value |
| --- | --- |
| tag | a version, e.g. `v0.1.0` (leading `v` is fine) |
| asset | `HazardousKingsBalancePatch-<version>.zip` (produced by `--cli pack`) |
| state | **published** — drafts and prereleases are ignored by default |

## Install

1. Install [MelonLoader 0.7.x (x64)](https://github.com/LavaGang/MelonLoader/releases) into
   `steamapps\common\broken_arrow`.
2. Download the launcher from the latest release, run `BalanceLauncher.exe`, point it at the game folder.
3. Press **Update**.

Anti-cheat: play with the game's *Anti-Cheat disabled* launch option while MelonLoader is installed.

## Notes

* The patch ships as a **no-op**: with an empty `balance.json` the game stays vanilla. Balance changes are
  opt-in, one entry per row, and every change is logged with a before/after diff.
* Deleting `UserData\HazardousKingsBalancePatch\balance.json` returns the game to vanilla on the next launch.

## Licence

MIT — see [LICENSE](LICENSE). Broken Arrow and MelonLoader are the property of their respective owners;
this repository contains no game assets.
