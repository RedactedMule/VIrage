# Troubleshooting

Each section starts from what you see: the reason printed by `record.py`
(also in `run.json` → `reason`) or what the game shows on screen. The exit
codes and `failure.code` values are listed in [Failure codes](failures.md).

## "Victory could not write a game save"

**What you see.** The run stops with
`Victory could not write a game save; the game's save-failed screen blocks the run`,
and the game shows **Sauvegarde automatique impossible** (*Autosave failed*).

**Since 0.7 this should not happen.** `virage.dll` makes every save the game
asks for complete at once without writing anything (`victory.log` shows
`save writes ... disabled`), so the port never writes a save during a run and
needs no fix for it. If you still see this screen, check that `victory.log`
has that line: the DLL changes nothing on another build than 1.0.2.1.

**Before 0.7**, the game autosaved into the run's data folder. Ports write a
save to a `v<N>.new` folder and rename it, and Windows refuses the rename while
another program (an editor open on the repository, an indexer, a sync client)
has one of its files open. With an older VIrage, pass `--runs` a folder outside
the repository and outside synced folders.

## The game stays on its title screen

`record.py` sends no key: `virage.dll` keeps the startup screens from being
created. Check that `victory.log` shows `virage: startup screens, script
fade-outs, saves, save writes and HUD disabled`. The DLL changes nothing on another build
than 1.0.2.1: the game then stays on its first screen. It must also be in the
game before its first screen: the runner loads it right after starting the
port, and a port that reads a DLL list (`VICTORY_LOAD_DLLS`, `KELVAROQ_LOAD_DLLS`
or `--load-dlls-env`) loads it even earlier. With a very fast port and
`--no-inject`, give the port the DLL list.

## The game stops presenting frames ("No frames presented for 12 s")

See [Diagnose a flyover freeze](development.md#diagnose-a-flyover-freeze).

